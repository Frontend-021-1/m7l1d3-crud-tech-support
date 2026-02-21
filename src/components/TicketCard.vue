<script setup>
import { Icon } from '@iconify/vue';
import { computed } from 'vue'

const props = defineProps({
  ticket: {
    type: Object,
    required: true
  }
})

const emit = defineEmits([
  'delete',
  'toggle-status'
])

// Definir tipo de ícono según prioridad
const priorityIcon = computed(() => {
  if (props.ticket.priority === 1) {
    return 'lucide:clock'
  } else if (props.ticket.priority === 2) {
    return "lucide:wrench"
  } else if (props.ticket.priority === 3) {
    return "lucide:zap"
  }
})

const iconColor = computed(() => {
  if (props.ticket.priority === 1) {
    return 'text-success'
  } else if (props.ticket.priority === 2) {
    return "text-warning"
  } else if (props.ticket.priority === 3) {
    return "text-danger"
  }
})

const priorityClass = computed(() => {
  if (props.ticket.priority === 1) {
    return 'border-start border-4 border-success'
  } else if (props.ticket.priority === 2) {
    return "border-start border-4 border-warning"
  } else if (props.ticket.priority === 3) {
    return "border-start border-4 border-danger"
  }
})

</script>

<template>
  <div class="card h-100 border-0 shadow" :class="priorityClass">
    <div class="card-body">
      <div class="d-flex justify-content-between align-items-start">
        <h5 class="card-title">
          <Icon :icon="priorityIcon" class="me-2" :class="iconColor" width="24" height="24" />
          {{ ticket.title }}
        </h5>
        <span class="badge text-bg-secondary">Ticket #{{ ticket.id }}</span>
      </div>
      <p>Estado actual: <span :class="ticket.status ? 'text-success' : 'text-danger'">{{ ticket.status ? 'Resuelto' :
        'Pendiente' }}</span></p>
    </div>

    <div class="card-footer d-flex justify-content-between">
      <button class="btn btn-sm btn-outline-secondary" @click="$emit('toggle-status', ticket.id)">
        <Icon icon="lucide:refresh-cw" width="24" height="24" />
        Cambiar estado
      </button>

      <button class="btn btn-sm btn-outline-danger" aria-label="Eliminar ticket" @click="$emit('delete', ticket.id)">
        <Icon icon="lucide:trash-2" width="24" height="24" />
      </button>
    </div>

  </div>
</template>

<style scoped></style>