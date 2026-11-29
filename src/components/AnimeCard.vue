<template>
  <section
    class="rounded-3xl border border-emerald-500/40 bg-black/80 p-5 shadow-2xl shadow-emerald-950/50 backdrop-blur-sm"
  >
    <div
      v-if="loading"
      class="space-y-4"
    >
      <div class="flex items-center gap-3 text-emerald-400">
        <div
          class="h-5 w-5 animate-spin rounded-full border-2 border-emerald-400 border-t-transparent"
        ></div>
        <p class="text-sm font-semibold tracking-wide">Shuffling anime reels...</p>
      </div>

      <div class="grid grid-cols-3 gap-2">
        <div class="h-3 animate-pulse rounded bg-emerald-950"></div>
        <div class="h-3 animate-pulse rounded bg-emerald-950"></div>
        <div class="h-3 animate-pulse rounded bg-emerald-950"></div>
      </div>
      <div class="h-72 animate-pulse rounded-2xl bg-neutral-950"></div>
    </div>

    <div
      v-else-if="error"
      class="rounded-2xl border border-red-500/50 bg-red-950/30 p-4 text-red-300"
    >
      <h3 class="text-base font-semibold">Spin failed</h3>
      <p class="mt-2 text-xs text-red-300/90">{{ error }}</p>
    </div>

    <div
      v-else-if="anime"
      class="space-y-4"
    >
      <div class="overflow-hidden rounded-2xl border border-emerald-500/30 bg-neutral-950">
        <img
          v-if="animeImage"
          :src="animeImage"
          :alt="anime.title"
          class="h-80 w-full bg-black/70 object-contain"
          loading="lazy"
        />
        <div
          v-else
          class="flex h-80 items-center justify-center bg-neutral-950 text-xs text-emerald-400/70"
        >
          No poster available
        </div>
      </div>

      <div>
        <h2 class="text-xl font-black text-emerald-300 sm:text-2xl">{{ anime.title }}</h2>
        <p class="mt-1.5 text-xs text-emerald-200/80">
          Score: <span class="font-semibold text-lime-300">{{ anime.score ?? 'N/A' }}</span> ·
          Episodes:
          <span class="font-semibold text-emerald-400">{{ anime.episodes ?? 'Unknown' }}</span> ·
          Rating: <span class="font-semibold text-teal-300">{{ anime.rating || 'Unknown' }}</span>
        </p>
      </div>

      <p class="text-xs leading-relaxed text-emerald-100/90 sm:text-sm">
        {{ visibleSynopsis }}
        <button
          v-if="needsTruncation"
          type="button"
          class="ml-2 cursor-pointer text-lime-300 underline-offset-4 hover:underline"
          @click="synopsisExpanded = !synopsisExpanded"
        >
          {{ synopsisExpanded ? 'Show less' : 'Read more' }}
        </button>
      </p>

      <div class="flex flex-wrap gap-3">
        <button
          type="button"
          class="cursor-pointer rounded-full border border-emerald-400/70 bg-emerald-500/20 px-4 py-2 text-xs font-semibold text-emerald-200 shadow-[0_0_12px_rgba(16,185,129,0.25)] transition hover:bg-emerald-500/35 disabled:cursor-not-allowed disabled:opacity-50"
          :disabled="inWatchlist"
          @click="emit('add', anime)"
        >
          {{ inWatchlist ? 'In Watchlist' : 'Add to Watchlist' }}
        </button>

        <a
          :href="anime.url"
          target="_blank"
          rel="noopener noreferrer"
          class="rounded-full border border-emerald-500/40 bg-black/60 px-4 py-2 text-xs font-semibold text-emerald-300 transition hover:border-emerald-400 hover:bg-emerald-950/50"
        >
          Open on MAL
        </a>
      </div>
    </div>

    <div
      v-else
      class="rounded-2xl border border-emerald-500/30 bg-neutral-950/80 p-6 text-center text-xs text-emerald-300/80"
    >
      Pull the lever to request your first random anime.
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

interface Anime {
  title: string
  score?: number | null
  episodes?: number | null
  rating?: string
  synopsis?: string
  url: string
  images?: {
    jpg?: { large_image_url?: string; image_url?: string }
    webp?: { large_image_url?: string; image_url?: string }
  }
}

const props = defineProps<{
  loading?: boolean
  error?: string
  anime?: Anime | null
  inWatchlist?: boolean
}>()

const emit = defineEmits<{
  add: [anime: Anime]
}>()

const synopsisExpanded = ref(false)

const animeImage = computed(() =>
  props.anime?.images?.webp?.large_image_url
  || props.anime?.images?.jpg?.large_image_url
  || props.anime?.images?.webp?.image_url
  || props.anime?.images?.jpg?.image_url
  || ''
)

const visibleSynopsis = computed(() => {
  const synopsis = props.anime?.synopsis?.trim()
  if (!synopsis) return 'No synopsis available.'
  if (synopsisExpanded.value || synopsis.length <= 220) return synopsis
  return `${synopsis.slice(0, 220).trimEnd()}...`
})

const needsTruncation = computed(() => (props.anime?.synopsis?.trim().length ?? 0) > 220)
</script>
