<script setup>
import TicketCard from './TicketCard.vue';



const props = defineProps({
  tickets: {
    type: Array,
    required: true
  }
})

const emit = defineEmits([
  'delete',
  'toggle-status'
])

const handleDeleteTicket = (id) => {
  emit('delete', id)
}

const handleTicketStatus = (id) => {
  emit('toggle-status', id)
}
</script>

<template>
  <div>
    <h3 class="my-3">Tickets</h3>
    <div class="row row-cols-1 row-cols-md-3 g-3">
      <TransitionGroup name="list">
        <div class="col" v-for="ticket in tickets" :key="ticket.id">
          <TicketCard :ticket="ticket" @delete="handleDeleteTicket" @toggle-status="handleTicketStatus" />
        </div>
      </TransitionGroup>
    </div>
  </div>
</template>

<style scoped>
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

/* Cuando se crea el componente se traslada 30px hacia abajo */
.list-enter-from {
  opacity: 0;
  transform: translateY(30px);
}

/* Cuando se destruye el componente se traslada 30px hacia arriba */
.list-leave-to {
  opacity: 0;
  transform: translateY(-30px);
}
</style>