<script setup>
import { ref } from 'vue'

const emit = defineEmits([
  'create-ticket'
])

const title = ref('')
const priority = ref(null)

const resetForm = () => {
  title.value = ''
  priority.value = null
}

const handleSubmit = () => {
  if (title.value === '' || priority.value === null) return

  emit('create-ticket', {
    title: title.value,
    priority: priority.value,
    status: false,
    id: crypto.randomUUID().slice(0, 5)
  })
  resetForm()
}

</script>

<template>
  <form @submit.prevent="handleSubmit" class="rounded p-4 shadow-sm">
    <h2 class="h4 mb-3">Nuevo ticket</h2>
    <div class="d-flex gap-3 align-items-center ">
      <div class="mb-3">
        <label for="title" class="form-label">Título</label>
        <input type="text" id="title" class="form-control" placeholder="Ej: Fallo en el login" v-model.trim="title">
      </div>

      <div class="mb-3">
        <label class="form-label" for="priority">Prioridad</label>
        <select class="form-select" id="prioridad" aria-label="Seleccionar prioridad del ticket"
          v-model.number="priority">
          <option selected>Seleccione prioridad del Ticket</option>
          <option value="1">Baja</option>
          <option value="2">Media</option>
          <option value="3">Alta</option>
        </select>
      </div>
    </div>
    <div class="d-grid">
      <button type="submit" class="btn btn-primary">Crear Ticket</button>
    </div>
  </form>
</template>

<style scoped></style>