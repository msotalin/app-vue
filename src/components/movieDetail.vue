<script setup>
import { useRoute } from 'vue-router'
import { ApiMovie } from "@/service/api-movie.js";
import { onMounted, ref } from "vue";
import { buildUrlImage } from "@/utils/buildUrlImage.js";

const route = useRoute()
const id = route.params.id

const details = ref(null)

const fetchDetails = async () => {
  try {
    const response = await ApiMovie.getMovieDetails(id)
    details.value = response
  } catch (error) {
    console.error("Error al cargar detalles:", error)
  }
}

onMounted(() => {
  fetchDetails()
})
</script>

<template>
  <div v-if="details" class="detail-container">

    <div
        class="backdrop-image"
        :style="{ backgroundImage: `url(${buildUrlImage(details.backdrop_path || details.poster_path)})` }"
    ></div>

    <div class="overlay"></div>

    <div class="content-wrapper">

      <div class="poster-card">
        <img
            :src="buildUrlImage(details.poster_path)"
            :alt="details.title"
            class="poster-img"
        />
      </div>

      <div class="info-section">
        <h1 class="title">{{ details.title }}</h1>
        <div class="genres-list">
          <span
              v-for="genre in details.genres"
              :key="genre.id"
              class="genre-badge"
          >
            {{ genre.name }}
          </span>
        </div>

        <div class="overview-box">
          <h3>Sinopsis</h3>
          <p class="overview-text">{{ details.overview }}</p>
        </div>

        <div class="meta-data" v-if="details.release_date">
          <span>📅 {{ details.release_date.split('-')[0] }}</span>
          <span v-if="details.vote_average">⭐ {{ details.vote_average.toFixed(1) }}</span>
          <span v-if="details.runtime">⏱ {{ details.runtime }} min</span>
        </div>
      </div>

    </div>
  </div>

  <div v-else class="loading">
    <p>Cargando película...</p>
  </div>
</template>

<style scoped>

.detail-container {
  position: relative;
  min-height: 90vh;
  width: 100%;
  overflow: hidden;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
}

.backdrop-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  filter: blur(20px);
  z-index: -2;
  transform: scale(1.1);
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to top, #121212 10%, rgba(18, 18, 18, 0.6) 100%);
  z-index: -1;
}


.content-wrapper {
  display: flex;
  gap: 3rem;
  max-width: 1100px;
  width: 90%;
  padding: 2rem 0;
  z-index: 1;
  align-items: flex-start;
}


.poster-card {
  flex-shrink: 0;
}

.poster-img {
  width: 300px;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
  transition: transform 0.3s ease;
}

.poster-img:hover {
  transform: scale(1.02);
}


.info-section {
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding-top: 1rem;
}

.title {
  font-size: 3rem;
  font-weight: 800;
  line-height: 1.1;
  margin-bottom: 0.5rem;
  text-shadow: 0 2px 4px rgba(0,0,0,0.5);
}

.genres-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 2rem;
}

.genre-badge {
  background-color: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: 6px 14px;
  border-radius: 50px;
  font-size: 0.85rem;
  font-weight: 600;
  backdrop-filter: blur(5px);
  transition: background 0.3s;
}

.genre-badge:hover {
  background-color: #42b883;
  color: #121212;
  border-color: #42b883;
}

.overview-box h3 {
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
  color: #ddd;
}

.overview-text {
  font-size: 1.05rem;
  line-height: 1.6;
  color: #cccccc;
  max-width: 700px;
}

.meta-data {
  margin-top: 2rem;
  display: flex;
  gap: 20px;
  font-size: 0.9rem;
  color: #aaa;
  font-weight: 600;
}

.loading {
  text-align: center;
  margin-top: 3rem;
  color: #888;
}

  .poster-img {
    width: 200px;
    margin-bottom: 1rem;
  }

  .genres-list, .meta-data {
    justify-content: center;
  }

</style>