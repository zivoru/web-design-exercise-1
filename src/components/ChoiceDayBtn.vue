<script setup>

defineProps({
  icon: String,
  day: String,
  deg: String,
  active: Boolean
})

</script>

<template>
  <div class="choice-day-btn" :class="{ 'active': active }">
    <img :src="icon" alt="weather-icon" width="32px">
    <span>{{ day }}</span>
    <span>{{ deg }} °C</span>
  </div>
</template>
