<script setup>
</script>

<template>
  <div class="app-layout">
    <header>
      <div class="logo-container">
        <h1>App Movies</h1>
        <span class="dot">.</span>
      </div>

      <nav>
        <input
            type="text"
            class="search-input"
            placeholder="🔍 Buscar..."
        >

        <RouterLink to="/movies" class="nav-btn">
          Peliculas
        </RouterLink>
      </nav>
    </header>

    <main>
      <RouterView />
    </main>
  </div>
</template>

<style scoped>
/* Contenedor principal para fuente y fondo global */
.app-layout {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  background-color: #121212; /* Fondo muy oscuro para toda la app */
  min-height: 100vh;
  color: #ffffff;
}

/* Header con efecto Glassmorphism */
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 3rem; /* Más espacio a los lados */
  background-color: rgba(26, 26, 26, 0.95); /* Semitransparente */
  backdrop-filter: blur(10px); /* Efecto borroso detrás */
  border-bottom: 1px solid #333;
  position: sticky;
  top: 0;
  z-index: 100;
}

/* Estilos del Logo */
.logo-container {
  display: flex;
  align-items: baseline;
  cursor: pointer;
}

h1 {
  margin: 0;
  font-size: 1.6rem;
  font-weight: 800;
  letter-spacing: -0.5px;
  background: linear-gradient(to right, #42b883, #35495e); /* Degradado Vue */
  -webkit-background-clip: text;
  color: transparent; /* El texto toma el color del degradado */
  transition: opacity 0.3s;
}

.dot {
  color: #42b883;
  font-size: 2rem;
  line-height: 0;
}

/* Navegación */
nav {
  display: flex;
  align-items: center;
  gap: 20px;
}

/* Input de Búsqueda Moderno */
.search-input {
  background-color: #2a2a2a;
  border: 1px solid transparent;
  border-radius: 50px; /* Borde completamente redondo */
  padding: 10px 20px;
  color: #eee;
  font-size: 0.9rem;
  width: 200px;
  outline: none;
  transition: all 0.3s ease;
}

.search-input:focus {
  width: 250px; /* Se expande al escribir */
  background-color: #333;
  border-color: #42b883;
  box-shadow: 0 0 0 4px rgba(66, 184, 131, 0.1); /* Resplandor suave */
}

.search-input::placeholder {
  color: #888;
}

/* Botón de Navegación */
.nav-btn {
  text-decoration: none;
  color: #e0e0e0;
  font-weight: 600;
  font-size: 0.95rem;
  padding: 8px 16px;
  border-radius: 12px;
  background-color: transparent;
  transition: all 0.3s ease;
  border: 1px solid transparent;
}

.nav-btn:hover {
  background-color: rgba(66, 184, 131, 0.15);
  color: #42b883;
}

.router-link-active {
  background-color: #42b883;
  color: #121212 !important; /* Texto oscuro para contraste */
  box-shadow: 0 4px 15px rgba(66, 184, 131, 0.4);
}

/* Área principal */
main {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}
</style>