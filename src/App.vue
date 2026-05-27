<script setup>
import { ref, computed, onMounted } from 'vue'
import ImageCard from './components/ImageCard.vue'

const images = ref([])
const favoriteIds = ref([])
const searchQuery = ref('')
const selectedFilter = ref('all')
const isLoading = ref(false)
const errorMessage = ref('')

const currentPage = ref(1)
const imagesPerPage = 20

const loadImages = async (page = currentPage.value) => {
  isLoading.value = true
  errorMessage.value = ''

  try {
    const response = await fetch(
      `https://picsum.photos/v2/list?page=${page}&limit=${imagesPerPage}`
    )

    if (!response.ok) {
      throw new Error('Failed to load images')
    }

    images.value = await response.json()
    currentPage.value = page
  } catch (error) {
    errorMessage.value = 'Failed to load images. Please try again.'
  } finally {
    isLoading.value = false
  }
}

const toggleFavorite = (imageId) => {
  if (favoriteIds.value.includes(imageId)) {
    favoriteIds.value = favoriteIds.value.filter(id => id !== imageId)
  } else {
    favoriteIds.value.push(imageId)
  }
}

const isFavorite = (imageId) => {
  return favoriteIds.value.includes(imageId)
}

const goToPreviousPage = () => {
  if (currentPage.value > 1) {
    loadImages(currentPage.value - 1)
  }
}

const goToNextPage = () => {
  loadImages(currentPage.value + 1)
}

const filteredImages = computed(() => {
  let result = images.value

  if (selectedFilter.value === 'favorites') {
    result = result.filter(image => favoriteIds.value.includes(image.id))
  }

  if (searchQuery.value.trim() !== '') {
    result = result.filter(image =>
      image.author.toLowerCase().includes(searchQuery.value.toLowerCase())
    )
  }

  return result
})

onMounted(() => {
  loadImages()
})
</script>

<template>
  <main class="page">
    <section class="gallery-card">
      <h1>Image Gallery</h1>

      <div class="toolbar">
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Search by author"
        />

        <div class="filters">
          <button
            :class="{ active: selectedFilter === 'all' }"
            @click="selectedFilter = 'all'"
          >
            All
          </button>

          <button
            :class="{ active: selectedFilter === 'favorites' }"
            @click="selectedFilter = 'favorites'"
          >
            Favorites
          </button>
        </div>
      </div>

      <div v-if="isLoading" class="message">
        Loading images...
      </div>

      <div v-else-if="errorMessage" class="error-box">
        <p>{{ errorMessage }}</p>
        <button @click="loadImages">Try again</button>
      </div>

      <div v-else>
        <div v-if="filteredImages.length === 0" class="message">
          No images found
        </div>

        <div v-else class="gallery-grid">
          <ImageCard
            v-for="image in filteredImages"
            :key="image.id"
            :image="image"
            :is-favorite="isFavorite(image.id)"
            @toggle-favorite="toggleFavorite(image.id)"
          />
        </div>

        <div class="pagination">
          <button
            :disabled="currentPage === 1 || isLoading"
            @click="goToPreviousPage"
          >
            Previous
          </button>

          <span>Page {{ currentPage }}</span>

          <button
            :disabled="isLoading"
            @click="goToNextPage"
          >
            Next
          </button>
        </div>
      </div>
    </section>
  </main>
</template>