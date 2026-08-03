<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import FlashCard, { type WordItem } from './components/FlashCard.vue'

// Clé de stockage dans le navigateur
const STORAGE_KEY = 'lusitano_words'

// Mots par défaut si le localStorage est vide
const defaultWords: WordItem[] = [
  { id: 1, french: 'Le cheval', portuguese: 'O cavalo', category: 'Animaux' },
  { id: 2, french: 'Bonjour', portuguese: 'Olá', category: 'Salutations' },
  { id: 3, french: 'S\'il vous plaît', portuguese: 'Por favor', category: 'Politesse' },
  { id: 4, french: 'Merci', portuguese: 'Obrigado', category: 'Politesse' },
  { id: 5, french: 'Le café', portuguese: 'O café', category: 'Nourriture' }
]

// 1. Initialisation : Récupération des données sauvegardées ou chargement des mots par défaut
const savedData = localStorage.getItem(STORAGE_KEY)
const words = ref<WordItem[]>(savedData ? JSON.parse(savedData) : defaultWords)

// 2. Observer (watch) : Sauvegarde automatique dès que le tableau de mots change
watch(
  words,
  (newWords) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(newWords))
  },
  { deep: true }
)

// Formulaire
const newFrench = ref('')
const newPortuguese = ref('')
const newCategory = ref('Vocabulaire')

// Recherche
const searchQuery = ref('')

function addWord() {
  if (!newFrench.value.trim() || !newPortuguese.value.trim()) return

  const newWord: WordItem = {
    id: Date.now(),
    french: newFrench.value.trim(),
    portuguese: newPortuguese.value.trim(),
    category: newCategory.value.trim() || 'Vocabulaire'
  }

  words.value.unshift(newWord)

  newFrench.value = ''
  newPortuguese.value = ''
  newCategory.value = 'Vocabulaire'
}

// Fonction pour supprimer un mot
function deleteWord(idToDelete: number) {
  words.value = words.value.filter(item => item.id !== idToDelete)
}

// Filtrage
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
      <!-- Ajout du logo -->
      <img src="/logo.png" alt="Logo Lusitano" class="logo" />
      <h1>Lusitano 🐴</h1>
      <p class="subtitle">Mon répertoire de vocabulaire portugais</p>
    </header>

    <!-- Formulaire d'ajout -->
    <form class="add-form" @submit.prevent="addWord">
      <h3>Ajouter un nouveau mot</h3>
      <div class="form-grid">
        <input 
          v-model="newFrench" 
          type="text" 
          placeholder="Mot en français (ex: Le chat)" 
          required 
        />
        <input 
          v-model="newPortuguese" 
          type="text" 
          placeholder="Traduction en portugais (ex: O gato)" 
          required 
        />
        <input 
          v-model="newCategory" 
          type="text" 
          placeholder="Catégorie (ex: Animaux)" 
        />
      </div>
      <button type="submit" class="btn-submit">➕ Ajouter le mot</button>
    </form>

    <hr class="separator" />

    <!-- Recherche -->
    <div class="search-box">
      <input 
        v-model="searchQuery" 
        type="text" 
        placeholder="Rechercher un mot ou une catégorie..."
        class="search-input"
      />
    </div>

    <!-- Grille de cartes -->
    <p v-if="filteredWords.length === 0" class="empty-message">
      Aucun mot ne correspond à votre recherche. 🔍
    </p>

    <div v-else class="grid">
      <FlashCard 
        v-for="item in filteredWords" 
        :key="item.id" 
        :word="item" 
        @delete="deleteWord"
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
}

.add-form {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  padding: 1.5rem;
  border-radius: 12px;
  margin-bottom: 2rem;
}

.add-form h3 {
  margin-top: 0;
  margin-bottom: 1rem;
  color: #334155;
  font-size: 1.1rem;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.form-grid input {
  padding: 0.6rem 0.8rem;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 0.95rem;
}

.btn-submit {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
  width: 100%;
}

.btn-submit:hover {
  background: #1d4ed8;
}

.separator {
  border: 0;
  height: 1px;
  background: #e2e8f0;
  margin: 2rem 0;
}

.search-box {
  max-width: 400px;
  margin: 0 auto 2rem auto;
}

.search-input {
  width: 100%;
  padding: 0.75rem 1rem;
  font-size: 1rem;
  border: 2px solid #cbd5e1;
  border-radius: 8px;
  outline: none;
  box-sizing: border-box;
}

.search-input:focus {
  border-color: #2563eb;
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