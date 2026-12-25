<script setup lang="ts">
export interface NavButton {
  label: string
  onClick: () => void
}

interface Props {
  navButtons?: NavButton[]
}

const props = defineProps<Props>()
</script>

<template lang="html">
  <!-- Dekstop Navigation Bar -->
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
    <p v-else>This is an empty navigation bar. Pass in a prop to fill it.</p>
  </nav>
</template>
