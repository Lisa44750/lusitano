<script setup lang="ts">
import { ref } from 'vue'
import FlashCard, { type WordItem } from './components/FlashCard.vue'

// Notre base de données de vocabulaire
const words = ref<WordItem[]>([
  { id: 1, french: 'Le cheval', portuguese: 'O cavalo', category: 'Animaux' },
  { id: 2, french: 'Bonjour', portuguese: 'Olá', category: 'Salutations' },
  { id: 3, french: 'S\'il vous plaît', portuguese: 'Por favor', category: 'Politesse' },
  { id: 4, french: 'Merci', portuguese: 'Obrigado', category: 'Politesse' },
  { id: 5, french: 'Le café', portuguese: 'O café', category: 'Nourriture' }
])
</script>

<template>
  <main class="container">
    <header class="header">
      <h1>Lusitano 🐴</h1>
      <p class="subtitle">Mon répertoire de vocabulaire portugais</p>
    </header>

    <div class="grid">
      <FlashCard 
        v-for="item in words" 
        :key="item.id" 
        :word="item" 
      />
    </div>
  </main>
</template>

<style scoped>
.container {
  font-family: system-ui, -apple-system, sans-serif;
  max-width: 800px;
  margin: 2rem auto;
  padding: 0 1rem;
}

.header {
  text-align: center;
  margin-bottom: 2.5rem;
}

.subtitle {
  color: #64748b;
  margin-top: 0.5rem;
}

/* Grille réactive : 1 colonne sur mobile, 2 ou 3 sur écran plus grand */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 1.5rem;
}
</style>