<template>
    <Header title="About" />

    <p>My name is {{ name }}. I am 21 years old. I am a junior in college.</p>
</template>

<script setup>
    import { ref } from 'vue'

    const name = ref("Chris")
</script>