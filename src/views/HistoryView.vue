<script setup>
import { ref } from 'vue';
import { RouterLink } from 'vue-router';
import {
  History,
  Play,
  Trash2,
  Heart,
  Clock,
  ArrowRight,
  Gamepad2,
} from 'lucide-vue-next';
import { useGameLibrary } from '../composables/useGameLibrary.js';

const {
  history,
  historyCount,
  isFavorite,
  toggleFavorite,
  recordPlay,
  removeHistoryItem,
  clearHistory,
  formatRelativeTime,
} = useGameLibrary();

const brokenImages = ref({});

const handleImgError = (id) => {
  brokenImages.value[id] = true;
};

const handleClearAll = () => {
  if (historyCount.value === 0) return;
  const confirmed = window.confirm(
    'Hapus semua riwayat bermain? Tindakan ini tidak dapat dibatalkan.'
  );
  if (confirmed) {
    clearHistory();
  }
};
</script>

<template>
  <div>
    <!-- Header -->
    <section class="mb-8 flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
      <div class="max-w-2xl">
        <h1 class="text-3xl font-semibold tracking-tight text-zinc-900 sm:text-4xl">
          Riwayat bermain
        </h1>
        <p class="mt-2 text-base leading-relaxed text-zinc-600">
          Game yang baru kamu buka demonya di perangkat ini. Disimpan maksimal 10 game terakhir.
        </p>
      </div>

      <button
        v-if="historyCount > 0"
        type="button"
        @click="handleClearAll"
        aria-label="Hapus semua riwayat bermain"
        class="inline-flex items-center gap-2 self-start rounded-lg border border-zinc-200 bg-white px-3.5 py-2 text-sm font-medium text-zinc-900 transition-colors hover:bg-zinc-50 focus-visible:outline-2 focus-visible:outline-blue-600 sm:self-auto"
      >
        <Trash2 class="h-4 w-4 text-zinc-500" />
        <span>Hapus semua</span>
      </button>
    </section>

    <!-- Daftar -->
    <section v-if="historyCount > 0" class="divide-y divide-zinc-200 border-y border-zinc-200">
      <article
        v-for="(item, index) in history"
        :key="item.id"
        class="flex flex-col gap-4 py-4 sm:flex-row sm:items-center sm:justify-between"
      >
        <div class="flex min-w-0 items-center gap-4">
          <!-- Thumbnail -->
          <div class="relative h-16 w-24 shrink-0 overflow-hidden rounded-lg bg-zinc-100 sm:h-20 sm:w-32">
            <img
              v-if="!brokenImages[item.id]"
              :src="item.thumbnail"
              :alt="item.title"
              @error="handleImgError(item.id)"
              class="h-full w-full object-cover"
            />
            <div
              v-else
              class="flex h-full w-full items-center justify-center text-zinc-400"
            >
              <Gamepad2 class="h-6 w-6" />
            </div>
          </div>

          <!-- Info -->
          <div class="min-w-0">
            <h2 class="truncate text-base font-semibold text-zinc-900">
              {{ item.title }}
            </h2>
            <div class="mt-1 flex flex-wrap items-center gap-x-3 gap-y-1 text-sm text-zinc-500">
              <span>{{ item.category }}</span>
              <span class="inline-flex items-center gap-1">
                <Clock class="h-3.5 w-3.5" />
                {{ formatRelativeTime(item.visitedAt) }}
              </span>
              <span
                v-if="index === 0"
                class="rounded-md bg-blue-50 px-1.5 py-0.5 text-xs font-semibold text-blue-700"
              >
                Terakhir
              </span>
            </div>
          </div>
        </div>

        <!-- Aksi -->
        <div class="flex items-center gap-2 sm:shrink-0">
          <a
            :href="item.demoUrl"
            target="_blank"
            rel="noopener noreferrer"
            @click="recordPlay(item.id)"
            :aria-label="`Mainkan lagi ${item.title} di tab baru`"
            class="mr-auto inline-flex items-center gap-2 rounded-lg bg-blue-600 px-3.5 py-2 text-sm font-medium text-white transition-colors hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600 sm:mr-0"
          >
            <Play class="h-4 w-4 fill-current" />
            <span>Mainkan lagi</span>
          </a>

          <button
            type="button"
            @click="toggleFavorite(item.id)"
            :aria-label="
              isFavorite(item.id)
                ? `Hapus ${item.title} dari favorit`
                : `Tambahkan ${item.title} ke favorit`
            "
            :aria-pressed="isFavorite(item.id)"
            :title="isFavorite(item.id) ? 'Hapus dari favorit' : 'Simpan ke favorit'"
            :class="[
              'inline-flex h-9 w-9 items-center justify-center rounded-lg border transition-colors focus-visible:outline-2 focus-visible:outline-blue-600',
              isFavorite(item.id)
                ? 'border-blue-200 bg-blue-50 text-blue-600 hover:bg-blue-100'
                : 'border-zinc-200 bg-white text-zinc-500 hover:bg-zinc-50 hover:text-zinc-900',
            ]"
          >
            <Heart :class="['h-4 w-4', isFavorite(item.id) ? 'fill-current' : '']" />
          </button>

          <button
            type="button"
            @click="removeHistoryItem(item.id)"
            :aria-label="`Hapus ${item.title} dari riwayat`"
            title="Hapus dari riwayat"
            class="inline-flex h-9 w-9 items-center justify-center rounded-lg border border-zinc-200 bg-white text-zinc-500 transition-colors hover:bg-zinc-50 hover:text-zinc-900 focus-visible:outline-2 focus-visible:outline-blue-600"
          >
            <Trash2 class="h-4 w-4" />
          </button>
        </div>
      </article>
    </section>

    <!-- Kosong -->
    <section
      v-else
      class="rounded-lg border border-dashed border-zinc-300 px-6 py-16 text-center"
    >
      <div class="mx-auto mb-4 flex h-10 w-10 items-center justify-center rounded-lg bg-blue-50 text-blue-600">
        <History class="h-5 w-5" />
      </div>
      <h2 class="text-base font-semibold text-zinc-900">Belum ada riwayat bermain</h2>
      <p class="mx-auto mb-6 mt-1 max-w-md text-sm leading-relaxed text-zinc-600">
        Setiap kali kamu membuka demo game, catatannya muncul di sini agar mudah dimainkan lagi.
      </p>
      <RouterLink
        to="/game"
        class="inline-flex items-center gap-2 rounded-lg bg-blue-600 px-4 py-2 text-sm font-medium text-white transition-colors hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
      >
        <span>Jelajahi game</span>
        <ArrowRight class="h-4 w-4" />
      </RouterLink>
    </section>
  </div>
</template>