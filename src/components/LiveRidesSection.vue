<script setup>
/**
 * Suivi en direct des courses (BIM Transport) — vue « tour de contrôle ».
 * À gauche : les courses vivantes (en recherche, acceptée, chauffeur arrivé, en
 * course). À droite : la carte, avec tous les chauffeurs en ligne ; un clic sur
 * une course affiche son trajet, la voiture qui avance, le temps restant et le
 * compteur.
 * Données : GET /ride/admin/live, relu toutes les 5 s (rôle BIM). La carte est
 * la page du serveur (/transport/map) dans une iframe : on lui envoie l'état
 * par postMessage, elle renvoie distance et durée restantes.
 */
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import apiClient from '@/api/client'

const props = defineProps({
  /** L'onglet est-il affiché ? (pas d'appels réseau quand il est masqué) */
  active: { type: Boolean, default: true },
  tierLabel: { type: Function, default: (k) => k }
})
const emit = defineEmits(['assign'])

const SERVER_ROOT = (import.meta.env.VITE_API_URL || 'http://localhost:8083/api/v1').replace(/\/api\/v\d+\/?$/, '')
const MAP_URL = `${SERVER_ROOT}/transport/map`
const REFRESH_MS = 5000

const STATUS = {
  searching: { label: 'Recherche d\'un chauffeur', cls: 'bg-secondary-container text-on-secondary-fixed' },
  accepted: { label: 'Chauffeur en route', cls: 'bg-primary-fixed text-primary' },
  arriving: { label: 'Chauffeur sur place', cls: 'bg-primary-fixed text-primary' },
  in_progress: { label: 'Course en cours', cls: 'bg-primary text-on-primary' }
}

const rides = ref([])
const chauffeurs = ref([])
const loaded = ref(false)
const error = ref('')
const updatedAt = ref(null)
const selectedNumber = ref(null)
const route = ref(null)
const mapReady = ref(false)
const frame = ref(null)

const selected = computed(() => rides.value.find((r) => r.rideNumber === selectedNumber.value) ?? null)
const freeCount = computed(() => chauffeurs.value.filter((c) => c.isAvailable).length)

const num = (v) => (v === null || v === undefined || v === '' ? null : Number(v))
const point = (lat, lng) => (num(lat) !== null && num(lng) !== null ? { lat: num(lat), lng: num(lng) } : null)
const fmt = (n) => Number(n ?? 0).toFixed(2)
const chauffeurName = (c) => c?.fullname || c?.user?.username || 'Chauffeur'
const chauffeurPhone = (c) => c?.telephone || c?.user?.telephone || null
const passengerName = (p) => p?.fullname || p?.username || 'Passager'
function sinceLabel(d) {
  const min = Math.max(0, Math.round((Date.now() - new Date(d).getTime()) / 60000))
  return min < 1 ? "à l'instant" : min < 60 ? `il y a ${min} min` : `il y a ${Math.floor(min / 60)} h ${min % 60} min`
}

/* ── Carte (iframe) ── */
function send(msg) {
  if (mapReady.value) frame.value?.contentWindow?.postMessage(msg, '*')
}
function pushFleet() {
  // Le véhicule de la course suivie est dessiné par la course elle-même (flèche).
  const skip = selected.value?.chauffeurId
  send({
    type: 'fleet',
    fleet: chauffeurs.value
      .filter((c) => c.chauffeurId !== skip && point(c.latitude, c.longitude))
      .map((c) => ({ id: c.chauffeurId, lat: num(c.latitude), lng: num(c.longitude), busy: !c.isAvailable, label: `${chauffeurName(c)} — ${c.isAvailable ? 'libre' : 'en course'}` }))
  })
}
function pushRide(reset = false) {
  const r = selected.value
  send({
    type: 'rideState',
    state: {
      reset,
      status: r?.status ?? '',
      pickupLabel: r ? passengerName(r.passenger) : '',
      destLabel: r ? (String(r.destinationAddress || '').split(',')[0].trim().slice(0, 30) || 'Arrivée') : '',
      carLabel: r?.chauffeur ? chauffeurName(r.chauffeur) : '',
      pickup: r ? point(r.pickupLat, r.pickupLng) : null,
      dest: r ? point(r.destinationLat, r.destinationLng) : null,
      car: r?.chauffeur ? point(r.chauffeur.latitude, r.chauffeur.longitude) : null,
      padTop: 16,
      padBottom: 16
    }
  })
}
function onMapMessage(e) {
  const d = e.data
  if (!d || d.source !== 'bim-map' || e.source !== frame.value?.contentWindow) return
  if (d.type === 'ready') {
    mapReady.value = true
    pushRide(true)
    pushFleet()
  } else if (d.type === 'route') {
    route.value = { leg: d.leg, distanceKm: d.distanceKm, durationMin: d.durationMin }
  }
}

