<script setup lang="ts">
defineProps<{
  icon?: string
  value: string
  label: string
  color?: string
}>()
</script>

<template>
  <div
    class="flex items-center gap-3 rounded-xl border p-3 shadow-lg"
    :class="color ?? 'border-blue-600 bg-blue-950'"
  >
    <img v-if="icon" :src="icon" class="h-10 w-10 shrink-0 object-contain" />
    <div>
      <div class="text-2xl font-extrabold leading-none text-white">{{ value }}</div>
      <div class="text-[11px] uppercase tracking-wide text-slate-300">{{ label }}</div>
    </div>
  </div>
</template>
