<script setup lang="ts">
import Button from 'primevue/button'
import Column from 'primevue/column'
import DataTable from 'primevue/datatable'
import DynamicDialog from 'primevue/dynamicdialog'
import InputText from 'primevue/inputtext'
import Tabs from 'primevue/tabs'
import TabList from 'primevue/tablist'
import Tab from 'primevue/tab'
import TabPanels from 'primevue/tabpanels'
import TabPanel from 'primevue/tabpanel'
import Toolbar from 'primevue/toolbar'
import Toast from 'primevue/toast'

import { useDialog } from 'primevue/usedialog'
import { useToast } from 'primevue/usetoast'

import { computed, nextTick, onMounted, ref } from 'vue'

import CreateCredentialsForm from '@/components/settings/CreateCredentialsForm.vue'
import CredeltialsDataList from '@/components/settings/CredentialsDataList.vue'
import type { DynamicDialogInstance } from 'primevue/dynamicdialogoptions'
import { useSettingsStore, type SettingsStore } from '@/stores/settingsStore'
import { apiRequestHandler } from '@/shared/api/apiRequestHandler'
import type { UserDetailsResponse } from '@/shared/interfaces/http/UserDetailsResponse'
import { useUserStore } from '@/stores/userStore'

interface AdminUser extends UserDetailsResponse {
  role?: string
}

const dialog = useDialog()
const toast = useToast()
const userStore = useUserStore()

const dialogRef = ref<DynamicDialogInstance>()

const store = useSettingsStore() as SettingsStore

const couchbaseLink = ref<string>(import.meta.env.VITE_APP_COUCHBASE_URL)

const tabValue = ref('0')
const users = ref<AdminUser[]>([])
const usersLoading = ref(false)
const usersError = ref('')
const userSearch = ref('')
const promotingUserId = ref<string | null>(null)

const filteredUsers = computed(() => {
  const search = userSearch.value.trim().toLowerCase()
  if (!search) return users.value

  return users.value.filter((user) =>
    `${user.name ?? ''} ${user.email ?? ''}`.toLowerCase().includes(search),
  )
})

const dialogDefaultProps = {
  header: 'Product List',
  style: {
    width: '50vw',
  },
  breakpoints: {
    '960px': '75vw',
    '640px': '90vw',
  },
  modal: true,
}

// ACTIONS

const displayCreateCredentialDialog = () => {
  const dialogSpecs = {
    props: { ...dialogDefaultProps, header: 'New Data Source' },
    templates: {},
    onClose: async (result: any) => {
      store.setUpdateTrigger(true)
      await nextTick() // Ensures Vue processes the change
    },
  }

  dialogRef.value = dialog.open(CreateCredentialsForm, dialogSpecs)
}

const loadUsers = async () => {
  usersLoading.value = true
  usersError.value = ''
  try {
    users.value = await apiRequestHandler<AdminUser[]>('/user/all')
  } catch (error) {
    usersError.value = error instanceof Error ? error.message : 'Unable to load users.'
  } finally {
    usersLoading.value = false
  }
}

const promoteUser = async (user: AdminUser) => {
  promotingUserId.value = user.id
  try {
    const updatedUser = await apiRequestHandler<AdminUser>(
      `/user/admin/${user.id}/promote`,
      'POST',
    )
    const index = users.value.findIndex((item) => item.id === user.id)
    if (index !== -1) users.value[index] = updatedUser

    toast.add({
      severity: 'success',
      summary: 'Admin access granted',
      detail: `${user.name || user.email} is now an admin.`,
      life: 4000,
    })
  } catch (error) {
    toast.add({
      severity: 'error',
      summary: 'Unable to update user role',
      detail: error instanceof Error ? error.message : 'Please try again.',
      life: 5000,
    })
  } finally {
    promotingUserId.value = null
  }
}

const demoteUser = async (user: AdminUser) => {
  promotingUserId.value = user.id
  try {
    const updatedUser = await apiRequestHandler<AdminUser>(
      `/user/admin/${user.id}/demote`,
      'POST',
    )
    const index = users.value.findIndex((item) => item.id === user.id)
    if (index !== -1) users.value[index] = updatedUser

    toast.add({
      severity: 'success',
      summary: 'Admin access removed',
      detail: `${user.name || user.email} is now a standard user.`,
      life: 4000,
    })
  } catch (error) {
    toast.add({
      severity: 'error',
      summary: 'Unable to update user role',
      detail: error instanceof Error ? error.message : 'Please try again.',
      life: 5000,
    })
  } finally {
    promotingUserId.value = null
  }
}

onMounted(loadUsers)
</script>

