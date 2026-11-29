<script setup>
import { computed } from 'vue'
import AnimeCard from '@/components/AnimeCard.vue'
import { useAnimeRoulette } from '@/composables/useAnimeRoulette'
import WatchList from '@/components/WatchList.vue'

const {
  anime,
  loading,
  error,
  spin,
  cooldownLeft,
  addToWatchlist,
  watchlist,
  isInWatchlist,
  removeFromWatchlist,
} = useAnimeRoulette()

const spinDisabled = computed(() => loading.value || cooldownLeft.value > 0)

const spinLabel = computed(() => {
  if (loading.value) {
    return 'Spinning...'
  }

  if (cooldownLeft.value > 0) {
    return `Cooldown ${cooldownLeft.value}s`
  }

  return 'SPIN 🎰'
})
</script>

<template>
  <main
    class="min-h-screen bg-[radial-gradient(circle_at_15%_20%,#064e3b,transparent_40%),radial-gradient(circle_at_85%_0%,#15803d,transparent_28%),linear-gradient(160deg,#000000,#020a05,#000000)] px-4 py-8 text-emerald-100 sm:px-6 lg:px-8"
  >
    <div class="mx-auto max-w-7xl">
      <header class="mb-8">
        <p class="text-xs font-semibold tracking-[0.3em] text-emerald-400 uppercase">Project #4</p>
        <h1 class="mt-2 text-3xl font-black text-emerald-300 sm:text-5xl">Anime Roulette Machine</h1>
        <p class="mt-2 max-w-3xl text-xs text-emerald-200/80 sm:text-sm">
          Spin the reel, request a random anime from Tenrai with VueUse useFetch, and learn how REST
          APIs signal rate limiting with HTTP 429.
        </p>
      </header>

      <div class="grid gap-6 lg:grid-cols-[1.2fr_0.8fr]">
        <section class="space-y-5">
          <div
            class="rounded-3xl border border-emerald-500/40 bg-black/80 p-5 shadow-2xl shadow-emerald-950/50 backdrop-blur-sm"
          >
            <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
              <div>
                <h2 class="text-lg font-bold text-emerald-300">Roulette</h2>
                <p class="text-xs text-emerald-200/75">
                  Pull the lever for your next random anime recommendation.
                </p>
              </div>
              <button
                type="button"
                :disabled="spinDisabled"
                class="cursor-pointer rounded-full border border-emerald-400 bg-emerald-500/20 px-6 py-3 text-sm font-black tracking-wide text-emerald-200 shadow-[0_0_15px_rgba(16,185,129,0.3)] hover:bg-emerald-500/35 disabled:cursor-not-allowed disabled:opacity-50"
                @click="spin"
              >
                {{ spinLabel }}
              </button>
            </div>
            <p
              v-if="cooldownLeft > 0"
              class="mt-4 rounded-xl border border-lime-400/60 bg-lime-500/10 px-3 py-2 text-xs font-semibold text-lime-200"
            >
              Rate-limited. Try again in {{ cooldownLeft }}s.
            </p>
          </div>
          <AnimeCard
            :loading="loading"
            :error="error"
            :anime="anime"
            :in-watchlist="Boolean(anime && isInWatchlist(anime.mal_id))"
            @add="addToWatchlist"
          />
        </section>
        <WatchList
          :items="watchlist"
          @remove="removeFromWatchlist"
        />
      </div>
    </div>
  </main>
</template>
