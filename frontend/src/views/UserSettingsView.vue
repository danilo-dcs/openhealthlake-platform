<script setup lang="ts">
import { onMounted, reactive, ref } from 'vue'
import Button from 'primevue/button'
import InputText from 'primevue/inputtext'
import Toast from 'primevue/toast'
import { useToast } from 'primevue/usetoast'

import { apiRequestHandler } from '@/shared/api/apiRequestHandler'
import type { UserDetailsResponse } from '@/shared/interfaces/http/UserDetailsResponse'
import { useUserStore } from '@/stores/userStore'

const toast = useToast()
const userStore = useUserStore()

const form = reactive({
  name: '',
  email: '',
  affiliation: '',
  location: '',
})

const loading = ref(true)
const saving = ref(false)
const loadError = ref('')

const loadUserDetails = async () => {
  if (!userStore.userId) {
    loadError.value = 'Unable to identify your account. Please sign in again.'
    loading.value = false
    return
  }

  try {
    const user = await apiRequestHandler<UserDetailsResponse>(`/user/id/${userStore.userId}`)
    form.name = user.name ?? ''
    form.email = user.email ?? ''
    form.affiliation = user.affiliation ?? ''
    form.location = user.location ?? ''
  } catch (error) {
    loadError.value = error instanceof Error ? error.message : 'Unable to load your account details.'
  } finally {
    loading.value = false
  }
}

const saveUserDetails = async () => {
  if (!userStore.userId) {
    loadError.value = 'Unable to identify your account. Please sign in again.'
    return
  }

  if (!form.name.trim() || !form.email.trim()) {
    toast.add({
      severity: 'warn',
      summary: 'Name and email are required',
      detail: 'Enter your name and email address before saving.',
      life: 3500,
    })
    return
  }

  saving.value = true
  try {
    const updatedUser = await apiRequestHandler<UserDetailsResponse>(
      `/user/id/${userStore.userId}`,
      'PATCH',
      {
        name: form.name.trim(),
        email: form.email.trim(),
        affiliation: form.affiliation.trim() || null,
        location: form.location.trim() || null,
      },
    )

    form.name = updatedUser.name ?? ''
    form.email = updatedUser.email ?? ''
    form.affiliation = updatedUser.affiliation ?? ''
    form.location = updatedUser.location ?? ''
    userStore.setEmail(form.email)

    toast.add({
      severity: 'success',
      summary: 'Profile updated',
      detail: 'Your account details have been saved.',
      life: 3500,
    })
  } catch (error) {
    toast.add({
      severity: 'error',
      summary: 'Unable to save profile',
      detail: error instanceof Error ? error.message : 'Please try again.',
      life: 5000,
    })
  } finally {
    saving.value = false
  }
}

onMounted(loadUserDetails)
</script>

<template>
  <div class="min-h-full bg-stone-100 px-5 py-8 sm:px-8 lg:px-10">
    <Toast />
    <div class="mx-auto max-w-3xl">
      <header class="mb-8">
        <p class="text-sm font-semibold uppercase tracking-wider text-primary-600">My account</p>
        <h1 class="mt-1 text-3xl font-bold text-gray-900">User Settings</h1>
        <p class="mt-2 text-gray-600">Update the details associated with your account.</p>
      </header>

      <p
        v-if="loadError"
        role="alert"
        class="mb-5 rounded-lg bg-red-50 px-4 py-3 text-sm text-red-700"
      >
        {{ loadError }}
      </p>

      <section class="rounded-2xl border border-gray-200 bg-white p-6 shadow-sm sm:p-8">
        <div v-if="loading" class="py-10 text-center text-gray-500" aria-live="polite">
          Loading your account details…
        </div>

        <form v-else class="space-y-6" @submit.prevent="saveUserDetails">
          <div>
            <label for="profile-name" class="mb-2 block text-sm font-medium text-gray-700">
              Name
            </label>
            <InputText
              id="profile-name"
              v-model="form.name"
              class="w-full"
              autocomplete="name"
              required
            />
          </div>

          <div>
            <label for="profile-email" class="mb-2 block text-sm font-medium text-gray-700">
              Email
            </label>
            <InputText
              id="profile-email"
              v-model="form.email"
              class="w-full"
              type="email"
              autocomplete="email"
              required
            />
          </div>

          <div>
            <label for="profile-affiliation" class="mb-2 block text-sm font-medium text-gray-700">
              Affiliation
            </label>
            <InputText
              id="profile-affiliation"
              v-model="form.affiliation"
              class="w-full"
              autocomplete="organization"
            />
          </div>

          <div>
            <label for="profile-location" class="mb-2 block text-sm font-medium text-gray-700">
              Location
            </label>
            <InputText
              id="profile-location"
              v-model="form.location"
              class="w-full"
              autocomplete="address-level2"
            />
          </div>

          <div class="flex justify-end border-t border-gray-100 pt-5">
            <Button
              type="submit"
              label="Save changes"
              icon="pi pi-check"
              :loading="saving"
              :disabled="loading || !!loadError"
            />
          </div>
        </form>
      </section>
    </div>
  </div>
</template>
