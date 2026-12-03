<script setup>
import { ref, computed, watch, onUnmounted } from 'vue';
import { RouterLink } from 'vue-router';
import { Search, X, Heart, History } from 'lucide-vue-next';
import { gamesList } from '../data/games.js';
import { useGameLibrary } from '../composables/useGameLibrary.js';
import { isSafeExternalUrl } from '../utils/urlValidator.js';
import GameCard from '../components/GameCard.vue';
import GameModal from '../components/GameModal.vue';
import GameEmbedModal from '../components/GameEmbedModal.vue';

const { isFavorite, favoriteCount, historyCount, recordPlay } = useGameLibrary();

const collectionTab = ref('all'); // 'all' | 'favorites'
const selectedCategory = ref('Semua');
const searchQuery = ref('');
const activeGame = ref(null);
const activeEmbedGame = ref(null);

const categories = computed(() => {
  const uniqueCategories = new Set(gamesList.map((item) => item.category));
  return ['Semua', ...Array.from(uniqueCategories)];
});

const filteredGames = computed(() => {
  const keyword = searchQuery.value.trim().toLowerCase();

  return gamesList.filter((game) => {
    const matchesTab = collectionTab.value === 'all' || isFavorite(game.id);

    const matchesCategory =
      selectedCategory.value === 'Semua' || game.category === selectedCategory.value;

    const matchesKeyword =
      !keyword ||
      game.title.toLowerCase().includes(keyword) ||
      game.description.toLowerCase().includes(keyword) ||
      game.tags.some((tag) => tag.toLowerCase().includes(keyword));

    return matchesTab && matchesCategory && matchesKeyword;
  });
});

const isEmptyFavoritesOnly = computed(
  () =>
    collectionTab.value === 'favorites' &&
    favoriteCount.value === 0 &&
    selectedCategory.value === 'Semua' &&
    !searchQuery.value.trim()
);

const resetFilters = () => {
  collectionTab.value = 'all';
  selectedCategory.value = 'Semua';
  searchQuery.value = '';
};

const openDetailModal = (game) => {
  activeEmbedGame.value = null;
  activeGame.value = game;
};

const closeDetailModal = () => {
  activeGame.value = null;
};

const openEmbedModal = (game) => {
  if (!game || !isSafeExternalUrl(game.demoUrl)) return;
  activeGame.value = null;
  activeEmbedGame.value = game;
  recordPlay(game);
};

const closeEmbedModal = () => {
  activeEmbedGame.value = null;
};

watch([activeGame, activeEmbedGame], ([detailModal, embedModal]) => {
  if (typeof document !== 'undefined') {
    document.body.style.overflow = detailModal || embedModal ? 'hidden' : '';
  }
});

onUnmounted(() => {
  if (typeof document !== 'undefined') {
    document.body.style.overflow = '';
  }
});
</script>

