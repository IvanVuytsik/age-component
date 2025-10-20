<template>
  <div class="max-w-lg mx-auto py-20">
    <div class="flex flex-col gap-6">
      <div class="flex items-center gap-2">
        <div class="bg-gray-300 rounded-full w-14 h-14"></div>
        <div>
          <label for="hours-old-1">{{ student.name }} is</label>
          <div class="flex gap-2 items-end">
            <NumericInput
              v-model="age1"
              id="hours-old-1"
              name="hours-old-1"
              :minWidth="72"
            />
            <div class="text">hours old</div>
          </div>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <div class="bg-gray-300 rounded-full w-14 h-14"></div>
        <div>
          <label for="hours-old-2">{{ student.name }} is</label>
          <div class="flex gap-2 items-end">
            <NumericInput
              v-model="age2"
              id="hours-old-2"
              name="hours-old-2"
              :minWidth="72"
            />
            <div class="text">hours old</div>
          </div>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <div class="bg-gray-300 rounded-full w-14 h-14"></div>
        <div>
          <label for="hours-old-3">{{ student.name }} is</label>
          <div class="flex gap-2 items-end">
            <NumericInput
              v-model="age3"
              id="hours-old-3"
              name="hours-old-3"
              :minWidth="72"
            />
            <div class="text">hours old</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import NumericInput from './components/NumericInput.vue'

const student = {
  name: 'Hugh',
  image: null,
}

const age1 = ref<number | null>(null)
const age2 = ref<number | null>(null)
const age3 = ref<number | null>(null)
</script>

<style></style>
