<template>
  <div class="event-info">
    <div>{{ event.category }}</div>
    <div>{{ event.organizer }}</div>
  </div>
</template>

<script setup lang="ts">
import type { Event } from '@/types'
defineProps<{ event: Event }>()
</script>

<style scoped>
.event-info {
  text-align: center;
  font-size: 16px;
}
</style>