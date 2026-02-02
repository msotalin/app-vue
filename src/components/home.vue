<script setup>
import { useRouter } from 'vue-router'
const router = useRouter()

const irAPeliculas = () => {
  router.push('/movies')
}
</script>

<template>
  <div class="home-view">
    <div class="content-card">
      <div class="icon">🎬</div>
      <h1>Mini App <span class="highlight">Movies</span></h1>
      <p>Explora el catálogo de películas</p>

      <button @click="irAPeliculas" class="cta-button">
        Explorar Ahora
      </button>
    </div>
  </div>
</template>

<style scoped>

.home-view {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 70vh;
  text-align: center;
}


.content-card {
  background: rgba(255, 255, 255, 0.03);
  padding: 3rem;
  border-radius: 24px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  max-width: 500px;
  backdrop-filter: blur(10px);
  animation: fadeIn 0.8s ease-out;
}

.icon {
  font-size: 4rem;
  margin-bottom: 1rem;
  filter: drop-shadow(0 0 20px rgba(66, 184, 131, 0.3));
}


h1 {
  font-size: 2.5rem;
  font-weight: 800;
  margin-bottom: 1rem;
  color: #ffffff;
  letter-spacing: -1px;
}


.highlight {
  color: #42b883;
}


p {
  color: #a0a0a0;
  font-size: 1.1rem;
  line-height: 1.6;
  margin-bottom: 2rem;
}


.cta-button {
  background-color: #42b883;
  color: #1a1a1a;
  border: none;
  padding: 12px 32px;
  font-size: 1rem;
  font-weight: 700;
  border-radius: 50px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(66, 184, 131, 0.3);
}

.cta-button:hover {
  transform: translateY(-2px); /* Se eleva un poco */
  box-shadow: 0 6px 20px rgba(66, 184, 131, 0.5);
  background-color: #3aa876;
}

.cta-button:active {
  transform: translateY(0);
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>