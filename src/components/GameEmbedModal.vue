<script setup>
import { ref, computed, watch, onMounted, onUnmounted, nextTick } from 'vue';
import {
  X,
  ExternalLink,
  Github,
  Loader2,
  AlertTriangle,
  RotateCw,
} from 'lucide-vue-next';
import { normalizeSafeExternalUrl } from '../utils/urlValidator.js';

const props = defineProps({
  game: {
    type: Object,
    required: true,
  },
});

const emit = defineEmits(['close']);

const closeBtnRef = ref(null);
const iframeKey = ref(0);
const isLoading = ref(true);
const hasEmbedError = ref(false);
const previousFocusedElement = ref(null);

// Gesture sentuh ringan (swipe ke bawah atau ke kanan untuk menutup)
const touchStartX = ref(0);
const touchStartY = ref(0);

const safeDemoUrl = computed(() => normalizeSafeExternalUrl(props.game?.demoUrl));
const safeRepoUrl = computed(() => normalizeSafeExternalUrl(props.game?.repoUrl));

const resetEmbedState = () => {
  isLoading.value = Boolean(safeDemoUrl.value);
  hasEmbedError.value = !safeDemoUrl.value;
};

const handleClose = () => {
  emit('close');
};

const handleIframeLoad = () => {
  isLoading.value = false;
};

const handleIframeError = () => {
  isLoading.value = false;
  hasEmbedError.value = true;
};

const handleRetryIframe = () => {
  if (!safeDemoUrl.value) {
    hasEmbedError.value = true;
    isLoading.value = false;
    return;
  }
  hasEmbedError.value = false;
  isLoading.value = true;
  iframeKey.value += 1;
};

const handleTouchStart = (event) => {
  const touch = event.changedTouches?.[0];
  if (!touch) return;
  touchStartX.value = touch.clientX;
  touchStartY.value = touch.clientY;
};

const handleTouchEnd = (event) => {
  const touch = event.changedTouches?.[0];
  if (!touch) return;

  const deltaX = touch.clientX - touchStartX.value;
  const deltaY = touch.clientY - touchStartY.value;

  // Tutup jika digeser cukup jauh ke bawah atau ke kanan tanpa dominasi scroll vertikal
  if (deltaY > 110 && Math.abs(deltaX) < 75) {
    handleClose();
  } else if (deltaX > 110 && Math.abs(deltaY) < 75) {
    handleClose();
  }
};

const handleKeydown = (event) => {
  if (event.key === 'Escape') {
    event.preventDefault();
    handleClose();
  }
};

watch(
  () => props.game,
  () => {
    resetEmbedState();
    iframeKey.value += 1;
    nextTick(() => {
      closeBtnRef.value?.focus?.();
    });
  },
  { immediate: true }
);

onMounted(() => {
  if (typeof document !== 'undefined') {
    previousFocusedElement.value = document.activeElement;
  }
  window.addEventListener('keydown', handleKeydown);
  nextTick(() => {
    closeBtnRef.value?.focus?.();
  });
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
  const prevEl = previousFocusedElement.value;
  if (prevEl && typeof prevEl.focus === 'function') {
    nextTick(() => {
      prevEl.focus?.();
    });
  }
});
</script>

