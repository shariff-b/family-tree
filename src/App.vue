<script setup lang="ts">
import TopNavBar, { type NavButton } from '@/components/TopNavBar.vue'

const navButtons: NavButton[] = [
  {
    label:
      'Navigate 1',
    onClick: () => {},
  },
  {
    label:
      'Navigate 2',
    onClick: () => {},
  },
]
</script>

<template>
  <div class="min-h-screen min-w-screen">
    <header class="w-full bg-white flex-1">
      <TopNavBar :nav-buttons="navButtons" />
    </header>
    <RouterView class="flex-col" />
  </div>
</template>

<style scoped></style>
