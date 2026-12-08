<!-- CreateCollectionDialogButton -->

<script setup lang="ts">
import Button from 'primevue/button'
import Checkbox from 'primevue/checkbox'
import Divider from 'primevue/divider'
import InputText from 'primevue/inputtext'
import RadioButton from 'primevue/radiobutton'
import Select from 'primevue/select'
import Textarea from 'primevue/textarea'
import Chip from 'primevue/chip';

import { Toast } from 'primevue'

import { useToast } from 'primevue/usetoast'
import { type CreateCollectionPayload, type Label } from '@/shared/interfaces/http/CreateCollectionPayload'
import { onMounted, ref, inject, type Ref } from 'vue'
import type { GetBucketListResponse } from '@/shared/interfaces/http/GetBucketListResponse'

import type { DynamicDialogInstance } from 'primevue/dynamicdialogoptions'

import { useUserStore } from '@/stores/userStore'
import { apiRequestHandler } from '@/shared/api/apiRequestHandler'
import { defaultColors, StorageOptions } from '@/shared/interfaces/types'

const userStore = useUserStore()

// const emit = defineEmits(['refreshView'])
const dialogRef = inject('dialogRef') as Ref<DynamicDialogInstance>

// VARIABLES
const newCollection = ref<CreateCollectionPayload>({
  collection_name: '',
  collection_description: '',
  storage_type: '',
  bucket_name: '',
  public: undefined,
  secret: undefined,
  labels: [] as Label[]
})

const createCollectionLoadingBtn = ref<boolean>(false)

const submitted = ref<boolean>(false)
const attachDua = ref(false)
const duaFile = ref<File | null>(null)
const duaFileError = ref('')
const maxDuaSizeBytes = 20 * 1024 * 1024

interface StageCollectionDUAResponse {
  dua_id: string
}

const storageTypes = ref<string[]>(StorageOptions)

const bucketList = ref<GetBucketListResponse>()

const toast = useToast()

const newLabel = ref<Label>({
  value: "",
  color: ""
})

const colorOptions = ref<Record<string, string>>(defaultColors)

// LIFECYCLE

onMounted(() => {
  fetchStorageBucketList()

  newCollection.value = {
    collection_name: '',
    collection_description: '',
    storage_type: '',
    bucket_name: '',
    public: undefined,
    secret: undefined,
    labels: [] as Label[]
  }
})

// ACTIONS

const addLabel = () => {
  newCollection.value.labels?.push(newLabel.value)

  newLabel.value = {
    value: "",
    color: ""
  }
}

const removeLabel = (index: number) => {
  newCollection.value.labels?.splice(index, 1);
}

const closeDialog = () => {
  dialogRef.value.close({
    refresh: true,
  })
}

const hideCollectionDialog = () => {
  dialogRef.value.close({
    refresh: false,
  })
  submitted.value = false
  attachDua.value = false
  duaFile.value = null
  duaFileError.value = ''
}

const onDuaFileChange = (event: Event) => {
  const input = event.target as HTMLInputElement
  const file = input.files?.[0] ?? null
  duaFile.value = file
  duaFileError.value = ''

  if (!file) return

  if (!file.name.toLowerCase().endsWith('.pdf')) {
    duaFileError.value = 'Choose a PDF file.'
    duaFile.value = null
    input.value = ''
  } else if (file.size > maxDuaSizeBytes) {
    duaFileError.value = 'The PDF must be 20 MB or smaller.'
    duaFile.value = null
    input.value = ''
  }
}

const mapBucketList = (storageType: string | undefined): string[] => {
  return (
    bucketList.value?.bucket_list
      .filter((item) => item.storage_type === storageType)
      .map((item) => item.bucket_name) ?? ['Unavailable']
  )
}

const isValidBucket = (storageType: string | undefined, bucketName: string | undefined): boolean =>
  Boolean(
    storageType &&
      bucketName &&
      bucketList.value?.bucket_list.some(
        (item) => item.storage_type === storageType && item.bucket_name === bucketName,
      ),
  )

