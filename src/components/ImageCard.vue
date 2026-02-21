<template>
  <div class="image-card">
    <img class="image" :src="imgSrc" :alt="imgAlt" />
    <p class="caption">{{ caption }}</p>
  </div>
</template>

<script setup>
defineProps({
  imgSrc: { type: String, required: true },
  imgAlt: { type: String, default: '' },
  caption: { type: String, default: '' }
})
</script>

<style scoped>
.image-card {
  width: 260px;
  border: 1px solid #ccc;
  border-radius: 12px;
  overflow: hidden;
  background: white;
}

.image {
  width: 100%;
  height: 180px;
  object-fit: cover;
  display: block;
}

.caption {
  margin: 0;
  padding: 10px;
  text-align: center;
  font-size: 0.95rem;
}
</style>