<template>
  <div
    @click.self="handleClose"
    @touchstart.passive="handleTouchStart"
    @touchend.passive="handleTouchEnd"
    role="dialog"
    aria-modal="true"
    :aria-labelledby="`embed-modal-title-${game?.id ?? 'game'}`"
    class="fixed inset-0 z-50 flex items-stretch justify-center bg-zinc-900/50 sm:items-center sm:p-6"
  >
    <div
      class="relative flex h-dvh w-full flex-col overflow-hidden bg-white sm:h-auto sm:max-h-[92dvh] sm:max-w-3xl sm:rounded-xl sm:border sm:border-zinc-200"
    >
      <!-- Header -->
      <header
        class="flex shrink-0 items-center justify-between gap-3 border-b border-zinc-200 bg-white px-4 py-3 sm:px-5"
      >
        <div class="flex min-w-0 items-center gap-2">
          <h2
            :id="`embed-modal-title-${game?.id ?? 'game'}`"
            class="truncate text-base font-semibold tracking-tight text-zinc-900"
          >
            {{ game?.title || 'Demo game' }}
          </h2>
          <span
            v-if="game?.category"
            class="hidden shrink-0 rounded-md bg-blue-50 px-2 py-0.5 text-xs font-semibold text-blue-700 sm:inline-flex"
          >
            {{ game.category }}
          </span>
        </div>

        <div class="flex shrink-0 items-center gap-2">
          <a
            v-if="safeDemoUrl"
            :href="safeDemoUrl"
            target="_blank"
            rel="noopener noreferrer"
            :aria-label="`Buka ${game?.title || 'demo'} di tab baru`"
            :title="`Buka ${game?.title || 'demo'} di tab baru`"
            class="inline-flex min-h-10 items-center gap-2 rounded-lg bg-blue-600 px-3.5 py-2 text-sm font-medium text-white transition-colors hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
          >
            <ExternalLink class="h-4 w-4" />
            <span class="hidden sm:inline">Tab baru</span>
          </a>

          <a
            v-if="safeRepoUrl"
            :href="safeRepoUrl"
            target="_blank"
            rel="noopener noreferrer"
            :aria-label="`Buka repositori GitHub ${game?.title || 'game'} di tab baru`"
            :title="`Buka repositori GitHub ${game?.title || 'game'}`"
            class="inline-flex min-h-10 items-center gap-2 rounded-lg border border-zinc-200 bg-white px-3.5 py-2 text-sm font-medium text-zinc-900 transition-colors hover:bg-zinc-50 focus-visible:outline-2 focus-visible:outline-blue-600"
          >
            <Github class="h-4 w-4" />
            <span class="hidden sm:inline">GitHub</span>
          </a>

          <button
            ref="closeBtnRef"
            type="button"
            @click="handleClose"
            aria-label="Tutup embed game"
            title="Tutup (Esc)"
            class="inline-flex h-10 w-10 items-center justify-center rounded-lg text-zinc-500 transition-colors hover:bg-zinc-100 hover:text-zinc-900 focus-visible:outline-2 focus-visible:outline-blue-600"
          >
            <X class="h-5 w-5" />
          </button>
        </div>
      </header>

      <!-- Viewport game -->
      <div class="relative flex min-h-0 flex-1 items-center justify-center overflow-hidden bg-zinc-100 p-2 sm:p-4">
        <div
          class="relative flex h-full w-full items-center justify-center overflow-hidden rounded-lg border border-zinc-200 bg-white sm:aspect-video sm:h-auto sm:max-h-full"
        >
          <!-- Loading -->
          <div
            v-if="safeDemoUrl && isLoading && !hasEmbedError"
            class="absolute inset-0 z-10 flex flex-col items-center justify-center gap-3 bg-white px-4 text-center"
          >
            <Loader2 class="h-7 w-7 animate-spin text-blue-600" />
            <p class="text-sm font-medium text-zinc-900">Memuat {{ game?.title }}</p>
            <p class="max-w-md text-sm text-zinc-500">
              Jika tidak kunjung tampil, situs mungkin memblokir embed.
            </p>
          </div>

          <!-- Iframe -->
          <iframe
            v-if="safeDemoUrl && !hasEmbedError"
            :key="iframeKey"
            :src="safeDemoUrl"
            :title="`Demo permainan ${game?.title || 'game'}`"
            allow="fullscreen; autoplay; encrypted-media"
            sandbox="allow-scripts allow-same-origin allow-pointer-lock allow-presentation"
            allowfullscreen
            @load="handleIframeLoad"
            @error="handleIframeError"
            class="block h-full w-full border-0 bg-white"
          />

          <!-- Fallback -->
          <div
            v-else
            class="flex max-w-md flex-col items-center justify-center gap-4 px-6 py-8 text-center"
          >
            <div class="flex h-10 w-10 items-center justify-center rounded-lg bg-zinc-100 text-zinc-500">
              <AlertTriangle class="h-5 w-5" />
            </div>

            <div>
              <h3 class="text-base font-semibold text-zinc-900">
                Demo tidak mendukung embed
              </h3>
              <p class="mt-1 text-sm leading-relaxed text-zinc-600">
                Situs <span class="font-medium text-zinc-900">{{ game?.title || 'game ini' }}</span> menolak dimuat di dalam frame, atau tautan embed tidak tersedia. Kamu tetap bisa memainkannya di tab baru.
              </p>
            </div>

            <div class="flex flex-wrap items-center justify-center gap-2.5">
              <a
                v-if="safeDemoUrl"
                :href="safeDemoUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex min-h-10 items-center gap-2 rounded-lg bg-blue-600 px-4 py-2 text-sm font-medium text-white transition-colors hover:bg-blue-700 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600"
              >
                <ExternalLink class="h-4 w-4" />
                <span>Buka di tab baru</span>
              </a>

              <button
                v-if="safeDemoUrl"
                type="button"
                @click="handleRetryIframe"
                class="inline-flex min-h-10 items-center gap-2 rounded-lg border border-zinc-200 bg-white px-4 py-2 text-sm font-medium text-zinc-900 transition-colors hover:bg-zinc-50 focus-visible:outline-2 focus-visible:outline-blue-600"
              >
                <RotateCw class="h-4 w-4 text-zinc-500" />
                <span>Muat ulang</span>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Footer -->
      <footer
        class="flex shrink-0 flex-wrap items-center justify-between gap-x-4 gap-y-1 border-t border-zinc-200 bg-white px-4 py-2.5 text-sm text-zinc-500 sm:px-5"
      >
        <span class="line-clamp-1">
          {{ game?.notes || game?.description || 'Selamat bermain!' }}
        </span>

        <button
          v-if="safeDemoUrl && !hasEmbedError"
          type="button"
          @click="hasEmbedError = true"
          class="shrink-0 font-medium text-blue-600 hover:underline"
        >
          Frame bermasalah?
        </button>
      </footer>
    </div>
  </div>
</template>