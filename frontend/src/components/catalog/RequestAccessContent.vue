<!-- RequestAccessContent -->

<script setup lang="ts">
import Button from 'primevue/button'
import Toast from 'primevue/toast'
import { useToast } from 'primevue'

import type { CatalogCollectionRecord } from '@/shared/interfaces/http/CatalogCollectionResponse'
import type { DynamicDialogInstance } from 'primevue/dynamicdialogoptions'
import { onMounted, onBeforeUnmount, ref, shallowRef, inject, type Ref, computed, nextTick, watch } from 'vue'
import * as pdfjsLib from 'pdfjs-dist'
import type { PDFDocumentLoadingTask, PDFDocumentProxy, RenderTask } from 'pdfjs-dist'
import pdfWorkerUrl from 'pdfjs-dist/build/pdf.worker.min.mjs?url'
import type {
  AccessRequestModel,
  AccessRequestSearchResponse,
} from '@/shared/interfaces/http/AccessRequestSearchResponse'
import type { AccessRequestSearchPayload } from '@/shared/interfaces/http/AccessRequestSearchPayload'
import type { AccessRequestCreateResponse } from '@/shared/interfaces/http/AccessRequestCreateResponse'

import { useUserStore } from '@/stores/userStore'
import { apiRequestHandler } from '@/shared/api/apiRequestHandler'

const userStore = useUserStore()

const toast = useToast()

const dialogRef = inject('dialogRef') as Ref<DynamicDialogInstance>

const collection = ref<CatalogCollectionRecord>()

const user_id = computed(() => userStore.userId)

const userAccessRequests = ref<AccessRequestSearchResponse>()

const sendButtonLoading = ref<boolean>(false)
const duaExpanded = ref(false)
const duaAcknowledged = ref(false)
const duaPdfData = shallowRef<Uint8Array>()
const duaPdfLoading = ref(false)
const duaPdfError = ref('')
const pdfCanvasHost = ref<HTMLDivElement>()
const pdfPageCount = ref(0)
const pdfZoom = ref(1)
let pdfDocument: PDFDocumentProxy | undefined
let pdfLoadingTask: PDFDocumentLoadingTask | undefined
let activePdfRenderTask: RenderTask | undefined
let pdfRenderVersion = 0
const hasDua = computed(() => Boolean(collection.value?.dua))

const pdfWorkerUrlWithCacheBust = new URL(pdfWorkerUrl, window.location.href)
pdfWorkerUrlWithCacheBust.searchParams.set('mime-fix', '1')
pdfjsLib.GlobalWorkerOptions.workerSrc = pdfWorkerUrlWithCacheBust.toString()

// LIFECYCLE
onMounted(() => {
  const param = dialogRef.value.data
  collection.value = param as CatalogCollectionRecord
  duaExpanded.value = hasDua.value

  fetchAccessRequestData()
  if (hasDua.value) fetchCollectionDua()
})

onBeforeUnmount(() => {
  pdfRenderVersion++
  activePdfRenderTask?.cancel()
  const loadingTask = pdfLoadingTask
  pdfLoadingTask = undefined
  void loadingTask?.destroy().catch(() => {})
})

const renderPdfPages = async () => {
  activePdfRenderTask?.cancel()
  const renderVersion = ++pdfRenderVersion
  await nextTick()
  if (!pdfDocument || !pdfCanvasHost.value) return
  const canvases = Array.from(pdfCanvasHost.value.querySelectorAll('canvas'))

  for (let pageNumber = 1; pageNumber <= pdfDocument.numPages; pageNumber++) {
    if (renderVersion !== pdfRenderVersion) return
    const page = await pdfDocument.getPage(pageNumber)
    const canvas = canvases[pageNumber - 1]
    if (!canvas) continue

    const context = canvas.getContext('2d')
    if (!context) continue
    const viewport = page.getViewport({ scale: pdfZoom.value })
    canvas.width = viewport.width
    canvas.height = viewport.height
    canvas.style.width = `${viewport.width}px`
    canvas.style.height = `${viewport.height}px`
    const renderTask = page.render({ canvas, canvasContext: context, viewport })
    activePdfRenderTask = renderTask
    try {
      await renderTask.promise
    } finally {
      if (activePdfRenderTask === renderTask) activePdfRenderTask = undefined
    }
  }
}

