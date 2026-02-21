<template>
    <h4>{{ title }}</h4>
</template>

<script setup>
    defineProps(['title'])
</script>

<style scoped>
h4 {
  text-align: center;
  border-bottom: 2px solid black;
  padding: 10px;
}
</style>