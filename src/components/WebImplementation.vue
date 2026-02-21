<template>
    <h2>Web Implementation Assignment</h2>

    <button type="button" @click="emit('navigate', 'home')">Home</button>
    <button type="button" @click="emit('navigate', 'about')">About</button>
    <button type="button" @click="emit('navigate', 'gallery')">Gallery</button>
</template>


<script setup>
    const emit = defineEmits(['navigate'])
</script>


<style scoped>
</style>