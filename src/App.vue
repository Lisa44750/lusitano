<script setup lang="ts">
import { ref, computed } from 'vue'
import FlashCard, { type WordItem } from './components/FlashCard.vue'

// Base de données de mots
const words = ref<WordItem[]>([
  { id: 1, french: 'Le cheval', portuguese: 'O cavalo', category: 'Animaux' },
  { id: 2, french: 'Bonjour', portuguese: 'Olá', category: 'Salutations' },
  { id: 3, french: 'S\'il vous plaît', portuguese: 'Por favor', category: 'Politesse' },
  { id: 4, french: 'Merci', portuguese: 'Obrigado', category: 'Politesse' },
  { id: 5, french: 'Le café', portuguese: 'O café', category: 'Nourriture' },
  { id: 6, french: 'Le chien', portuguese: 'O cão', category: 'Animaux' },
  { id: 7, french: 'Au revoir', portuguese: 'Adeus', category: 'Salutations' }
])

// Variable pour stocker le texte saisi dans le champ de recherche
const searchQuery = ref('')

// Propriété calculée : filtre la liste automatiquement quand `searchQuery` change
const filteredWords = computed(() => {
  const query = searchQuery.value.toLowerCase().trim()
  
  if (!query) return words.value

  return words.value.filter(item => 
    item.french.toLowerCase().includes(query) ||
    item.portuguese.toLowerCase().includes(query) ||
    item.category.toLowerCase().includes(query)
  )
})
</script>

<template>
  <main class="container">
    <header class="header">
      <h1>Lusitano 🐴</h1>
      <p class="subtitle">Mon répertoire de vocabulaire portugais</p>
      
      <!-- Champ de recherche lié avec v-model -->
      <div class="search-box">
        <input 
          v-model="searchQuery" 
          type="text" 
          placeholder="Rechercher un mot ou une catégorie..."
          class="search-input"
        />
      </div>
    </header>

    <!-- Message si aucun mot ne correspond à la recherche -->
    <p v-if="filteredWords.length === 0" class="empty-message">
      Aucun mot ne correspond à votre recherche. 🔍
    </p>

    <!-- Grille dynamique basée sur la liste filtrée -->
    <div v-else class="grid">
      <FlashCard 
        v-for="item in filteredWords" 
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
  margin-bottom: 2rem;
}

.subtitle {
  color: #64748b;
  margin-top: 0.5rem;
  margin-bottom: 1.5rem;
}

.search-box {
  max-width: 400px;
  margin: 0 auto;
}

.search-input {
  width: 100%;
  padding: 0.75rem 1rem;
  font-size: 1rem;
  border: 2px solid #cbd5e1;
  border-radius: 8px;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
  box-sizing: border-box;
}

.search-input:focus {
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
}

.empty-message {
  text-align: center;
  color: #94a3b8;
  font-size: 1.1rem;
  margin-top: 3rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 1.5rem;
}
</style>