<!-- ControlAccessContent -->

<script setup lang="ts">
import Button from 'primevue/button'
import Toast from 'primevue/toast'
import { onMounted, ref, inject, type Ref, computed } from 'vue'
import type { DynamicDialogInstance } from 'primevue/dynamicdialogoptions'
import { useToast } from 'primevue'
import moment from 'moment'

import type { CatalogCollectionRecord } from '@/shared/interfaces/http/CatalogCollectionResponse'
import type { AccessRequestSearchPayload } from '@/shared/interfaces/http/AccessRequestSearchPayload'
import type {
  AccessRequestModel,
  AccessRequestSearchResponse,
} from '@/shared/interfaces/http/AccessRequestSearchResponse'
import { useUserStore } from '@/stores/userStore'
import { apiRequestHandler } from '@/shared/api/apiRequestHandler'

const dialogRef = inject('dialogRef') as Ref<DynamicDialogInstance>
const userStore = useUserStore()
const toast = useToast()
const user_id = computed(() => userStore.userId)

const collection = ref<CatalogCollectionRecord>()
const latestAccessRequests = ref<AccessRequestModel[]>([])
const pendingRequests = computed(() =>
  latestAccessRequests.value.filter((request) => request.status === statusOptions.requested),
)
const approvedUsers = computed(() =>
  latestAccessRequests.value.filter((request) => request.status === statusOptions.granted),
)
const inviteEmail = ref('')
const inviteButtonLoading = ref(false)
const loadingGrantButton = ref(false)
const loadingRevokeButton = ref(false)
const loadingRequests = ref(false)

const statusOptions = {
  requested: 'requested',
  granted: 'granted',
  revoked: 'revoked',
}

onMounted(() => {
  collection.value = dialogRef.value.data as CatalogCollectionRecord
  void refreshList()
})

const formatUnixDate = (timestamp: number): string => moment.unix(timestamp).format('YYYY-MM-DD')

const filterAccessRequestPerUser = (data: AccessRequestSearchResponse): AccessRequestModel[] => {
  const latestByUser = new Map<string, AccessRequestModel>()

  for (const request of data.access_requests ?? []) {
    const previous = latestByUser.get(request.requested_by)
    const isNewer = previous && (
      request.requested_at > previous.requested_at ||
      (request.requested_at === previous.requested_at && request.id.localeCompare(previous.id) > 0)
    )
    if (!previous || isNewer) {
      latestByUser.set(request.requested_by, request)
    }
  }

  return [...latestByUser.values()]
    .filter((request) => request.status !== statusOptions.revoked)
    .sort((a, b) => b.requested_at - a.requested_at)
}

const refreshList = async () => {
  loadingRequests.value = true
  try {
    const body: AccessRequestSearchPayload = {
      collection_id: collection.value?.id,
      owner_id: user_id.value || undefined,
    }
    const response = await apiRequestHandler<AccessRequestSearchResponse>('/access-request/search', 'POST', body)
    latestAccessRequests.value = filterAccessRequestPerUser(response)
  } catch (error) {
    toast.add({
      severity: 'error',
      summary: 'Unable to load access requests',
      detail: error instanceof Error ? error.message : String(error),
      life: 5000,
    })
  } finally {
    loadingRequests.value = false
  }
}

const inviteCollaborator = async () => {
  const email = inviteEmail.value.trim()
  if (!email || !collection.value?.id) return

  inviteButtonLoading.value = true
  try {
    const response = await apiRequestHandler<{ message: string }>(
      '/access-request/invite',
      'POST',
      { collection_id: collection.value.id, email },
    )
    toast.add({ severity: 'success', summary: 'Collaborator added', detail: response.message, life: 4000 })
    inviteEmail.value = ''
    await refreshList()
  } catch (error) {
    toast.add({
      severity: 'error',
      summary: 'Unable to add collaborator',
      detail: error instanceof Error ? error.message : String(error),
      life: 5000,
    })
  } finally {
    inviteButtonLoading.value = false
  }
}

const updateAccess = async (request: AccessRequestModel, action: 'grant' | 'revoke') => {
  const isGrant = action === 'grant'
  const isReject = action === 'revoke' && request.status === statusOptions.requested
  if (isGrant) loadingGrantButton.value = true
  else loadingRevokeButton.value = true

  try {
    await apiRequestHandler(`/access-request/${action}`, 'POST', { access_request_id: request.id })
    toast.add({
      severity: 'success',
      summary: isGrant ? 'Access granted' : isReject ? 'Request rejected' : 'Access revoked',
      detail: isGrant ? 'Access granted' : isReject ? 'Access request rejected' : 'Access revoked',
      life: 4000,
    })
    await refreshList()
  } catch (error) {
    toast.add({
      severity: 'error',
      summary: isGrant ? 'Unable to grant access' : isReject ? 'Unable to reject request' : 'Unable to revoke access',
      detail: error instanceof Error ? error.message : String(error),
      life: 5000,
    })
  } finally {
    loadingGrantButton.value = false
    loadingRevokeButton.value = false
  }
}
</script>