const saveCollection = async () => {
  submitted.value = true
  const collectionName = newCollection.value.collection_name?.trim()
  const validStorageType = storageTypes.value.includes(newCollection.value.storage_type ?? '')

  if (
    !collectionName ||
    !validStorageType ||
    !isValidBucket(newCollection.value.storage_type, newCollection.value.bucket_name) ||
    typeof newCollection.value.public !== 'boolean' ||
    typeof newCollection.value.secret !== 'boolean'
  ) {
    return
  }

  if (attachDua.value && (!duaFile.value || duaFileError.value)) {
    duaFileError.value ||= 'Select a PDF to attach as the Data Usage Agreement.'
    return
  }

  newCollection.value.collection_name = collectionName
  createCollectionLoadingBtn.value = true

  let stagedDuaId: string | undefined

  try {
    if (attachDua.value && duaFile.value) {
      const formData = new FormData()
      formData.append('storage_type', newCollection.value.storage_type ?? '')
      formData.append('bucket_name', newCollection.value.bucket_name ?? '')
      formData.append('file', duaFile.value)

      const stagedDua = await apiRequestHandler<StageCollectionDUAResponse>(
        '/storage/collections/dua/stage',
        'POST',
        formData,
      )
      stagedDuaId = stagedDua.dua_id
    }

    const payload: CreateCollectionPayload = {
      ...newCollection.value,
      ...(stagedDuaId ? { dua: stagedDuaId } : {}),
    }
    await createNewCollection(payload)
    toast.add({
      severity: 'success',
      summary: 'Successful',
      detail: 'Collection Created Successfully!',
      life: 4000,
    })

    closeDialog()
    newCollection.value = {
      collection_name: '',
      collection_description: '',
      storage_type: '',
      bucket_name: '',
      public: undefined,
      secret: undefined,
      labels: [] as Label[],
    }
    attachDua.value = false
    duaFile.value = null
    duaFileError.value = ''
  } catch (err) {
    if (stagedDuaId && newCollection.value.storage_type && newCollection.value.bucket_name) {
      const cleanupParams = new URLSearchParams({
        storage_type: newCollection.value.storage_type,
        bucket_name: newCollection.value.bucket_name,
      })
      try {
        await apiRequestHandler(
          `/storage/collections/dua/stage/${encodeURIComponent(stagedDuaId)}?${cleanupParams}`,
          'DELETE',
        )
      } catch (cleanupError) {
        console.warn('Unable to remove staged DUA after collection creation failed:', cleanupError)
      }
    }
    toast.add({
      severity: 'danger',
      summary: 'Failed',
      detail: err instanceof Error ? err.message : 'Failed attempt to create collection',
      life: 4000,
    })
  } finally {
    createCollectionLoadingBtn.value = false
  }
}

// REQUESTS

const createNewCollection = async (payload: CreateCollectionPayload) => {
  const url = `/storage/collections/create`

  await apiRequestHandler<any>(url, 'POST', payload)
}

const fetchStorageBucketList = async () => {
  try {
    const url = `/storage/bucket-list`

    const responseData = await apiRequestHandler<GetBucketListResponse>(url, 'GET')

    bucketList.value = responseData
  } catch (error) {
    console.error('Fetch error:', error)
    toast.add({
      severity: 'error',
      summary: 'Unable to fetch storage buckets',
      detail: String(error),
      life: 4000,
    })
  }
}
</script>