function select(r) {
  selectedNumber.value = selectedNumber.value === r.rideNumber ? null : r.rideNumber
}
watch(selectedNumber, () => {
  route.value = null
  pushRide(true)
  pushFleet()
})

/* Temps restant affiché pour la course suivie (selon l'étape). */
const eta = computed(() => {
  const r = selected.value
  if (!r || !route.value) return null
  const want = r.status === 'in_progress' ? 'to_dest' : r.status === 'searching' ? 'trip' : 'to_pickup'
  if (route.value.leg !== want) return null
  const what = want === 'to_dest' ? 'Arrivée à destination' : want === 'trip' ? 'Trajet prévu' : 'Arrivée chez le passager'
  return `${what} : ${route.value.durationMin} min · ${route.value.distanceKm} km`
})

/* ── Données ── */
let timer = null
let loading = false
async function load() {
  if (loading) return
  loading = true
  try {
    const { data } = await apiClient.get('/ride/admin/live')
    rides.value = data?.data?.rides ?? []
    chauffeurs.value = data?.data?.chauffeurs ?? []
    updatedAt.value = new Date()
    error.value = ''
    // La course suivie vient de se terminer ou d'être annulée.
    if (selectedNumber.value && !selected.value) selectedNumber.value = null
    else pushRide(false)
    pushFleet()
  } catch (err) {
    error.value = err?.response?.status === 404
      ? 'Le serveur doit être mis à jour pour afficher le suivi en direct.'
      : 'Connexion au serveur interrompue — nouvelle tentative…'
  } finally {
    loaded.value = true
    loading = false
  }
}
function start() {
  if (timer) return
  load()
  timer = setInterval(load, REFRESH_MS)
}
function stop() {
  clearInterval(timer)
  timer = null
}
watch(() => props.active, (on) => (on ? start() : stop()))

onMounted(() => {
  window.addEventListener('message', onMapMessage)
  if (props.active) start()
})
onBeforeUnmount(() => {
  window.removeEventListener('message', onMapMessage)
  stop()
})
</script>

<template>
<section class="bg-surface-container-lowest rounded-xl shadow-sm p-space-lg">
<div class="flex flex-col lg:flex-row lg:items-center justify-between gap-space-md mb-space-md pb-space-sm border-b border-surface-container">
<div>
<div class="flex items-center gap-2">
<div class="w-7 h-7 rounded-md bg-primary-fixed flex items-center justify-center text-primary"><span class="material-symbols-outlined text-[18px]">my_location</span></div>
<h2 class="font-headline-sm text-headline-sm text-on-surface">Suivi en direct</h2>
<span class="w-2 h-2 rounded-full" :class="error ? 'bg-error' : 'bg-primary animate-pulse'"></span>
</div>
<p class="font-body-sm text-body-sm text-secondary mt-1">Cliquez sur une course pour suivre le véhicule sur la carte. Mise à jour toutes les 5 secondes.</p>
</div>
<div class="flex flex-wrap items-center gap-2 font-label-sm text-label-sm">
<span class="px-2.5 py-1 rounded-full bg-surface-container text-on-surface">{{ rides.length }} course{{ rides.length > 1 ? 's' : '' }} en cours</span>
<span class="px-2.5 py-1 rounded-full bg-surface-container text-on-surface inline-flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-[#10B981]"></span>{{ freeCount }} libre{{ freeCount > 1 ? 's' : '' }}</span>
<span class="px-2.5 py-1 rounded-full bg-surface-container text-on-surface inline-flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-[#F59E0B]"></span>{{ chauffeurs.length - freeCount }} en course</span>
</div>
</div>

