<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue';
import { RouterLink, RouterView } from 'vue-router';
import { Github, Menu, X, Sparkles } from 'lucide-vue-next';
import logo from '/gabut-lab.png';
import { useGameLibrary } from './composables/useGameLibrary.js';

const { historyCount } = useGameLibrary();

const mobileMenuOpen = ref(false);
const logoError = ref(false);

const navItems = [
  { to: '/', label: 'Beranda', exact: true },
  { to: '/game', label: 'Game' },
  { to: '/riwayat', label: 'Riwayat', badge: true },
  { to: '/tentang', label: 'Tentang' },
];

const closeDrawer = () => {
  mobileMenuOpen.value = false;
};

const handleKeydown = (e) => {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeDrawer();
  }
};

watch(mobileMenuOpen, (isOpen) => {
  document.body.style.overflow = isOpen ? 'hidden' : '';
});

onMounted(() => window.addEventListener('keydown', handleKeydown));
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
  document.body.style.overflow = '';
});
</script>

<template>
  <div class="flex min-h-screen flex-col bg-white text-zinc-900 antialiased selection:bg-blue-600 selection:text-white">
    <!-- Header -->
    <header class="sticky top-0 z-30 border-b border-zinc-200 bg-white/90 backdrop-blur">
      <div class="mx-auto flex h-16 max-w-5xl items-center justify-between px-5 sm:px-8">
        <!-- Brand -->
        <RouterLink
          to="/"
          @click="closeDrawer"
          title="Beranda utama gabut.lab"
          class="inline-flex items-center gap-2.5 rounded-lg text-base font-semibold tracking-tight focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-blue-600"
        >
          <img
            v-if="!logoError"
            :src="logo"
            alt="Logo gabut.lab"
            @error="logoError = true"
            class="h-8 w-8 rounded-lg object-contain"
          />
          <span
            v-else
            class="flex h-8 w-8 items-center justify-center rounded-lg bg-blue-600 text-white"
          >
            <Sparkles class="h-4 w-4" />
          </span>
          <span>gabut<span class="text-blue-600">.lab</span></span>
        </RouterLink>

        <!-- Desktop nav -->
        <nav class="hidden items-center gap-1 text-sm font-medium text-zinc-600 md:flex">
          <RouterLink
            v-for="item in navItems"
            :key="item.to"
            :to="item.to"
            :exact-active-class="item.exact ? 'bg-zinc-100 text-zinc-900' : undefined"
            :active-class="item.exact ? undefined : 'bg-zinc-100 text-zinc-900'"
            class="inline-flex items-center gap-2 rounded-lg px-3 py-2 transition-colors hover:bg-zinc-100 hover:text-zinc-900 focus-visible:outline-2 focus-visible:outline-blue-600"
          >
            <span>{{ item.label }}</span>
            <span
              v-if="item.badge && historyCount > 0"
              class="rounded-md bg-blue-50 px-1.5 py-0.5 text-xs font-semibold text-blue-700"
            >
              {{ historyCount }}
            </span>
          </RouterLink>

          <span class="mx-2 h-5 w-px bg-zinc-200" aria-hidden="true" />

          <a
            href="https://github.com/mochherucahyono"
            target="_blank"
            rel="noopener noreferrer"
            title="Buka profil GitHub"
            class="inline-flex items-center gap-2 rounded-lg border border-zinc-200 px-3 py-2 text-zinc-900 transition-colors hover:bg-zinc-50 focus-visible:outline-2 focus-visible:outline-blue-600"
          >
            <Github class="h-4 w-4" />
            <span>GitHub</span>
          </a>
        </nav>

        <!-- Mobile menu button -->
        <button
          type="button"
          @click="mobileMenuOpen = true"
          aria-label="Buka menu navigasi"
          title="Buka menu"
          class="relative inline-flex h-10 w-10 items-center justify-center rounded-lg border border-zinc-200 text-zinc-700 transition-colors hover:bg-zinc-50 focus-visible:outline-2 focus-visible:outline-blue-600 md:hidden"
        >
          <Menu class="h-5 w-5" />
          <span
            v-if="historyCount > 0"
            class="absolute -right-1 -top-1 flex h-4 min-w-4 items-center justify-center rounded-full bg-blue-600 px-1 text-[10px] font-semibold text-white"
          >
            {{ historyCount }}
          </span>
        </button>
      </div>
    </header>

    <!-- Page content -->
    <main class="mx-auto w-full max-w-5xl flex-1 px-5 py-10 sm:px-8 sm:py-16">
      <RouterView />
    </main>

    <!-- Footer -->
    <footer class="border-t border-zinc-200">
      <div class="mx-auto flex max-w-5xl flex-col gap-1 px-5 py-6 text-sm text-zinc-500 sm:flex-row sm:items-center sm:justify-between sm:px-8">
        <span class="font-medium text-zinc-900">gabut<span class="text-blue-600">.lab</span></span>
        <span>&copy; 2026 Dibuat oleh Heru Cahyono.</span>
      </div>
    </footer>

    <!-- Backdrop -->
    <Transition
      enter-active-class="transition-opacity duration-200 ease-out"
      enter-from-class="opacity-0"
      enter-to-class="opacity-100"
      leave-active-class="transition-opacity duration-150 ease-in"
      leave-from-class="opacity-100"
      leave-to-class="opacity-0"
    >
      <div
        v-if="mobileMenuOpen"
        @click="closeDrawer"
        class="fixed inset-0 z-50 bg-zinc-900/30 md:hidden"
      />
    </Transition>

    <!-- Mobile drawer -->
    <Transition
      enter-active-class="transition-transform duration-250 ease-out"
      enter-from-class="translate-x-full"
      enter-to-class="translate-x-0"
      leave-active-class="transition-transform duration-150 ease-in"
      leave-from-class="translate-x-0"
      leave-to-class="translate-x-full"
    >
      <aside
        v-if="mobileMenuOpen"
        aria-label="Menu navigasi mobile"
        class="fixed inset-y-0 right-0 z-50 flex w-72 max-w-[85vw] flex-col justify-between border-l border-zinc-200 bg-white p-5 md:hidden"
      >
        <div>
          <div class="mb-6 flex h-10 items-center justify-between">
            <span class="text-base font-semibold tracking-tight">gabut<span class="text-blue-600">.lab</span></span>
            <button
              type="button"
              @click="closeDrawer"
              aria-label="Tutup menu"
              title="Tutup menu"
              class="inline-flex h-10 w-10 items-center justify-center rounded-lg text-zinc-500 transition-colors hover:bg-zinc-100 hover:text-zinc-900 focus-visible:outline-2 focus-visible:outline-blue-600"
            >
              <X class="h-5 w-5" />
            </button>
          </div>

          <nav class="flex flex-col gap-1 text-base font-medium text-zinc-600">
            <RouterLink
              v-for="item in navItems"
              :key="item.to"
              :to="item.to"
              @click="closeDrawer"
              :exact-active-class="item.exact ? 'bg-zinc-100 text-zinc-900' : undefined"
              :active-class="item.exact ? undefined : 'bg-zinc-100 text-zinc-900'"
              class="flex items-center justify-between rounded-lg px-3 py-3 transition-colors hover:bg-zinc-100 hover:text-zinc-900"
            >
              <span>{{ item.label }}</span>
              <span
                v-if="item.badge && historyCount > 0"
                class="rounded-md bg-blue-50 px-1.5 py-0.5 text-xs font-semibold text-blue-700"
              >
                {{ historyCount }}
              </span>
            </RouterLink>
          </nav>
        </div>

        <a
          href="https://github.com/mochherucahyono"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center justify-center gap-2 rounded-lg border border-zinc-200 px-4 py-3 text-sm font-medium text-zinc-900 transition-colors hover:bg-zinc-50"
        >
          <Github class="h-4 w-4" />
          <span>Buka profil GitHub</span>
        </a>
      </aside>
    </Transition>
  </div>
</template>