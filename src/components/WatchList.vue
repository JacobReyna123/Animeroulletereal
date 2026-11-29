<script setup lang="ts">
interface WatchListItem {
  mal_id: number
  title: string
  image?: string
  score?: number
  episodes?: number
  rating?: string
  url: string
}

defineProps<{ items: WatchListItem[] }>()
defineEmits<{ remove: [mal_id: number] }>()
</script>

<template>
  <aside
    class="rounded-3xl border border-emerald-500/40 bg-black/80 p-5 shadow-2xl shadow-emerald-950/50 backdrop-blur-sm"
  >
    <div class="mb-4 flex items-center justify-between">
      <h2 class="text-lg font-bold text-emerald-300">Watchlist</h2>
      <span
        class="rounded-full border border-emerald-500/50 bg-emerald-950 px-3 py-1 text-xs font-semibold text-emerald-300"
        >{{ items.length }}</span
      >
    </div>

    <p
      v-if="!items.length"
      class="rounded-2xl border border-emerald-500/30 bg-neutral-950/80 p-4 text-xs text-emerald-200/80"
    >
      No picks saved yet. Spin and add an anime to build your watchlist.
    </p>

    <ul
      v-else
      class="space-y-3"
    >
      <li
        v-for="item in items"
        :key="item.mal_id"
        class="rounded-2xl border border-emerald-500/30 bg-neutral-950/90 p-3 transition hover:border-emerald-400/60"
      >
        <div class="flex gap-3">
          <img
            v-if="item.image"
            :src="item.image"
            :alt="item.title"
            class="h-20 w-14 rounded-md border border-emerald-500/30 object-cover"
            loading="lazy"
          />
          <div
            v-else
            class="flex h-20 w-14 items-center justify-center rounded-md border border-emerald-500/30 bg-black text-xs text-emerald-500"
          >
            N/A
          </div>

          <div class="min-w-0 flex-1">
            <h3 class="truncate text-xs font-semibold text-emerald-300 sm:text-sm">
              {{ item.title }}
            </h3>
            <p class="mt-1 text-xs text-emerald-200/75">
              ⭐ <span class="text-lime-300">{{ item.score ?? 'N/A' }}</span> · Ep
              {{ item.episodes ?? '?' }} · {{ item.rating || 'Unrated' }}
            </p>
            <div class="mt-3 flex flex-wrap gap-3">
              <a
                :href="item.url"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-lime-300 hover:underline"
              >
                MAL Link
              </a>
              <button
                type="button"
                class="cursor-pointer text-xs font-semibold text-red-400 hover:text-red-300 hover:underline"
                @click="$emit('remove', item.mal_id)"
              >
                Remove
              </button>
            </div>
          </div>
        </div>
      </li>
    </ul>
  </aside>
</template>
