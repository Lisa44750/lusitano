<script setup lang="ts">
import { ref } from 'vue'

export interface WordItem {
  id: number
  french: string
  portuguese: string
  category: string
}

// 1. On stocke le résultat de defineProps dans "props" !
const props = defineProps<{
  word: WordItem
}>()

// 2. Définition de l'événement de suppression
const emit = defineEmits<{
  (e: 'delete', id: number): void
}>()

const isRevealed = ref(false)

function toggleTranslation() {
  isRevealed.value = !isRevealed.value
}

function handleDelete(event: Event) {
  // Empêche le clic sur la croix de retourner la carte
  event.stopPropagation()
  emit('delete', props.word.id)
}
</script>

<template>
  <div class="card" @click="toggleTranslation">
    <div class="card-header">
      <span class="badge">{{ word.category }}</span>
      <button class="btn-delete" title="Supprimer" @click="handleDelete">×</button>
    </div>
    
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
  position: relative;
}

.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.5rem;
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

.btn-delete {
  background: transparent;
  border: none;
  color: #94a3b8;
  font-size: 1.25rem;
  font-weight: bold;
  cursor: pointer;
  line-height: 1;
  padding: 0 0.25rem;
  border-radius: 4px;
  transition: color 0.2s, background 0.2s;
}

.btn-delete:hover {
  color: #ef4444;
  background: #fee2e2;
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
