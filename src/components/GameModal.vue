<script setup>
import { computed, onMounted, onUnmounted } from 'vue';
import { X, Play, Github, Heart } from 'lucide-vue-next';
import { useGameLibrary } from '../composables/useGameLibrary.js';
import { isSafeExternalUrl } from '../utils/urlValidator.js';

const props = defineProps({
  game: {
    type: Object,
    required: true
  }
});

const emit = defineEmits(['close', 'play']);

const { isFavorite, toggleFavorite } = useGameLibrary();

const favorited = computed(() => isFavorite(props.game?.id));
const hasValidDemo = computed(() => isSafeExternalUrl(props.game?.demoUrl));
const hasValidRepo = computed(() => isSafeExternalUrl(props.game?.repoUrl));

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

const handleKeydown = (e) => {
  if (e.key === 'Escape') emit('close');
};

onMounted(() => window.addEventListener('keydown', handleKeydown));
onUnmounted(() => window.removeEventListener('keydown', handleKeydown));
</script>

<template>
  <div
    @click.self="emit('close')"
    role="dialog"
    aria-modal="true"
    :aria-labelledby="`modal-title-${game?.id}`"
    class="fixed inset-0 z-50 flex items-end justify-center bg-zinc-900/40 sm:items-center sm:p-6"
  >
    <div class="max-h-[92dvh] w-full max-w-lg overflow-y-auto rounded-t-xl border border-zinc-200 bg-white p-5 sm:rounded-xl sm:p-6">
      <div class="mb-4 flex items-center justify-between gap-3">
        <span
          v-if="game?.category"
          class="rounded-md bg-blue-50 px-2 py-1 text-xs font-semibold text-blue-700"
        >
          {{ game.category }}
        </span>
        <span v-else />

        <div class="flex items-center gap-2">
          <button
            type="button"
            @click="handleToggleFavorite"
            :aria-label="
              favorited
                ? `Hapus ${game?.title || 'game'} dari favorit`
                : `Tambahkan ${game?.title || 'game'} ke favorit`
            "
            :title="
              favorited
                ? `Hapus ${game?.title || 'game'} dari favorit`
                : `Tambahkan ${game?.title || 'game'} ke favorit`
            "
            :aria-pressed="favorited"
            :class="[
              'inline-flex items-center gap-1.5 rounded-lg border px-3 py-1.5 text-sm font-medium transition-colors focus-visible:outline-2 focus-visible:outline-blue-600',
              favorited
                ? 'border-blue-200 bg-blue-50 text-blue-700 hover:bg-blue-100'
                : 'border-zinc-200 bg-white text-zinc-700 hover:bg-zinc-50'
            ]"
          >
            <Heart :class="['h-4 w-4', favorited ? 'fill-current' : '']" />
            <span>{{ favorited ? 'Difavoritkan' : 'Favorit' }}</span>
          </button>

          <button
            type="button"
            @click="emit('close')"
            aria-label="Tutup modal"
            title="Tutup modal"
            class="inline-flex h-9 w-9 items-center justify-center rounded-lg text-zinc-500 transition-colors hover:bg-zinc-100 hover:text-zinc-900 focus-visible:outline-2 focus-visible:outline-blue-600"
          >
            <X class="h-5 w-5" />
          </button>
        </div>
      </div>

      <h3 :id="`modal-title-${game?.id}`" class="mb-2 text-2xl font-semibold tracking-tight text-zinc-900">
        {{ game?.title || 'Tanpa Judul' }}
      </h3>

      <p class="mb-5 text-base leading-relaxed text-zinc-600">
        {{ game?.description || '' }}
      </p>

      <div v-if="Array.isArray(game?.tags) && game.tags.length > 0" class="mb-5 flex flex-wrap gap-1.5">
        <span
          v-for="tag in game.tags"
          :key="tag"
          class="rounded-md bg-zinc-100 px-2 py-1 text-xs font-medium text-zinc-600"
        >
          {{ tag }}
        </span>
      </div>

      <div v-if="game?.notes" class="mb-6 rounded-lg border border-zinc-200 bg-zinc-50 p-4 text-sm leading-relaxed text-zinc-600">
        <h4 class="mb-1 font-semibold text-zinc-900">Catatan di balik layar</h4>
        <p>{{ game.notes }}</p>
      </div>

      <div class="flex flex-col gap-2.5 sm:flex-row">
        <button
          v-if="hasValidDemo"
          type="button"
          @click="handlePlayClick"
          :aria-label="`Mainkan embed ${game?.title || 'game'}`"
          class="inline-flex flex-1 items-center justify-center gap-2 rounded-lg bg-blue-600 px-5 py-2.5 text-sm font-medium text-white transition-colors hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
        >
          <Play class="h-4 w-4 fill-current" />
          <span>Mainkan</span>
        </button>
        <span
          v-else
          class="inline-flex flex-1 cursor-not-allowed items-center justify-center gap-2 rounded-lg bg-zinc-100 px-5 py-2.5 text-sm font-medium text-zinc-400"
        >
          <Play class="h-4 w-4" />
          <span>Mainkan</span>
        </span>

        <a
          v-if="hasValidRepo"
          :href="game.repoUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex flex-1 items-center justify-center gap-2 rounded-lg border border-zinc-200 bg-white px-5 py-2.5 text-sm font-medium text-zinc-900 transition-colors hover:bg-zinc-50 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
        >
          <Github class="h-4 w-4" />
          <span>Lihat GitHub</span>
        </a>
      </div>
    </div>
  </div>
</template>