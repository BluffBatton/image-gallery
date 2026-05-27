<script setup>
defineProps({
  image: {
    type: Object,
    required: true
  },
  isFavorite: {
    type: Boolean,
    required: true
  }
})

defineEmits(['toggle-favorite'])
</script>

<template>
  <article class="image-card">
    <img
      :src="image.download_url"
      :alt="image.author"
      loading="lazy"
    />

    <div class="image-info">
      <div>
        <h2>{{ image.author }}</h2>
        <p>#{{ image.id }}</p>
      </div>

      <button
        class="favorite-button"
        :class="{ active: isFavorite }"
        @click="$emit('toggle-favorite')"
      >
        ★
      </button>
    </div>
  </article>
</template>