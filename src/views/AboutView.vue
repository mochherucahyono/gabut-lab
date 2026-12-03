<script setup>
import { Compass, Play, GitBranch } from 'lucide-vue-next';

const principles = [
  { icon: Compass, title: 'Eksplorasi bebas', text: 'Bebas mencoba hal baru tanpa target atau tenggat.' },
  { icon: Play, title: 'Main langsung', text: 'Setiap karya bisa dicoba di browser lewat tautan demo.' },
  { icon: GitBranch, title: 'Kode terbuka', text: 'Struktur kodenya bisa dipelajari di repositori GitHub masing-masing.' },
];
</script>

<template>
  <section class="max-w-3xl">
    <p class="text-sm font-medium text-blue-600">Tentang gabut.lab</p>
    <h1 class="mt-3 text-4xl font-semibold tracking-tight text-zinc-900 sm:text-5xl sm:leading-[1.1]">
      Ruang bebas bereksperimen tanpa beban target.
    </h1>

    <div class="mt-8 max-w-2xl space-y-5 text-base leading-relaxed text-zinc-600 sm:text-lg">
      <p>
        Tidak semua proyek harus lahir dari dokumen spesifikasi panjang atau orientasi komersial. Sering kali ide paling seru justru muncul saat mengulik API browser, menyusun logika permainan sederhana, atau mengisi waktu luang.
      </p>
      <p>
        Setiap entri di halaman ini sengaja dibuat ringan agar bisa langsung dicoba lewat tautan demo dan dipelajari struktur kodenya lewat repositori GitHub masing-masing.
      </p>
    </div>

    <ul class="mt-12 divide-y divide-zinc-200 border-y border-zinc-200">
      <li v-for="item in principles" :key="item.title" class="flex gap-4 py-5">
        <span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-blue-50 text-blue-600">
          <component :is="item.icon" class="h-4 w-4" />
        </span>
        <div>
          <h2 class="text-base font-semibold text-zinc-900">{{ item.title }}</h2>
          <p class="mt-0.5 text-sm leading-relaxed text-zinc-600">{{ item.text }}</p>
        </div>
      </li>
    </ul>
  </section>
</template>