watch(duaPdfData, async (data) => {
  duaPdfError.value = ''
  pdfRenderVersion++
  activePdfRenderTask?.cancel()
  const previousLoadingTask = pdfLoadingTask
  pdfLoadingTask = undefined
  pdfDocument = undefined
  pdfPageCount.value = 0
  await previousLoadingTask?.destroy().catch(() => {})
  if (!data) return

  const loadingTask = pdfjsLib.getDocument({ data: data.slice() })
  pdfLoadingTask = loadingTask
  try {
    const document = await loadingTask.promise
    if (pdfLoadingTask !== loadingTask) return
    pdfDocument = document
    pdfPageCount.value = pdfDocument.numPages
    await renderPdfPages()
  } catch (error) {
    if (pdfLoadingTask === loadingTask && !(error instanceof Error && error.name === 'RenderingCancelledException')) {
      duaPdfError.value = 'Unable to display the Data Usage Agreement.'
    }
  }
})

watch(pdfZoom, renderPdfPages)

const adjustPdfZoom = (amount: number) => {
  pdfZoom.value = Math.min(2.5, Math.max(0.5, Math.round((pdfZoom.value + amount) * 10) / 10))
}

// ACTIONS

const wasRequested = (): boolean => {
  const lastRequest = userAccessRequests.value?.access_requests[0] ?? ({} as AccessRequestModel)

  if (!lastRequest || Object.keys(lastRequest).length === 0) {
    return false
  }

  if (lastRequest && lastRequest.status !== 'requested') {
    return false
  }

  return true
}

const hasDeclinedRequests = (): boolean => {
  const lastRequest = userAccessRequests.value?.access_requests ?? ([] as AccessRequestModel[])

  if (!lastRequest || lastRequest.length === 0) {
    return false
  }

  const declinedRequests = lastRequest.some((item) => item.status === 'revoked')

  return declinedRequests
}

const sendReequest = async () => {
  if (hasDua.value && !duaAcknowledged.value) return

  sendButtonLoading.value = true
  try {
    await createAccessRequest()
    toast.add({
      severity: 'success',
      summary: 'Success',
      detail: 'Access request successfully sent',
      life: 4000,
    })
    await fetchAccessRequestData()
  } catch (error) {
    toast.add({
      severity: 'error',
      summary: 'Unable to send access request',
      detail: error instanceof Error ? error.message : String(error),
      life: 5000,
    })
  } finally {
    sendButtonLoading.value = false
  }
}

const fetchCollectionDua = async () => {
  if (!collection.value?.id || !collection.value.dua) return
  duaPdfLoading.value = true
  duaPdfError.value = ''
  try {
    const pdf = await apiRequestHandler<Blob>(
      `/storage/collections/${encodeURIComponent(collection.value.id)}/dua`,
      'GET',
      undefined,
      undefined,
      'blob',
    )
    duaPdfData.value = new Uint8Array(await pdf.arrayBuffer())
  } catch (error) {
    duaPdfError.value = error instanceof Error ? error.message : String(error)
  } finally {
    duaPdfLoading.value = false
  }
}

const toggleDuaViewer = () => {
  duaExpanded.value = !duaExpanded.value
  if (!duaExpanded.value) {
    pdfRenderVersion++
    activePdfRenderTask?.cancel()
  } else if (pdfDocument) {
    renderPdfPages()
  }
}

// API REQUESTS

const createAccessRequest = async (): Promise<AccessRequestCreateResponse> => {
  const url = '/access-request/create'

  const [owner_id, ...rest] = collection.value?.inserted_by.split(':')!

  const body = {
    collection_id: collection.value?.id,
    requested_by: user_id.value,
    owner_id: owner_id,
  }

  const responseData = await apiRequestHandler<AccessRequestCreateResponse>(url, 'POST', body)

  return responseData
}

