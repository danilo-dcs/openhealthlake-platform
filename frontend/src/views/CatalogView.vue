<script setup lang="ts">
import Tabs from 'primevue/tabs'
import TabList from 'primevue/tablist'
import Tab from 'primevue/tab'
import TabPanels from 'primevue/tabpanels'
import TabPanel from 'primevue/tabpanel'
import Toast from 'primevue/toast'

import CollectionsTable from '@/components/catalog/CollectionsTable.vue'
</script>

<template>
  <div id="container" class="min-h-full bg-stone-100 px-5 py-8 sm:px-8 lg:px-10">
    <Toast />
    <div class="mx-auto w-full max-w-7xl">
      <header class="mb-8">
        <p class="text-sm font-semibold uppercase tracking-wider text-primary-600">Open Health Lake</p>
        <h1 class="mt-1 text-3xl font-bold text-gray-900">Catalog</h1>
        <p class="mt-2 text-gray-600">Browse collections and manage the data you own.</p>
      </header>

      <div class="card flex h-full flex-col overflow-hidden shadow-md">
        <Tabs value="0" class="flex-1 flex flex-col" lazy select-on-focus>
          <TabList class="bg-none">
            <Tab value="0">All Collections</Tab>
            <Tab value="1">My Collections</Tab>
            <!-- <Tab value="2">All Files</Tab> -->
          </TabList>
          <TabPanels class="flex-1">
            <TabPanel value="0" class="h-full flex flex-col justify-center items-center">
              <div class="w-[90%] h-full">
                <CollectionsTable viewmode="all" />
              </div>
            </TabPanel>
            <TabPanel value="1" class="h-full flex flex-col justify-center items-center">
              <div class="w-[90%] h-full">
                <CollectionsTable viewmode="my" />
              </div>
            </TabPanel>
            <TabPanel
              value="2"
              class="h-full flex-1 flex justify-center items-center overflow-hidden"
            >
              <!-- <div class="w-[90%] h-full">
              <FilesTable />
            </div> -->
            </TabPanel>
          </TabPanels>
        </Tabs>
      </div>
    </div>
  </div>
</template>