<div v-if="error" class="mb-space-md rounded-lg bg-error-container text-on-error-container px-space-md py-2 font-body-sm text-body-sm" role="alert">{{ error }}</div>

<div class="grid grid-cols-1 lg:grid-cols-5 gap-space-md">
<!-- Courses vivantes -->
<div class="lg:col-span-2 flex flex-col gap-space-sm lg:max-h-[560px] lg:overflow-y-auto lg:pr-1">
<div v-if="!loaded" class="h-32 rounded-xl bg-surface-container-low animate-pulse"></div>
<div v-else-if="rides.length === 0" class="text-center py-12 text-secondary">
<span class="material-symbols-outlined text-[40px] mb-2 block opacity-30">local_taxi</span>
<p class="font-body-md text-body-md font-medium">Aucune course en cours</p>
<p class="font-body-sm text-body-sm mt-1">Les nouvelles demandes apparaîtront ici toutes seules.</p>
</div>
<template v-else>
<button v-for="r in rides" :key="r.rideId" type="button"
  class="text-left rounded-xl p-space-md flex flex-col gap-2 border-2 transition-colors"
  :class="selectedNumber === r.rideNumber ? 'border-primary bg-primary-fixed/30' : 'border-transparent bg-surface-container-low/60 hover:bg-surface-container-low'"
  :aria-pressed="selectedNumber === r.rideNumber" @click="select(r)">
<div class="flex items-start justify-between gap-2">
<div class="min-w-0">
<div class="font-body-sm text-body-sm font-semibold text-on-surface truncate">{{ passengerName(r.passenger) }}</div>
<div class="font-label-sm text-label-sm text-secondary truncate">{{ r.passenger?.telephone ?? '—' }} · {{ sinceLabel(r.createdAt) }}</div>
</div>
<span class="px-2 py-0.5 rounded-full text-label-sm font-label-sm shrink-0" :class="STATUS[r.status]?.cls">{{ STATUS[r.status]?.label ?? r.status }}</span>
</div>
<div class="flex flex-col gap-1 font-label-sm text-label-sm">
<div class="flex items-center gap-2"><span class="w-2 h-2 rounded-full bg-primary shrink-0"></span><span class="truncate">{{ r.pickupAddress }}</span></div>
<div class="flex items-center gap-2"><span class="w-2 h-2 rounded-sm bg-on-surface shrink-0"></span><span class="truncate">{{ r.destinationAddress }}</span></div>
</div>
<div class="flex items-center justify-between gap-2 font-label-sm text-label-sm text-secondary">
<span class="truncate">{{ tierLabel(r.vehicleTier) }} · {{ r.chauffeur ? `${chauffeurName(r.chauffeur)}${r.chauffeur.plateNumber ? ' · ' + r.chauffeur.plateNumber : ''}` : (r.offeredToChauffeurId ? 'Offre envoyée à un chauffeur…' : 'Aucun chauffeur pour l\'instant') }}</span>
<span class="font-semibold text-body-sm text-on-surface shrink-0">{{ fmt(r.liveFare ?? r.estimatedFare) }} EC</span>
</div>
</button>
</template>
</div>

<!-- Carte + détail de la course suivie -->
<div class="lg:col-span-3 flex flex-col gap-space-sm">
<div class="relative rounded-xl overflow-hidden bg-surface-container-low h-[380px] lg:h-[440px]">
<iframe ref="frame" :src="MAP_URL" title="Carte des courses en direct" class="absolute inset-0 w-full h-full border-0"></iframe>
<div v-if="eta" class="absolute top-3 left-3 px-3 py-1.5 rounded-full bg-primary text-on-primary font-label-sm text-label-sm font-semibold shadow">{{ eta }}</div>
</div>

