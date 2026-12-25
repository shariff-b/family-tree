<script setup lang="ts">
import { MenuIcon, XIcon } from '@/assets/icons'
import { ref } from 'vue';

export interface NavButton {
  label: string
  onClick: () => void
}

interface Props {
  navButtons?: NavButton[]
}

const props = defineProps<Props>();

const mobileNavIsOpen = ref<boolean>(false);
</script>

<template lang="html">
  <!-- Desktop Navigation Bar -->
  <nav class="bg-gray-500 hidden sm:flex">
    <template v-if="props.navButtons">
      <button
        v-for="(item, index) in navButtons"
        v-bind:key="index"
        class="hover:cursor-pointer hover:bg-amber-300 hover:text-gray-600 transition-colors px-2 py-2"
      >
        {{ item.label }}
      </button>
    </template>
    <p v-else>This is an empty desktop navigation bar. Pass in a prop to fill it.</p>
  </nav>

  <!-- Hamburger Icon for mobile layout -->
  <button
    class="inline-flex items-center justify-center rounded-md p-2 text-slate-700 hover:bg-slate-100 hover:cursor-pointer sm:hidden"
    @click="mobileNavIsOpen = !mobileNavIsOpen"
  >
    <MenuIcon v-if="!mobileNavIsOpen" class="w-5 h-5 text-black" />
    <XIcon v-else class="w-5 h-5 text-black" />
  </button>

  <!-- Mobile Navigation Bar -->
  <nav v-if="mobileNavIsOpen" class="bg-gray-500 flex-col sm:hidden">
    <template v-if="props.navButtons">
      <button
        v-for="(item, index) in navButtons"
        v-bind:key="index"
        class="hover:cursor-pointer hover:bg-amber-300 hover:text-gray-600 transition-colors px-2 py-2"
      >
        {{ item.label }}
      </button>
    </template>
    <p v-else>This is an empty mobile navigation bar. Pass in a prop to fill it.</p>
  </nav>
</template>
