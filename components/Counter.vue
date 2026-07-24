<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{
  min?: number
  max?: number
  step?: number
  label?: string
}>()

const count = ref(0)
const step = props.step ?? 1

function inc() {
  const next = count.value + step
  if (props.max === undefined || next <= props.max) count.value = next
}
function dec() {
  const next = count.value - step
  if (props.min === undefined || next >= props.min) count.value = next
}
</script>

<template>
  <div class="inline-flex items-center gap-3 select-none rounded-xl border border-slate-600 bg-slate-800/70 px-3 py-2 shadow-lg">
    <button
      class="h-8 w-8 rounded-lg bg-rose-600 text-white text-lg font-bold leading-none transition hover:bg-rose-500 active:scale-95"
      @click="dec"
    >−</button>
    <div class="min-w-[3.5rem] text-center">
      <div class="font-mono text-2xl font-bold text-emerald-300">{{ count }}</div>
      <div v-if="label" class="text-[10px] uppercase tracking-wide text-slate-400">{{ label }}</div>
    </div>
    <button
      class="h-8 w-8 rounded-lg bg-emerald-600 text-white text-lg font-bold leading-none transition hover:bg-emerald-500 active:scale-95"
      @click="inc"
    >+</button>
  </div>
</template>
