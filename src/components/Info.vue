<script setup>
defineProps({
  name: String,
  value: String
})
</script>

<template>
    <div class="info">
        <p>{{name}}</p>
        <p>{{value}}</p>
    </div>
</template>
