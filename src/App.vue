<template>
  <v-app>
    <v-main>
      <router-view v-slot="{ Component }">
        <template v-if="Component">
          <Suspense>
            <component :is="Component" />
          </Suspense>
        </template>
      </router-view>
    </v-main>
  </v-app>
</template>

<script lang="ts" setup>
//
</script>