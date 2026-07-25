<script setup lang="ts">
import { ref } from 'vue'

// Variable réactive pour gérer l'affichage de la traduction
const isRevealed = ref(false)

// Fonction pour basculer l'état
function toggleTranslation() {
  isRevealed.value = !isRevealed.value
}
</script>

<template>
  <main class="container">
    <h1>Lusitano 🐴</h1>
    <p class="subtitle">Apprendre le portugais facilement</p>

    <div class="card" @click="toggleTranslation">
      <span class="badge">Vocabulaire</span>
      <h2 class="word">Le cheval</h2>
      <p class="translation" :class="{ visible: isRevealed }">
        {{ isRevealed ? 'O cavalo' : 'Cliquez pour révéler la traduction' }}
      </p>
    </div>
  </main>
</template>

<style scoped>
.container {
  font-family: system-ui, -apple-system, sans-serif;
  max-width: 500px;
  margin: 2rem auto;
  padding: 1rem;
  text-align: center;
}

.subtitle {
  color: #666;
  margin-bottom: 2rem;
}

.card {
  background: #ffffff;
  border: 2px solid #e2e8f0;
  border-radius: 12px;
  padding: 2rem;
  cursor: pointer;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s, box-shadow 0.2s;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}

.badge {
  background: #eff6ff;
  color: #2563eb;
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  font-size: 0.875rem;
  font-weight: 600;
}

.word {
  font-size: 1.75rem;
  color: #1e293b;
  margin: 1rem 0 0.5rem 0;
}

.translation {
  color: #94a3b8;
  font-style: italic;
  font-size: 1.1rem;
  transition: color 0.3s;
}

.translation.visible {
  color: #16a34a;
  font-weight: bold;
  font-style: normal;
}
</style>