<div v-if="selected" class="rounded-xl bg-surface-container-low/60 p-space-md flex flex-col gap-space-sm">
<div class="flex flex-wrap items-center justify-between gap-2">
<div class="font-body-sm text-body-sm font-semibold text-on-surface">{{ STATUS[selected.status]?.label }} <span class="font-normal text-secondary">· {{ selected.rideNumber }}</span></div>
<div class="font-body-sm text-body-sm text-on-surface">
<template v-if="selected.status === 'in_progress'">Compteur : <strong>{{ fmt(selected.liveFare ?? selected.estimatedFare) }} EC</strong> · {{ fmt(selected.distanceKm) }} km parcourus</template>
<template v-else>Estimation : <strong>{{ fmt(selected.estimatedFare) }} EC</strong> · {{ fmt(selected.distanceKm) }} km</template>
</div>
</div>
<div class="grid grid-cols-1 sm:grid-cols-2 gap-space-sm">
<div class="flex items-center justify-between gap-2 rounded-lg bg-surface-container-lowest px-3 py-2">
<div class="min-w-0">
<div class="font-label-sm text-label-sm text-secondary">Passager</div>
<div class="font-body-sm text-body-sm font-medium truncate">{{ passengerName(selected.passenger) }}</div>
</div>
<a v-if="selected.passenger?.telephone" :href="`tel:${selected.passenger.telephone}`" class="w-9 h-9 rounded-full bg-primary-fixed text-primary flex items-center justify-center shrink-0" aria-label="Appeler le passager"><span class="material-symbols-outlined text-[18px]">call</span></a>
</div>
<div v-if="selected.chauffeur" class="flex items-center justify-between gap-2 rounded-lg bg-surface-container-lowest px-3 py-2">
<div class="min-w-0">
<div class="font-label-sm text-label-sm text-secondary">Chauffeur</div>
<div class="font-body-sm text-body-sm font-medium truncate">{{ chauffeurName(selected.chauffeur) }} <span class="text-secondary font-normal">· {{ [selected.chauffeur.vehicleMake, selected.chauffeur.vehicleModel, selected.chauffeur.plateNumber].filter(Boolean).join(' ') }}</span></div>
</div>
<a v-if="chauffeurPhone(selected.chauffeur)" :href="`tel:${chauffeurPhone(selected.chauffeur)}`" class="w-9 h-9 rounded-full bg-primary-fixed text-primary flex items-center justify-center shrink-0" aria-label="Appeler le chauffeur"><span class="material-symbols-outlined text-[18px]">call</span></a>
</div>
<button v-else class="h-full min-h-[52px] rounded-lg bg-surface-container text-primary font-body-sm text-body-sm font-semibold hover:bg-primary hover:text-on-primary transition-colors flex items-center justify-center gap-1.5" type="button" @click="emit('assign', selected)">
<span class="material-symbols-outlined text-[18px]">person_add</span><span>Assigner un chauffeur à la main</span>
</button>
</div>
<p v-if="selected.status === 'searching'" class="font-label-sm text-label-sm text-secondary">
{{ selected.offeredToChauffeurId ? 'Une offre est en attente de réponse chez un chauffeur (15 secondes).' : selected.autoDispatch ? 'Recherche automatique en cours : aucun chauffeur libre n\'a encore accepté.' : 'Aucune recherche automatique active pour cette course.' }}
</p>
<p v-else-if="selected.chauffeur && !point(selected.chauffeur.latitude, selected.chauffeur.longitude)" class="font-label-sm text-label-sm text-secondary">Position du chauffeur inconnue : son app n'a pas encore envoyé de GPS.</p>
</div>
<p v-else class="font-label-sm text-label-sm text-secondary">Points verts : chauffeurs libres · points orange : chauffeurs en course. Sélectionnez une course pour voir son trajet.</p>
</div>
</div>
</section>
</template>