<template>
  <Toast />
  <div class="flex flex-col gap-5">
    <article class="rounded-2xl border border-gray-200 bg-white p-5 shadow-sm sm:p-6">
      <h2 class="text-lg font-semibold text-gray-900">Invite a collaborator</h2>
      <p class="mt-1 text-sm text-gray-500">Add an existing OpenHealthLake user to this collection by email.</p>
      <form class="mt-4 flex flex-col gap-3 sm:flex-row" @submit.prevent="inviteCollaborator">
        <input
          v-model="inviteEmail"
          type="email"
          required
          autocomplete="email"
          placeholder="user@example.com"
          aria-label="Collaborator email"
          class="min-w-0 flex-1 rounded-lg border border-gray-300 px-3 py-2 text-sm text-gray-900 shadow-sm focus:border-primary-500 focus:outline-none focus:ring-2 focus:ring-primary-200"
        />
        <Button
          type="submit"
          label="Add"
          icon="pi pi-user-plus"
          :loading="inviteButtonLoading"
          :disabled="inviteButtonLoading || !inviteEmail.trim()"
        />
      </form>
    </article>

    <article class="rounded-2xl border border-gray-200 bg-white p-5 shadow-sm sm:p-6">
      <div class="mb-4">
        <h2 class="text-lg font-semibold text-gray-900">Access requests</h2>
        <p class="mt-1 text-sm text-gray-500">Review and respond to users requesting access to this collection.</p>
      </div>

      <p v-if="loadingRequests && latestAccessRequests.length === 0" class="py-6 text-center text-sm text-gray-500" role="status">
        Loading access requests…
      </p>
      <p v-else-if="pendingRequests.length === 0" class="rounded-lg bg-gray-50 px-4 py-6 text-center text-sm text-gray-500">
        No pending access requests.
      </p>
      <ul v-else class="divide-y divide-gray-100">
        <li
          v-for="request in pendingRequests"
          :key="request.id"
          class="flex flex-col gap-3 py-4 first:pt-0 last:pb-0 sm:flex-row sm:items-center sm:justify-between"
        >
          <div class="min-w-0">
            <p class="break-all text-sm font-medium text-gray-900">{{ request.requestor_email }}</p>
            <p class="mt-1 text-xs text-gray-500">Requested {{ formatUnixDate(request.requested_at) }}</p>
          </div>
          <div class="flex shrink-0 gap-2">
            <Button
              label="Grant access"
              icon="pi pi-check"
              severity="success"
              outlined
              size="small"
              :loading="loadingGrantButton"
              :disabled="loadingRevokeButton"
              @click="updateAccess(request, 'grant')"
            />
            <Button
              label="Reject request"
              icon="pi pi-times"
              severity="danger"
              outlined
              size="small"
              :loading="loadingRevokeButton"
              :disabled="loadingGrantButton"
              @click="updateAccess(request, 'revoke')"
            />
          </div>
        </li>
      </ul>
    </article>

    <article class="rounded-2xl border border-gray-200 bg-white p-5 shadow-sm sm:p-6">
      <div class="mb-4">
        <h2 class="text-lg font-semibold text-gray-900">Users with access</h2>
        <p class="mt-1 text-sm text-gray-500">Collaborators and approved users who can access this collection.</p>
      </div>

      <p v-if="loadingRequests && latestAccessRequests.length === 0" class="py-6 text-center text-sm text-gray-500" role="status">
        Loading collaborators…
      </p>
      <p v-else-if="approvedUsers.length === 0" class="rounded-lg bg-gray-50 px-4 py-6 text-center text-sm text-gray-500">
        No users currently have access.
      </p>
      <ul v-else class="divide-y divide-gray-100">
        <li
          v-for="request in approvedUsers"
          :key="request.id"
          class="flex flex-col gap-3 py-4 first:pt-0 last:pb-0 sm:flex-row sm:items-center sm:justify-between"
        >
          <div class="min-w-0">
            <p class="break-all text-sm font-medium text-gray-900">{{ request.requestor_email }}</p>
            <p class="mt-1 text-xs text-gray-500">Access granted {{ formatUnixDate(request.requested_at) }}</p>
          </div>
          <Button
            label="Revoke access"
            icon="pi pi-times"
            severity="danger"
            outlined
            size="small"
            :loading="loadingRevokeButton"
            :disabled="loadingGrantButton"
            @click="updateAccess(request, 'revoke')"
          />
        </li>
      </ul>
    </article>
  </div>
</template>
