<script setup>
import { computed, ref } from 'vue'
import worldMap from '@/data/world-map.json'
import travels from '@/data/travels.json'

// Present these source geometries as one Palestine region, controlled by PS.
const palestinePath = worldMap
  .filter((country) => country.code === 'PS' || country.code === 'IL')
  .map((country) => country.path)
  .join('')
const geography = worldMap
  .filter((country) => country.code !== 'IL')
  .map((country) =>
    country.code === 'PS' ? { ...country, name: 'Palestine', path: palestinePath } : country
  )

const props = defineProps({ countries: { type: Array, default: () => travels } })
const selectedCode = ref('')
const selectedCity = ref(null)
const showPhotos = ref(true)
const failedImages = ref(new Set())
const countriesByCode = computed(
  () => new Map(props.countries.map((country) => [country.code, country]))
)
const visitedCountries = computed(() =>
  props.countries.filter((country) => country.wentTo === true)
)
const cities = computed(() =>
  props.countries.flatMap((country) =>
    country.cities
      .filter((city) => city.wentTo === true)
      .map((city) => ({
        ...city,
        countryCode: country.code,
        countryName: country.name,
        key: `${country.code}:${city.name}`,
        x: (city.longitude + 180) * 2,
        y: (90 - city.latitude) * 2,
      }))
  )
)
const selectedCountry = computed(() => countriesByCode.value.get(selectedCode.value))
const countryCities = computed(() =>
  cities.value.filter((city) => city.countryCode === selectedCode.value)
)
function selectCountry(code) {
  selectedCode.value = code
  selectedCity.value = null
}
function selectCity(city) {
  selectedCode.value = city.countryCode
  selectedCity.value = city
}
</script>

<template>
  <section class="world-map" aria-label="Travel map">
    <div class="map-tab">World Map</div>
    <div class="map-panel">
      <label class="country-select">
        Country
        <select :value="selectedCode" @change="selectCountry($event.target.value)">
          <option value="">Select a country…</option>
          <option v-for="country in countries" :key="country.code" :value="country.code">
            {{ country.name }}{{ country.wentTo === true ? ' — visited' : '' }}
          </option>
        </select>
      </label>
      <div class="map-frame">
        <svg
          viewBox="0 0 720 360"
          role="group"
          aria-label="World map: gold countries have been visited"
        >
          <path
            v-for="country in geography"
            :key="country.code"
            :d="country.path"
            class="country"
            :class="{
              visited: countriesByCode.get(country.code)?.wentTo === true,
              selected: selectedCode === country.code,
            }"
            @click="selectCountry(country.code)"
          >
            <title>
              {{ country.name
              }}{{
                countriesByCode.get(country.code)?.wentTo === true ? ' — visited' : ' — not visited'
              }}
            </title>
          </path>
          <g
            v-for="city in cities"
            :key="city.key"
            class="city"
            role="button"
            tabindex="0"
            :aria-label="`${city.name}, ${city.countryName} — visited`"
            @click.stop="selectCity(city)"
            @keydown.enter.prevent="selectCity(city)"
            @keydown.space.prevent="selectCity(city)"
          >
            <title>{{ city.name }}, {{ city.countryName }}</title>
            <circle :cx="city.x" :cy="city.y" r="8" fill="transparent" />
            <circle :cx="city.x" :cy="city.y" r="3" class="city-dot" />
            <template v-if="showPhotos && city.image && !failedImages.has(city.key)">
              <rect
                :x="Math.max(2, Math.min(680, city.x - 19))"
                :y="Math.max(2, city.y - 35)"
                width="38"
                height="28"
                class="photo-frame"
              />
              <image
                :href="city.image"
                :x="Math.max(4, Math.min(682, city.x - 17))"
                :y="Math.max(4, city.y - 33)"
                width="34"
                height="24"
                preserveAspectRatio="xMidYMid slice"
                @error="failedImages.add(city.key)"
              />
            </template>
          </g>
        </svg>
      </div>
      <div class="map-options">
        <span><i class="swatch visited-swatch"></i>Visited</span>
        <span><i class="swatch land-swatch"></i>Not visited</span>
        <label><input v-model="showPhotos" type="checkbox" /> Show city photos</label>
      </div>
      <div class="details" aria-live="polite">
        <template v-if="selectedCountry">
          <strong>{{ selectedCountry.name }}</strong>
          <span> — {{ selectedCountry.wentTo === true ? 'Visited' : 'Not visited' }}</span>
          <div v-if="countryCities.length" class="city-list">
            <button
              v-for="city in countryCities"
              :key="city.key"
              type="button"
              :aria-pressed="selectedCity?.key === city.key"
              @click="selectCity(city)"
            >
              {{ city.name }}
            </button>
          </div>
          <p v-else>No visited cities recorded.</p>
          <figure v-if="selectedCity">
            <img
              v-if="selectedCity.image && !failedImages.has(selectedCity.key)"
              :src="selectedCity.image"
              :alt="selectedCity.name"
              @error="failedImages.add(selectedCity.key)"
            />
            <figcaption>
              {{ selectedCity.name }}<span v-if="!selectedCity.image"> — No photo added.</span
              ><span v-else-if="failedImages.has(selectedCity.key)"> — Photo unavailable.</span>
            </figcaption>
          </figure>
        </template>
        <p v-else>
          Select a country or city to explore.{{
            visitedCountries.length ? '' : ' No travels marked yet.'
          }}
        </p>
      </div>
      <div class="map-status">
        {{ visitedCountries.length }} countries visited · {{ cities.length }} cities visited
      </div>
    </div>
  </section>
