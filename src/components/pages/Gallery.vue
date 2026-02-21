<template>
  <div>
    <div class="gallery">
      <ImageCard
        :imgSrc="punch"
        imgAlt="punch"
        caption="Punch photo 1"
      />

      <ImageCard
        :imgSrc="punch2"
        imgAlt="punch2"
        caption="Punch photo 2"
      />
    </div>

    <p>Even monkeys deserve love.</p>
  </div>
</template>

<script setup>
    import ImageCard from '../ImageCard.vue'

    import punch from '../../assets/punch.jpg'
    import punch2 from '../../assets/punch2.jpg'    
</script>

<style scoped>
.gallery {
  display: flex;
  gap: 16px;
  justify-content: center;
  flex-wrap: wrap;
}
</style>