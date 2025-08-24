<script setup>
import { ref, computed } from 'vue'

const keys = [
  { id: 'C', label: 'Do' },
  { id: 'Db', label: 'Do#/Reb' },
  { id: 'D', label: 'Re' },
  { id: 'Eb', label: 'Re#/Mib' },
  { id: 'E', label: 'Mi' },
  { id: 'F', label: 'Fa' },
  { id: 'Gb', label: 'Fa#/Solb' },
  { id: 'G', label: 'Sol' },
  { id: 'Ab', label: 'Sol#/Lab' },
  { id: 'A', label: 'La' },
  { id: 'Bb', label: 'La#/Sib' },
  { id: 'B', label: 'Si' }
]

const majorMap = {
  C: ['C', 'Dm', 'Em', 'F', 'G', 'Am', 'B°'],
  Db: ['Db', 'Ebm', 'Fm', 'Gb', 'Ab', 'Bbm', 'C°'],
  D: ['D', 'Em', 'F#m', 'G', 'A', 'Bm', 'C#°'],
  Eb: ['Eb', 'Fm', 'Gm', 'Ab', 'Bb', 'Cm', 'D°'],
  E: ['E', 'F#m', 'G#m', 'A', 'B', 'C#m', 'D#°'],
  F: ['F', 'Gm', 'Am', 'Bb', 'C', 'Dm', 'E°'],
  Gb: ['Gb', 'Abm', 'Bbm', 'Cb', 'Db', 'Ebm', 'F°'],
  G: ['G', 'Am', 'Bm', 'C', 'D', 'Em', 'F#°'],
  Ab: ['Ab', 'Bbm', 'Cm', 'Db', 'Eb', 'Fm', 'G°'],
  A: ['A', 'Bm', 'C#m', 'D', 'E', 'F#m', 'G#°'],
  Bb: ['Bb', 'Cm', 'Dm', 'Eb', 'F', 'Gm', 'A°'],
  B: ['B', 'C#m', 'D#m', 'E', 'F#', 'G#m', 'A#°']
}

const relMinorMap = {
  C: 'Lam (Am)',
  Db: 'Sibm (Bbm) / La#m (A#m)',
  D: 'Sim (Bm)',
  Eb: 'Dom (Cm)',
  E: 'Do#m (C#m)',
  F: 'Rem (Dm)',
  Gb: 'Mibm (Ebm) / Re#m (D#m)',
  G: 'Mim (Em)',
  Ab: 'Fam (Fm)',
  A: 'Fa#m (F#m)',
  Bb: 'Solm (Gm)',
  B: 'Sol#m (G#m) / Labm (Abm)'
}

const romanMajor = ['I', 'ii', 'iii', 'IV', 'V', 'vi', 'vii°']
const romanMinor = ['Im', 'II°', '♭III', 'IVm', 'Vm', '♭VI', '♭VII']

const selectedKey = ref(keys[0])
const relativeMinor = computed(() => relMinorMap[selectedKey.value.id])
const majorChords = computed(() => majorMap[selectedKey.value.id])
const naturalMinorChords = computed(() => {
  const m = majorChords.value
  return [m[5], m[6], m[0], m[1], m[2], m[3], m[4]]
})
</script>

