<template>
  <div class="d-flex flex-wrap justify-content-center my-3 align-items-baseline gap-4">
    <a class="d-flex text-light flex-column align-items-center justify-content-center" :href="gcal" target="_blank"
      rel="noopener noreferrer">
      <div class="card-deck mb-3">
        <div class="card p-3 d-flex flex-column align-items-center justify-content-center bg-dark text-light">
          <i class="mdi mdi-calendar fs-2 mb-3"></i>
          <h3>When</h3>
          <p class="mb-0">Saturday, {{ conference.date }}</p>
          <p>8:30 AM - 6:00 PM MST</p>
        </div>
      </div>
    </a>
    <a class="d-flex text-white flex-column align-items-center justify-content-center" :href="directions" target="_blank"
      rel="noopener noreferrer">
      <div class="card p-3 d-flex flex-column align-items-center justify-content-center bg-primary text-white">
        <i class="mdi mdi-map-marker fs-2 mb-3"></i>
        <h3>Where</h3>
        <p class="mb-0">{{ conference.venue }}</p>
        <p>{{ conference.address }}</p>
      </div>
    </a>
  </div>
</template>


<script>
import { AppState } from '../AppState.js';

export default {
  computed: {
    conference() {
      return AppState.event;
    },
    startTime() {
      return AppState.event.dTime;
    },
    gcal() {
      const e = AppState.event
      // Calendar block matches the card above: 8:30 AM - 6:00 PM, relative to the 9:00 AM dTime start
      const start = new Date(e.dTime.getTime() - 30 * 60 * 1000)
      const end = new Date(e.dTime.getTime() + 9 * 60 * 60 * 1000)
      // Google wants UTC as YYYYMMDDTHHMMSSZ
      const fmt = (d) => d.toISOString().replace(/[-:]/g, '').replace(/\.\d{3}/, '')
      const params = new URLSearchParams({
        action: 'TEMPLATE',
        text: `${e.name} ${e.dTime.getFullYear()}`,
        details: e.snippet,
        location: e.address,
        dates: `${fmt(start)}/${fmt(end)}`
      })
      return `https://www.google.com/calendar/render?${params}`;
    },
    directions() {
      return `https://www.google.com/maps/place/${AppState.event.address}`;
    }
  }
}
</script>


<style lang="scss" scoped>
.card-deck {
  display: flex;
  flex-wrap: wrap;
  gap: 1em;

  .card {
    width: 320px;
    max-width: 100%;
  }
}
</style>