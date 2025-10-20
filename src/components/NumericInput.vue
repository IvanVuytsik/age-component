<template>
  <div class="inline-block align-middle">
    <input
      ref="inputEl"
      :value="display"
      @input="onInput"
      @keydown="onKeydown"
      :name="name"
      :id="id"
      class="border-b border-b-gray-300 outline-none bg-transparent"
      :style="{ width: widthPx, minWidth: minWidthPx }"
      inputmode="numeric"
      autocomplete="off"
      autocorrect="off"
      spellcheck="false"
    />
    <span
      ref="measureEl"
      class="absolute -z-10 invisible whitespace-pre"
    >{{ display || ' ' }}</span>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, ref, watch, nextTick } from 'vue'

interface Props {
  modelValue: number | string | null
  id?: string
  name?: string
  minWidth?: number
}

const props = defineProps<Props>()
const emit = defineEmits<{ (e: 'update:modelValue', v: number | null): void }>()

const inputEl = ref<HTMLInputElement | null>(null)
const measureEl = ref<HTMLSpanElement | null>(null)

const rawDigits = ref<string>('')

const format = (digits: string) => digits.replace(/\B(?=(\d{3})+(?!\d))/g, ' ')

const display = computed(() => format(rawDigits.value))

const minWidthPx = computed(() => `${props.minWidth ?? 72}px`)
const widthPx = ref<string>(minWidthPx.value)

const updateWidth = () => {
  if (!measureEl.value) return
  const measured = measureEl.value.offsetWidth + 8
  const min = props.minWidth ?? 72
  widthPx.value = `${Math.max(min, measured)}px`
}

const setDigitsFromModel = (val: number | string | null) => {
  if (val === null || val === undefined || val === '') {
    rawDigits.value = ''
  } else if (typeof val === 'number') {
    rawDigits.value = String(val).replace(/\D/g, '')
  } else {
    rawDigits.value = val.replace(/\D/g, '')
  }
}

watch(
  () => props.modelValue,
  async (v) => {
    setDigitsFromModel(v)
    await nextTick()
    updateWidth()
  },
  { immediate: true }
)

const onInput = async (e: Event) => {
  const t = e.target as HTMLInputElement
  const digits = t.value.replace(/\D/g, '')
  rawDigits.value = digits
  emit('update:modelValue', digits ? Number(digits) : null)
  await nextTick()
  updateWidth()
}

const allowedKeys = new Set([
  'Backspace',
  'Delete',
  'ArrowLeft',
  'ArrowRight',
  'Home',
  'End',
  'Tab'
])

const onKeydown = (e: KeyboardEvent) => {
  if (allowedKeys.has(e.key)) return
  if (/^[0-9]$/.test(e.key)) return
  e.preventDefault()
}

onMounted(() => {
  updateWidth()
})
</script>

<style scoped>
/* Ensure measurement uses same font/size as input */
span { font: inherit; }
</style>