</template>

<style scoped>
.world-map {
  padding: 12px;
  color: #111;
  font:
    12px Tahoma,
    Arial,
    sans-serif;
}
.map-tab {
  display: table;
  padding: 5px 12px;
  border: 1px solid;
  border-color: white #808080 transparent white;
  margin-bottom: -1px;
  position: relative;
  background: #c6c6c6;
}
.map-panel {
  border: 1px solid;
  border-color: white #808080 #808080 white;
  padding: 10px;
  background: #c6c6c6;
}
.country-select {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 10px;
}
.country-select select {
  flex: 1;
  width: 0;
  min-width: 0;
  background: white;
  color: #111;
  font: inherit;
  padding: 3px;
}
.map-frame {
  border: 2px solid;
  border-color: #808080 white white #808080;
  background: #000080;
}
.map-frame svg {
  display: block;
  width: 100%;
  height: auto;
}
.country {
  fill: #008000;
  stroke: #003f40;
  stroke-width: 0.45;
  cursor: pointer;
  fill-rule: evenodd;
}
.country.visited {
  fill: #ffcf40;
}
.country:hover,
.country.selected {
  stroke: white;
  stroke-width: 1.2;
}
.city {
  cursor: pointer;
}
.city:focus {
  outline: none;
}
.city:focus .city-dot {
  stroke-width: 2;
  stroke: white;
}
.city-dot {
  fill: #ffcf40;
  stroke: #111;
  stroke-width: 1;
}
.photo-frame {
  fill: white;
  stroke: #111;
  stroke-width: 1;
}
.map-options {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px 14px;
  margin: 10px 0;
}
.map-options span,
.map-options label {
  display: flex;
  align-items: center;
  gap: 4px;
}
.map-options input {
  margin: 0;
}
.swatch {
  width: 9px;
  height: 9px;
  border: 1px solid #444;
}
.visited-swatch {
  background: #ffcf40;
}
.land-swatch {
  background: #008000;
}
.details {
  border: 1px solid #808080;
  padding: 8px;
  min-height: 44px;
  background: #deded5;
}
.details p {
  margin: 6px 0;
}
.city-list {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin-top: 8px;
}
.city-list button {
  font: inherit;
  color: #111;
  background: #c6c6c6;
  border: 2px outset white;
  padding: 4px 8px;
  cursor: pointer;
}
.city-list button[aria-pressed='true'] {
  border-style: inset;
}
figure {
  margin: 10px 0 0;
}
figure img {
  display: block;
  max-width: 100%;
  max-height: 180px;
  border: 3px solid white;
  box-sizing: border-box;
  margin-bottom: 6px;
}
.map-status {
  margin-top: 10px;
  padding: 4px 6px;
  border: 1px solid;
  border-color: #808080 white white #808080;
}
</style>
