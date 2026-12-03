<script setup>
import { ref, watch, computed } from 'vue';
import { Play, Github, Info, Heart } from 'lucide-vue-next';
import { useGameLibrary } from '../composables/useGameLibrary.js';
import { isSafeExternalUrl } from '../utils/urlValidator.js';

const props = defineProps({
  game: {
    type: Object,
    required: true
  }
});

const emit = defineEmits(['select', 'play']);

const { isFavorite, toggleFavorite } = useGameLibrary();

const imgSrc = ref(props.game?.thumbnail || '');
const hasError = ref(false);

const favorited = computed(() => isFavorite(props.game?.id));
const hasValidDemo = computed(() => isSafeExternalUrl(props.game?.demoUrl));
const hasValidRepo = computed(() => isSafeExternalUrl(props.game?.repoUrl));

watch(
  () => props.game?.thumbnail,
  (nextThumb) => {
    imgSrc.value = nextThumb || '';
    hasError.value = false;
  }
);

const handleImgError = () => {
  if (
    props.game?.fallbackThumbnail &&
    imgSrc.value !== props.game.fallbackThumbnail
  ) {
    imgSrc.value = props.game.fallbackThumbnail;
    return;
  }
  hasError.value = true;
};

const handleToggleFavorite = () => {
  if (props.game?.id !== undefined) {
    toggleFavorite(props.game.id);
  }
};

const handlePlayClick = () => {
  if (props.game && hasValidDemo.value) {
    emit('play', props.game);
  }
};
</script>

<template>
  <article
    class="flex flex-col justify-between rounded-xl border border-zinc-200 bg-white p-4 transition-colors hover:border-zinc-300"
  >
    <div>
      <!-- Thumbnail -->
      <div class="relative mb-4 aspect-video w-full overflow-hidden rounded-lg bg-zinc-100">
        <img
          v-if="imgSrc && !hasError"
          :src="imgSrc"
          :alt="game?.title || 'Preview karya'"
          @click="$emit('select', game)"
          @error="handleImgError"
          class="h-full w-full cursor-pointer object-cover"
        />
        <div
          v-else
          @click="$emit('select', game)"
          class="flex h-full w-full cursor-pointer flex-col items-center justify-center gap-1 bg-zinc-100 px-4 text-center"
        >
          <span class="text-xs font-medium text-blue-600">gabut.lab</span>
          <span class="text-sm font-semibold text-zinc-800">
            {{ game?.title || 'Eksperimen Kode' }}
          </span>
        </div>

        <!-- Tombol Favorit -->
        <button
          type="button"
          @click.stop="handleToggleFavorite"
          :aria-label="
            favorited
              ? `Hapus ${game?.title || 'game'} dari favorit`
              : `Tambahkan ${game?.title || 'game'} ke favorit`
          "
          :aria-pressed="favorited"
          :title="favorited ? 'Hapus dari favorit' : 'Simpan ke favorit'"
          :class="[
            'absolute left-2.5 top-2.5 inline-flex h-9 w-9 items-center justify-center rounded-lg border bg-white/95 transition-colors focus-visible:outline-2 focus-visible:outline-blue-600',
            favorited
              ? 'border-blue-200 text-blue-600'
              : 'border-zinc-200 text-zinc-500 hover:text-zinc-900'
          ]"
        >
          <Heart :class="['h-4 w-4', favorited ? 'fill-current' : '']" />
        </button>

        <!-- Kategori -->
        <span
          v-if="game?.category"
          class="pointer-events-none absolute right-2.5 top-2.5 rounded-md border border-zinc-200 bg-white/95 px-2 py-1 text-xs font-medium text-zinc-700"
        >
          {{ game.category }}
        </span>
      </div>

      <!-- Judul & info -->
      <div class="mb-2 flex items-start justify-between gap-2">
        <h3
          @click="$emit('select', game)"
          class="cursor-pointer text-lg font-semibold tracking-tight text-zinc-900 transition-colors hover:text-blue-600"
        >
          {{ game?.title || 'Tanpa Judul' }}
        </h3>
        <button
          type="button"
          @click="$emit('select', game)"
          title="Catatan di balik layar"
          aria-label="Catatan di balik layar"
          class="shrink-0 rounded-lg p-1.5 text-zinc-500 transition-colors hover:bg-zinc-100 hover:text-zinc-900 focus-visible:outline-2 focus-visible:outline-blue-600"
        >
          <Info class="h-4 w-4" />
        </button>
      </div>

      <!-- Deskripsi -->
      <p class="mb-4 line-clamp-2 text-sm leading-relaxed text-zinc-600">
        {{ game?.description || '' }}
      </p>

      <!-- Tag -->
      <div v-if="Array.isArray(game?.tags) && game.tags.length > 0" class="mb-4 flex flex-wrap gap-1.5">
        <span
          v-for="tag in game.tags"
          :key="tag"
          class="rounded-md bg-zinc-100 px-2 py-1 text-xs font-medium text-zinc-600"
        >
          {{ tag }}
        </span>
      </div>
    </div>

    <!-- Aksi -->
    <div class="grid grid-cols-2 gap-2.5">
      <button
        v-if="hasValidDemo"
        type="button"
        @click="handlePlayClick"
        :aria-label="`Mainkan embed ${game?.title || 'game'}`"
        class="inline-flex items-center justify-center gap-2 rounded-lg bg-blue-600 px-4 py-2.5 text-sm font-medium text-white transition-colors hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
      >
        <Play class="h-4 w-4 fill-current" />
        <span>Mainkan</span>
      </button>
      <span
        v-else
        class="inline-flex cursor-not-allowed items-center justify-center gap-2 rounded-lg bg-zinc-100 px-4 py-2.5 text-sm font-medium text-zinc-400"
      >
        <Play class="h-4 w-4" />
        <span>Mainkan</span>
      </span>

      <a
        v-if="hasValidRepo"
        :href="game.repoUrl"
        target="_blank"
        rel="noopener noreferrer"
        :aria-label="`Lihat kode sumber ${game?.title || 'game'} di GitHub`"
        class="inline-flex items-center justify-center gap-2 rounded-lg border border-zinc-200 bg-white px-4 py-2.5 text-sm font-medium text-zinc-900 transition-colors hover:bg-zinc-50 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
      >
        <Github class="h-4 w-4" />
        <span>Kode</span>
      </a>
      <span
        v-else
        class="inline-flex cursor-not-allowed items-center justify-center gap-2 rounded-lg border border-zinc-100 bg-zinc-50 px-4 py-2.5 text-sm font-medium text-zinc-400"
      >
        <Github class="h-4 w-4" />
        <span>Kode</span>
      </span>
    </div>
  </article>
</template>