<template>
  <div class="max-w-6xl mx-auto p-4 sm:p-6 lg:p-8">
    <header class="mb-6 space-y-1">
      <h1 class="text-2xl sm:text-3xl font-bold tracking-tight">
        Armonización Mayor y Menor Natural
      </h1>
      <p class="text-sm text-neutral-500 dark:text-neutral-400">
        Fórmulas:
        <span class="font-mono">I · ii · iii · IV · V · vi · vii°</span> y
        <span class="font-mono">Im · II° · ♭III · IVm · Vm · ♭VI · ♭VII</span>
      </p>
    </header>

    <!-- Fila del selector + badge -->
    <section
      class="bg-white/80 dark:bg-neutral-900/60 backdrop-blur rounded-2xl border border-neutral-200 dark:border-neutral-800 p-4 sm:p-5 mb-6 grid gap-4 md:grid-cols-[1fr_auto] items-center">
      <div>
        <label class="block text-sm font-medium mb-2">Tonalidad mayor</label>

        <!-- Select nativo con Tailwind -->
        <div class="relative">
          <select v-model="selectedKey" class="block w-full appearance-none rounded-xl border border-neutral-300 dark:border-neutral-700
           bg-white dark:bg-neutral-900 text-neutral-900 dark:text-neutral-100
           px-4 py-3 pr-10 text-base leading-tight
           focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500
           transition">
            <option v-for="k in keys" :key="k.id" :value="k">
              {{ k.label }}
            </option>
          </select>

          <!-- Chevron -->
          <svg class="pointer-events-none absolute right-3 top-1/2 -translate-y-1/2 h-5 w-5 opacity-70"
            viewBox="0 0 20 20" fill="currentColor" aria-hidden="true">
            <path fill-rule="evenodd"
              d="M5.23 7.21a.75.75 0 011.06.02L10 11.17l3.71-3.94a.75.75 0 111.08 1.04l-4.25 4.5a.75.75 0 01-1.08 0l-4.25-4.5a.75.75 0 01.02-1.06z"
              clip-rule="evenodd" />
          </svg>
        </div>

      </div>

      <div class="md:justify-self-end">
        <span
          class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-sm font-medium bg-emerald-600 text-white">
          Relativa menor: <b>{{ relativeMinor }}</b>
        </span>
      </div>
    </section>

    <main class="grid gap-6 md:grid-cols-2">
      <!-- Mayor -->
      <section
        class="bg-white/80 dark:bg-neutral-900/60 rounded-2xl border border-neutral-200 dark:border-neutral-800 p-4 sm:p-5">
        <header class="flex items-baseline justify-between mb-3">
          <h2 class="text-lg sm:text-xl font-semibold">Escala Mayor — {{ selectedKey.label }}</h2>
          <span class="text-xs sm:text-sm text-neutral-500">Fórmula: I · ii · iii · IV · V · vi · vii°</span>
        </header>

        <div class="overflow-x-auto -mx-2 sm:mx-0">
          <table class="min-w-full text-sm">
            <thead>
              <tr class="text-left border-b border-neutral-200 dark:border-neutral-800">
                <th class="py-2 pr-4">Grado</th>
                <th class="py-2">Acorde</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(ch, i) in majorChords" :key="i"
                class="border-b border-neutral-100 dark:border-neutral-800/60">
                <td class="py-2 pr-4 font-semibold">{{ romanMajor[i] }}</td>
                <td class="py-2 font-mono">{{ ch }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>

      <!-- Menor natural -->
      <section
        class="bg-white/80 dark:bg-neutral-900/60 rounded-2xl border border-neutral-200 dark:border-neutral-800 p-4 sm:p-5">
        <header class="flex items-baseline justify-between mb-3">
          <h2 class="text-lg sm:text-xl font-semibold">Escala Menor Natural — {{ relativeMinor }}</h2>
          <span class="text-xs sm:text-sm text-neutral-500">Fórmula: Im · II° · ♭III · IVm · Vm · ♭VI · ♭VII</span>
        </header>

        <div class="overflow-x-auto -mx-2 sm:mx-0">
          <table class="min-w-full text-sm">
            <thead>
              <tr class="text-left border-b border-neutral-200 dark:border-neutral-800">
                <th class="py-2 pr-4">Grado</th>
                <th class="py-2">Acorde</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(ch, i) in naturalMinorChords" :key="i"
                class="border-b border-neutral-100 dark:border-neutral-800/60">
                <td class="py-2 pr-4 font-semibold">{{ romanMinor[i] }}</td>
                <td class="py-2 font-mono">{{ ch }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped lang="postcss">
:deep(.p-dropdown-panel) {
  @apply bg-white dark:bg-neutral-900 border border-neutral-200 dark:border-neutral-700 rounded-xl shadow-xl z-50;
}

:deep(.p-dropdown-items) {
  @apply max-h-72 overflow-auto;
}

:deep(.p-dropdown-item) {
  @apply px-3 py-2 cursor-pointer hover:bg-neutral-100 dark:hover:bg-neutral-800;
}
</style>
