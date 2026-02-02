<script setup>
import { onMounted, ref } from "vue";
import { ApiMovie } from "@/service/api-movie.js";
import { buildUrlImage } from "@/utils/buildUrlImage.js";

const movies = ref([]);

const fetchMovies = async () => {
  try {
    const response = await ApiMovie.getPopularMovies()
    movies.value = response.results
  } catch (error) {
    console.error("Error fetching movies:", error);
  }
}

onMounted(fetchMovies);

const getYear = (date) => date ? date.split('-')[0] : 'N/A';
</script>

<template>
  <div class="page-container">

    <header class="section-header">
      <h1>Películas Populares <span class="fire">🔥</span></h1>
    </header>

    <div class="movies-grid">

      <div
          v-for="movie in movies"
          :key="movie.id"
          class="movie-card"
      >
        <RouterLink :to="{ path: `/details/${movie.id}` }" class="card-link">

          <div class="image-wrapper">
            <img
                :src="buildUrlImage(movie.poster_path)"
                :alt="movie.title"
                loading="lazy"
                class="movie-poster"
            />
            <div class="rating-badge">
              ⭐ {{ movie.vote_average.toFixed(1) }}
            </div>
          </div>

          <div class="card-info">
            <h3 class="movie-title">{{ movie.title }}</h3>
            <span class="movie-year">{{ getYear(movie.release_date) }}</span>
          </div>

        </RouterLink>
      </div>

    </div>
  </div>
</template>

<style scoped>
.page-container {
  padding: 2rem;
  background-color: #121212;
  min-height: 100vh;
}

h1 {
  color: white;
  font-size: 2rem;
  font-weight: 700;
  margin: 0;
}

.fire {
  font-size: 1.8rem;
}

.movies-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 2rem;
}


.movie-card {
  background-color: #1a1a1a;
  border-radius: 16px;
  overflow: hidden;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  border: 1px solid #333;
}

.movie-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 20px rgba(66, 184, 131, 0.15);
  border-color: #42b883;
}

.card-link {
  text-decoration: none;
  color: inherit;
  display: flex;
  flex-direction: column;
  height: 100%;
}


.image-wrapper {
  position: relative;
  overflow: hidden;
  aspect-ratio: 2/3;
}

.movie-poster {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.movie-card:hover .movie-poster {
  transform: scale(1.05);
}


.rating-badge {
  position: absolute;
  top: 10px;
  right: 10px;
  background-color: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(4px);
  color: #ffcc00;
  padding: 4px 8px;
  border-radius: 8px;
  font-size: 0.85rem;
  font-weight: bold;
  border: 1px solid rgba(255, 255, 255, 0.1);
}


.card-info {
  padding: 1rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  flex-grow: 1;
  background: linear-gradient(to bottom, #1a1a1a, #151515);
}

.movie-title {
  font-size: 1rem;
  color: #eeeeee;
  margin: 0 0 0.5rem 0;
  line-height: 1.4;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.movie-year {
  font-size: 0.85rem;
  color: #666;
  font-weight: 500;
}
</style>