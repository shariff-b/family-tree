<script setup lang="ts">
import TopNavBar, { type NavButton } from '@/components/TopNavBar.vue'

const navButtons: NavButton[] = [
  {
    label:
      'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc non vehicula magna. Vestibulum accumsan lorem non erat volutpat maximus. Ut gravida, sem nec blandit bibendum, nibh diam cursus mi, vel. ',
    onClick: () => {},
  },
  {
    label:
      'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc non vehicula magna. Vestibulum accumsan lorem non erat volutpat maximus. Ut gravida, sem nec blandit bibendum, nibh diam cursus mi, vel. ',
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