const fetchAccessRequestData = async () => {
  const url = '/access-request/search'

  const body: AccessRequestSearchPayload = {
    collection_id: collection.value?.id,
    requested_by: user_id.value || undefined,
  }

  const responseData = await apiRequestHandler<AccessRequestSearchResponse>(url, 'POST', body)

  userAccessRequests.value = responseData
}

</script>

<template>
  <Toast />
  <div class="flex flex-column justify-center" v-if="wasRequested()">
    <span>
      <i class="pi pi-lock-open text-green-500 mr-4"></i>
      <b>You have already requested access to this collection. Please wait for approval</b>
    </span>
  </div>
  <div class="mt-5 flex w-full flex-col gap-5" v-else>
    <article class="w-full rounded-2xl border border-gray-200 bg-white p-5 text-center shadow-sm sm:p-6">
      <p class="text-sm text-gray-600 sm:text-base"><strong>Request access by sending an email to the collection's owner</strong></p>
    </article>
    <div class="flex w-full flex-col items-stretch">
      <section v-if="hasDua" class="w-full rounded-lg border border-surface-300 p-4">
        <button
          type="button"
          class="flex w-full items-center justify-between text-left font-semibold"
          :aria-expanded="duaExpanded"
          @click="toggleDuaViewer"
        >
          <span>Data Usage Agreement</span>
          <i :class="duaExpanded ? 'pi pi-chevron-up' : 'pi pi-chevron-down'" aria-hidden="true" />
        </button>
        <div v-if="duaExpanded" class="mt-4">
          <div v-if="duaPdfLoading" class="py-8 text-center" role="status">Loading agreement…</div>
          <div v-else-if="duaPdfError" class="flex flex-col items-center gap-3 py-4 text-center">
            <p class="text-red-500">Unable to load the Data Usage Agreement.</p>
            <Button label="Try again" icon="pi pi-refresh" text @click="fetchCollectionDua" />
          </div>
          <div v-else-if="duaPdfData" class="overflow-hidden rounded border border-gray-300">
            <div class="flex items-center justify-center gap-3 border-b border-gray-300 bg-gray-100 p-2">
              <Button
                type="button"
                icon="pi pi-minus"
                text
                rounded
                aria-label="Zoom out"
                :disabled="pdfZoom <= 0.5"
                @click="adjustPdfZoom(-0.1)"
              />
              <span class="min-w-14 text-center text-sm text-gray-700">{{ Math.round(pdfZoom * 100) }}%</span>
              <Button
                type="button"
                icon="pi pi-plus"
                text
                rounded
                aria-label="Zoom in"
                :disabled="pdfZoom >= 2.5"
                @click="adjustPdfZoom(0.1)"
              />
            </div>
            <div class="h-[55vh] min-h-80 overflow-auto bg-gray-800 p-4">
              <div ref="pdfCanvasHost" class="flex flex-col items-center gap-4">
                <canvas
                  v-for="pageNumber in pdfPageCount"
                  :key="pageNumber"
                  class="max-w-none bg-white shadow"
                  :aria-label="`Data Usage Agreement page ${pageNumber}`"
                />
              </div>
            </div>
          </div>
        </div>
      </section>
      <div v-if="hasDua" class="mt-4 flex w-full items-start gap-3">
        <input
          id="dua-acknowledgment"
          v-model="duaAcknowledged"
          type="checkbox"
          class="mt-1 h-4 w-4"
          :disabled="!duaPdfData"
        />
        <label for="dua-acknowledgment" class="text-sm">
          I acknowledge the usage terms and take legal responsibility for any misconduct.
        </label>
      </div>
      <Button
        class="mt-5 self-center"
        icon="pi pi-envelope"
        severity="bg-primary-500"
        label="Send"
        @click="sendReequest()"
        :loading="sendButtonLoading"
        :disabled="sendButtonLoading || (hasDua && !duaAcknowledged)"
      />
    </div>
  </div>
  <div v-if="hasDeclinedRequests()" class="mt-10 bg-orange-200 rounded-lg p-4 flex items-center">
    <i class="pi pi-exclamation-circle text-orange-400 mr-2"></i>
    <b>Your previous access was declined</b>
  </div>
</template>
