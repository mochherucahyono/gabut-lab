<script setup>
import { Play, Code2 } from 'lucide-vue-next';
import { gamesList } from '../data/games.js';

const categoryCount = new Set(gamesList.map((game) => game.category)).size;

const stats = [
  { value: gamesList.length, label: 'Karya & eksperimen' },
  { value: categoryCount, label: 'Kategori genre' },
  { value: '100%', label: 'Demo & kode terbuka' },
];
</script>

<template>
  <section class="max-w-3xl">
    <h1 class="text-4xl font-semibold tracking-tight text-zinc-900 sm:text-5xl sm:leading-[1.1]">
      Ide iseng yang berubah jadi mini-game dan karya gabut.
    </h1>

    <p class="mt-6 max-w-xl text-base leading-relaxed text-zinc-600 sm:text-lg">
      Saya <span class="font-medium text-zinc-900">Heru</span>. Di sini saya merangkum mini-game dan eksperimen kode yang lahir dari rasa penasaran dan waktu luang. Setiap karya bisa langsung dimainkan di browser, dan kode sumbernya terbuka di GitHub.
    </p>

    <div class="mt-8 flex flex-col gap-3 sm:flex-row">
      <RouterLink
        to="/game"
        class="inline-flex items-center justify-center gap-2 rounded-lg bg-blue-600 px-5 py-3 text-sm font-medium text-white transition-colors hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600 sm:text-base"
      >
        <Play class="h-4 w-4 fill-current" />
        <span>Mainkan karya</span>
      </RouterLink>

      <RouterLink
        to="/tentang"
        class="inline-flex items-center justify-center gap-2 rounded-lg border border-zinc-200 bg-white px-5 py-3 text-sm font-medium text-zinc-900 transition-colors hover:bg-zinc-50 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600 sm:text-base"
      >
        <Code2 class="h-4 w-4 text-zinc-500" />
        <span>Tentang proyek</span>
      </RouterLink>
    </div>

    <dl class="mt-14 grid grid-cols-3 divide-x divide-zinc-200 border-y border-zinc-200 sm:mt-20">
      <div
        v-for="stat in stats"
        :key="stat.label"
        class="flex flex-col px-3 py-5 first:pl-0 sm:px-6 sm:py-6 sm:first:pl-0"
      >
        <dt class="order-2 text-xs text-zinc-500 sm:text-sm">{{ stat.label }}</dt>
        <dd class="order-1 text-2xl font-semibold tracking-tight text-blue-600 sm:text-3xl">{{ stat.value }}</dd>
      </div>
    </dl>
  </section>
</template>