<template>
  <div>
    <!-- Header -->
    <section class="mb-8 flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
      <div class="max-w-2xl">
        <h1 class="text-3xl font-semibold tracking-tight text-zinc-900 sm:text-4xl">
          Koleksi mini-game
        </h1>
        <p class="mt-2 text-base leading-relaxed text-zinc-600">
          Mainkan langsung di layar embed atau buka di tab baru, simpan favoritmu, dan lihat riwayat bermain.
        </p>
      </div>

      <RouterLink
        to="/riwayat"
        class="inline-flex items-center gap-2 self-start rounded-lg border border-zinc-200 bg-white px-3.5 py-2 text-sm font-medium text-zinc-900 transition-colors hover:bg-zinc-50 focus-visible:outline-2 focus-visible:outline-blue-600 sm:self-auto"
      >
        <History class="h-4 w-4 text-zinc-500" />
        <span>Riwayat</span>
        <span
          v-if="historyCount > 0"
          class="rounded-md bg-blue-50 px-1.5 py-0.5 text-xs font-semibold text-blue-700"
        >
          {{ historyCount }}
        </span>
      </RouterLink>
    </section>

    <!-- Toolbar -->
    <section class="mb-8 space-y-4 border-y border-zinc-200 py-4">
      <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
        <div
          role="tablist"
          aria-label="Filter koleksi game"
          class="inline-flex self-start rounded-lg bg-zinc-100 p-1"
        >
          <button
            type="button"
            role="tab"
            :aria-selected="collectionTab === 'all'"
            @click="collectionTab = 'all'"
            :class="[
              'rounded-md px-3.5 py-1.5 text-sm font-medium transition-colors focus-visible:outline-2 focus-visible:outline-blue-600',
              collectionTab === 'all'
                ? 'bg-white text-zinc-900 shadow-xs'
                : 'text-zinc-600 hover:text-zinc-900'
            ]"
          >
            Semua ({{ gamesList.length }})
          </button>

          <button
            type="button"
            role="tab"
            :aria-selected="collectionTab === 'favorites'"
            @click="collectionTab = 'favorites'"
            :class="[
              'inline-flex items-center gap-1.5 rounded-md px-3.5 py-1.5 text-sm font-medium transition-colors focus-visible:outline-2 focus-visible:outline-blue-600',
              collectionTab === 'favorites'
                ? 'bg-white text-zinc-900 shadow-xs'
                : 'text-zinc-600 hover:text-zinc-900'
            ]"
          >
            <Heart :class="['h-3.5 w-3.5', collectionTab === 'favorites' ? 'fill-blue-600 text-blue-600' : '']" />
            <span>Favorit ({{ favoriteCount }})</span>
          </button>
        </div>

        <div class="relative w-full sm:w-72">
          <Search
            class="pointer-events-none absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-zinc-400"
          />
          <input
            v-model="searchQuery"
            type="text"
            aria-label="Cari judul, deskripsi, atau stack"
            placeholder="Cari judul, deskripsi, atau stack"
            class="w-full rounded-lg border border-zinc-200 bg-white py-2 pl-9 pr-9 text-sm text-zinc-900 placeholder:text-zinc-400 transition-colors focus:border-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-600/15"
          />
          <button
            v-if="searchQuery"
            type="button"
            @click="searchQuery = ''"
            aria-label="Hapus pencarian"
            class="absolute right-2 top-1/2 -translate-y-1/2 rounded-md p-1 text-zinc-400 transition-colors hover:bg-zinc-100 hover:text-zinc-700"
          >
            <X class="h-4 w-4" />
          </button>
        </div>
      </div>

      <!-- Kategori: scroll horizontal di mobile, wrap di desktop -->
      <div class="-mx-5 flex gap-2 overflow-x-auto px-5 pb-1 [scrollbar-width:none] sm:mx-0 sm:flex-wrap sm:overflow-visible sm:px-0 sm:pb-0">
        <button
          v-for="category in categories"
          :key="category"
          type="button"
          @click="selectedCategory = category"
          :class="[
            'shrink-0 rounded-lg border px-3 py-1.5 text-sm font-medium transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600',
            selectedCategory === category
              ? 'border-blue-600 bg-blue-600 text-white'
              : 'border-zinc-200 bg-white text-zinc-600 hover:bg-zinc-50 hover:text-zinc-900'
          ]"
        >
          {{ category }}
        </button>
      </div>
    </section>

    <!-- Grid -->
    <section
      v-if="filteredGames.length > 0"
      class="grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-3"
    >
      <GameCard
        v-for="game in filteredGames"
        :key="game.id"
        :game="game"
        @select="openDetailModal"
        @play="openEmbedModal"
      />
    </section>

    <!-- Kosong: belum ada favorit -->
    <section
      v-else-if="isEmptyFavoritesOnly"
      class="rounded-lg border border-dashed border-zinc-300 px-6 py-16 text-center"
    >
      <div class="mx-auto mb-4 flex h-10 w-10 items-center justify-center rounded-lg bg-blue-50 text-blue-600">
        <Heart class="h-5 w-5" />
      </div>
      <h2 class="text-base font-semibold text-zinc-900">Belum ada game favorit</h2>
      <p class="mx-auto mb-6 mt-1 max-w-md text-sm leading-relaxed text-zinc-600">
        Klik ikon hati pada kartu atau detail game untuk menyimpannya di sini.
      </p>
      <button
        type="button"
        @click="collectionTab = 'all'"
        class="rounded-lg bg-blue-600 px-4 py-2 text-sm font-medium text-white transition-colors hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
      >
        Lihat semua game
      </button>
    </section>

    <!-- Kosong: filter tidak cocok -->
    <section
      v-else
      class="rounded-lg border border-dashed border-zinc-300 px-6 py-16 text-center"
    >
      <h2 class="text-base font-semibold text-zinc-900">Tidak ada game yang cocok</h2>
      <p class="mb-6 mt-1 text-sm text-zinc-600">
        Ubah kata kunci atau kategori, atau kembali ke semua game.
      </p>
      <button
        type="button"
        @click="resetFilters"
        class="rounded-lg border border-zinc-200 bg-white px-4 py-2 text-sm font-medium text-zinc-900 transition-colors hover:bg-zinc-50 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
      >
        Reset filter
      </button>
    </section>

    <!-- Detail Modal -->
    <GameModal
      v-if="activeGame"
      :game="activeGame"
      @close="closeDetailModal"
      @play="openEmbedModal"
    />

    <!-- Embed Modal -->
    <GameEmbedModal
      v-if="activeEmbedGame"
      :game="activeEmbedGame"
      @close="closeEmbedModal"
    />
  </div>
</template>