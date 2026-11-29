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
                :disabled="cooldownLeft > 0"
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

<script setup lang="ts">
import { computed, onUnmounted, ref, watch } from 'vue'
import { useFetch } from '@vueuse/core'

interface Anime {
  mal_id: number
  title?: string
  title_english?: string
  title_japanese?: string
  synopsis?: string
  score?: number
  status?: string
  images?: {
    jpg?: { image_url?: string; large_image_url?: string }
  }
  genres?: { name?: string }[]
  [key: string]: unknown
}

interface AnimeResponse {
  data?: Anime
  anime?: Anime
  [key: string]: unknown
}

const watchlist = ref<Anime[]>([])
const anime = ref<Anime | null>(null)
const cooldownLeft = ref(0)
const fetchError = ref('')
let cooldownTimer: ReturnType<typeof setInterval> | undefined

const {
  data: responseData,
  error: requestError,
  isFetching: loading,
  response,
  execute,
} = useFetch<AnimeResponse>('https://api.tenrai.moe/anime/random', { immediate: false }).get().json<AnimeResponse>()

const error = computed(() => fetchError.value || (requestError.value ? String(requestError.value) : ''))

const spinLabel = computed(() => (loading.value ? 'Spinning...' : 'Spin the reel'))

watch(responseData, (data) => {
  if (!data) return
  anime.value = data.data ?? data.anime ?? (data as unknown as Anime)
})

function startCooldown(seconds: number) {
  cooldownLeft.value = seconds
  if (cooldownTimer) clearInterval(cooldownTimer)
  cooldownTimer = setInterval(() => {
    cooldownLeft.value -= 1
    if (cooldownLeft.value <= 0) {
      cooldownLeft.value = 0
      if (cooldownTimer) clearInterval(cooldownTimer)
      cooldownTimer = undefined
    }
  }, 1000)
}

async function spin() {
  if (loading.value || cooldownLeft.value > 0) return
  fetchError.value = ''

  await execute()

  if (response.value?.status === 429) {
    const retryAfter = response.value.headers.get('Retry-After')
    const seconds = retryAfter ? Number.parseInt(retryAfter, 10) : 30
    startCooldown(Number.isFinite(seconds) ? seconds : 30)
    fetchError.value = 'The server is rate-limited. Please wait before spinning again.'
  }
}

function isInWatchlist(malId: number) {
  return watchlist.value.some((item) => item.mal_id === malId)
}

function addToWatchlist(item: Anime) {
  if (!isInWatchlist(item.mal_id)) watchlist.value = [...watchlist.value, item]
}

function removeFromWatchlist(malId: number) {
  watchlist.value = watchlist.value.filter((item) => item.mal_id !== malId)
}

onUnmounted(() => {
  if (cooldownTimer) clearInterval(cooldownTimer)
})
</script>
