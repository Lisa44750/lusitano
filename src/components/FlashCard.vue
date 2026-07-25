<script setup lang="ts">
import { ref } from 'vue'

// 1. Définition de l'interface TypeScript pour un mot
export interface WordItem {
  id: number
  french: string
  portuguese: string
  category: string
}

// 2. Définition des Props reçues par le composant
defineProps<{
  word: WordItem
}>()

// 3. État local de la carte
const isRevealed = ref(false)

function toggleTranslation() {
  isRevealed.value = !isRevealed.value
}
</script>

<template>
  <div class="card" @click="toggleTranslation">
    <span class="badge">{{ word.category }}</span>
    <h3 class="word">{{ word.french }}</h3>
    <p class="translation" :class="{ visible: isRevealed }">
      {{ isRevealed ? word.portuguese : 'Cliquez pour révéler' }}
    </p>
  </div>
</template>

<style scoped>
.card {
  background: #ffffff;
  border: 2px solid #e2e8f0;
  border-radius: 12px;
  padding: 1.5rem;
  cursor: pointer;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
  transition: transform 0.2s, box-shadow 0.2s;
  text-align: center;
}

.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}

.badge {
  background: #eff6ff;
  color: #2563eb;
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
}

.word {
  font-size: 1.5rem;
  color: #1e293b;
  margin: 0.75rem 0 0.5rem 0;
}

.translation {
  color: #94a3b8;
  font-style: italic;
  font-size: 1rem;
  transition: color 0.3s;
}

.translation.visible {
  color: #16a34a;
  font-weight: bold;
  font-style: normal;
}
</style>