<template>
  <div id="container" class="min-h-full bg-stone-100 px-5 py-8 sm:px-8 lg:px-10">
    <DynamicDialog />
    <Toast />
    <div class="mx-auto w-full max-w-7xl">
      <header class="mb-8">
        <p class="text-sm font-semibold uppercase tracking-wider text-primary-600">Platform settings</p>
        <h1 class="mt-1 text-3xl font-bold text-gray-900">Storage Settings</h1>
        <p class="mt-2 text-gray-600">Manage data sources and application database access.</p>
      </header>

      <div class="card flex min-h-0 flex-col overflow-hidden shadow-md">
        <Tabs v-model:value="tabValue" class="flex-1 flex flex-col min-h-0" lazy select-on-focus>
          <TabList class="bg-none">
            <Tab value="0">Data Sources</Tab>
            <Tab value="1">User Privileges</Tab>
            <Tab value="2">Application Database</Tab>
          </TabList>

          <TabPanels class="flex-1 flex flex-col min-h-0">
            <TabPanel value="0" class="flex-1 flex flex-col overflow-hidden p-0 gap-10">
              <div class="w-full flex-1 overflow-auto p-10">
                <Toolbar class="mb-4 py-3 px-5">
                  <template #start>
                    <strong>Data Sources:</strong>
                  </template>

                  <template #end>
                    <Button
                      size="small"
                      v-tooltip.bottom="'New source'"
                      class="py-1 px-3"
                      @click="displayCreateCredentialDialog()"
                    >
                      <i class="pi pi-plus mr-2"></i>
                      <span class="hidden sm:inline">New Source</span>
                    </Button>
                  </template>
                </Toolbar>

                <CredeltialsDataList />
              </div>
            </TabPanel>
            <TabPanel value="1" class="flex-1 overflow-auto p-6 sm:p-8">
              <div class="mb-5 flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
                <div>
                  <h2 class="text-xl font-semibold text-gray-900">User management</h2>
                  <p class="mt-1 text-sm text-gray-600">
                    Search registered users and grant admin access.
                  </p>
                </div>
                <InputText
                  v-model="userSearch"
                  aria-label="Search users by name or email"
                  placeholder="Search name or email"
                  class="w-full sm:max-w-xs"
                />
              </div>

              <p
                v-if="usersError"
                role="alert"
                class="mb-4 rounded-lg bg-red-50 px-4 py-3 text-sm text-red-700"
              >
                {{ usersError }}
              </p>

              <DataTable
                :value="filteredUsers"
                :loading="usersLoading"
                data-key="id"
                paginator
                :rows="10"
                :rows-per-page-options="[10, 25, 50]"
                striped-rows
                responsive-layout="scroll"
              >
                <template #empty>No users match your search.</template>
                <Column field="name" header="Name" sortable />
                <Column field="email" header="Email" sortable />
                <Column field="affiliation" header="Affiliation" />
                <Column field="role" header="Role" sortable>
                  <template #body="{ data }">
                    <span
                      class="rounded-full px-2.5 py-1 text-xs font-semibold"
                      :class="data.role === 'admin' ? 'bg-indigo-100 text-indigo-700' : 'bg-gray-100 text-gray-700'"
                    >
                      {{ data.role || 'user' }}
                    </span>
                  </template>
                </Column>
                <Column header="Actions" class="w-40">
                  <template #body="{ data }">
                    <div v-if="data.role === 'admin'" class="flex items-center gap-2">
                      <span class="text-sm text-gray-500">Admin</span>
                      <Button
                        v-if="data.id !== userStore.userId"
                        size="small"
                        severity="danger"
                        outlined
                        icon="pi pi-user-minus"
                        class="!border-current"
                        aria-label="Remove admin"
                        v-tooltip.top="'Remove admin'"
                        :loading="promotingUserId === data.id"
                        :disabled="promotingUserId !== null"
                        @click="demoteUser(data)"
                      />
                      <span v-else class="text-xs text-gray-400">You</span>
                    </div>
                    <Button
                      v-else
                      size="small"
                      severity="primary"
                      outlined
                      icon="pi pi-user-plus"
                      class="!border-current"
                      aria-label="Add as admin"
                      v-tooltip.top="'Add as admin'"
                      :loading="promotingUserId === data.id"
                      :disabled="promotingUserId !== null"
                      @click="promoteUser(data)"
                    />
                  </template>
                </Column>
              </DataTable>
            </TabPanel>
            <TabPanel value="2" class="flex-1 flex flex-col overflow-hidden p-0 gap-10">
              <div class="w-full flex items-center p-2">
                <strong>To access the database directly using your user login</strong>
                <Button
                  as="a"
                  :href="couchbaseLink"
                  label="click here"
                  size="small"
                  link
                  target="_blank"
                  rel="noopener noreferrer"
                />
              </div>
            </TabPanel>
          </TabPanels>
        </Tabs>
      </div>
    </div>
  </div>
</template>