<template>
  <div class="flex flex-col gap-6">
    <Toast />
    <div>
      <label for="name" class="block font-bold mb-3">Name</label>
      <InputText
        id="name"
        v-model.trim="newCollection.collection_name"
        required
        autofocus
        :invalid="submitted && !newCollection.collection_name?.trim()"
        fluid
      />
      <small v-if="submitted && !newCollection.collection_name?.trim()" class="text-red-500"
        >Name is required.</small
      >
    </div>
    <div>
      <label for="description" class="block font-bold mb-3">Description</label>
      <Textarea
        id="description"
        v-model="newCollection.collection_description"
        rows="3"
        cols="20"
        fluid
      />
    </div>

    <Divider />

    <div>
      <label for="storage_type" class="block font-bold mb-3">Storage Env.</label>
      <Select
        id="storage_type"
        v-model="newCollection.storage_type"
        required
        :options="storageTypes"
        placeholder="Select a Storage Environment"
        :invalid="submitted && !storageTypes.includes(newCollection.storage_type ?? '')"
        @update:model-value="newCollection.bucket_name = ''"
        fluid
      ></Select>
      <small v-if="submitted && !storageTypes.includes(newCollection.storage_type ?? '')" class="text-red-500"
        >Storage Env. is required.</small
      >
    </div>

    <div>
      <label for="location" class="block font-bold mb-3">Storage Bucket</label>
      <Select
        id="location"
        v-model.trim="newCollection.bucket_name"
        required
        autofocus
        :invalid="submitted && !isValidBucket(newCollection.storage_type, newCollection.bucket_name)"
        :options="mapBucketList(newCollection.storage_type)"
        placeholder="Select a Storage Bucket"
        fluid
      />
      <small v-if="submitted && !isValidBucket(newCollection.storage_type, newCollection.bucket_name)" class="text-red-500"
        >Select a valid storage bucket.</small
      >
    </div>

    <Divider />

    <div class="flex flex-col gap-3">
      <div class="flex items-center gap-2">
        <Checkbox v-model="attachDua" input-id="attach-dua" binary />
        <label for="attach-dua" class="font-bold">Attach a Data Usage Agreement (PDF)</label>
      </div>
      <div v-if="attachDua" class="pl-7">
        <label for="dua-file" class="mb-2 block">Agreement document</label>
        <input
          id="dua-file"
          type="file"
          accept="application/pdf,.pdf"
          class="block w-full rounded border p-2"
          :aria-invalid="submitted && (!duaFile || Boolean(duaFileError))"
          @change="onDuaFileChange"
        />
        <small v-if="duaFileError" class="text-red-500">{{ duaFileError }}</small>
        <small v-else class="text-gray-500">PDF only, up to 20 MB.</small>
        <small v-if="submitted && !duaFile && !duaFileError" class="block text-red-500">
          Select a PDF to attach as the Data Usage Agreement.
        </small>
      </div>
    </div>

    <Divider />

    <span class="mb-4 block font-bold">Add Labels</span>

    <div class="grid grid-cols-12 gap-4">
      <div class="col-span-5 flex items-center">
        <InputText
          v-model="newLabel.value"
          name="name"
          placeholder="label value"
          class="w-full"
        />
      </div>

      <div class="col-span-5 flex items-center">
        <Select
          v-model="newLabel.color"
          name="color"
          placeholder="label color"
          class="w-full"
          :options="Object.keys(colorOptions)"
        >
          <template #value="{ value }">
            <span
              v-if="value"
              class="inline-block rounded px-2 py-1 text-white"
              :style="{ backgroundColor: colorOptions[value] }"
            >
              {{ value }}
            </span>
            <span v-else class="text-gray-500">label color</span>
          </template>

          <template #option="{ option }">
            <span
              class="inline-block rounded px-2 py-1 text-white"
              :style="{ backgroundColor: colorOptions[option] }"
            >
              {{ option }}
            </span>
          </template>
        </Select>
      </div>

      <div class="col-span-2 flex items-center">
        <Button
          type="button"
          icon="pi pi-plus"
          aria-label="Add label"
          @click="addLabel"
        />
      </div>
    </div>

    <div id="label-items" class="mt-4">
      <span class="mb-2 block font-bold">Labels:</span>

      <div v-if="newCollection.labels?.length" class="flex flex-wrap items-start gap-2">
        <Chip
          v-for="(item, index) in newCollection.labels"
          :key="`${item.value}-${index}`"
          :label="item.value"
          removable
          class="text-white"
          :style="{ backgroundColor: colorOptions[item.color] ?? item.color }"
          @remove="removeLabel(index)"
        />
      </div>
      <div v-else class="flex justify-center">
        <Chip  label="No labels created" class="font" />
      </div>
    </div>

    <Divider />

    <div>
      <span class="block font-bold mb-4">Public</span>
      <div class="grid grid-cols-12 gap-4">
        <div class="flex items-center gap-2 col-span-6">
          <RadioButton id="public1" v-model="newCollection.public" name="public" :value="true" />
          <label for="public1">Yes</label>
        </div>
        <div class="flex items-center gap-2 col-span-6">
          <RadioButton id="public2" v-model="newCollection.public" name="public" :value="false" />
          <label for="public2">No</label>
        </div>
      </div>
      <small v-if="(submitted && typeof newCollection.public !== 'boolean')" class="text-gray-500">Select Yes or No</small>
    </div>

    <div>
      <div class="flex items-baseline gap-2">
        <span class="block font-bold mb-4">Hidden from public catalog</span>
        <small class="text-gray-500"
          >(choose Yes to hide this collection from the public catalog)</small
        >
      </div>
      <div class="grid grid-cols-12 gap-4">
        <div class="flex items-center gap-2 col-span-6">
          <RadioButton id="secret1" v-model="newCollection.secret" name="secret" :value="true" />
          <label for="secret1">Yes</label>
        </div>
        <div class="flex items-center gap-2 col-span-6">
          <RadioButton id="secret2" v-model="newCollection.secret" name="secret" :value="false" />
          <label for="secret2">No</label>
        </div>
      </div>
      <small v-if="submitted && typeof newCollection.secret !== 'boolean'" class="text-red-500">
        Select Yes or No.
      </small>
    </div>
  </div>
  <div class="flex items-center justify-end mt-10 gap-2">
    <Button
      label="Create"
      severity="primary-500"
      icon="pi pi-check"
      @click="saveCollection"
      :loading="createCollectionLoadingBtn"
    />
    <Button label="Cancel" icon="pi pi-times" text @click="hideCollectionDialog" />
  </div>
</template>
