<script setup>
import { ref, onMounted, computed } from 'vue'
import Navbar from './components/Navbar.vue'
import TicketList from './components/TicketList.vue'
import TicketStats from './components/TicketStats.vue'
import TicketForm from './components/TicketForm.vue'

const tickets = ref([])
const currentView = ref('dashboard')

onMounted(() => {
  tickets.value = [
    { id: 1, title: 'Error de login', priority: 1, status: true },
    { id: 2, title: 'Error de registro', priority: 2, status: false },
    { id: 3, title: 'Error de recuperación de contraseña', priority: 3, status: true }
  ]
})

// Operaciones CRUD - START
// const deleteTicket = (id) => tickets.value = tickets.value.filter(ticket => ticket.id !== id)
const deleteTicket = (id) => {
  const index = tickets.value.findIndex(ticket => ticket.id === id)
  if (index !== -1) {
    tickets.value.splice(index, 1)
  }
}

const toggleTicketStatus = (id) => {
  tickets.value = tickets.value.map(ticket => {
    ticket.id === id ? ticket.status = !ticket.status : ticket
    return ticket
  })
}

const createTicket = (newTicket) => tickets.value.push(newTicket)
// Operaciones CRUD - END

// Custom Event Handlers (manejadores de Eventos personalizados/emits)
const handleDeleteTicket = (id) => {
  console.log(`Eliminando ticket con id: ${id}`)
  deleteTicket(id)
}

const handleStatusToggle = (id) => {
  console.log(`Cambiando estado de ticket con id: ${id}`)
  toggleTicketStatus(id)
}

const defineViewComponent = computed(() => {
  if (currentView.value === 'dashboard') {
    return TicketList
  } else if (currentView.value === 'ticketStats') {
    return TicketStats
  } else if (currentView.value === 'ticketForm') {
    return TicketForm
  }
})

</script>

<template>
  <div class="container-fluid">
    <div class="row">
      <div class="sidebar col-md-3 col-lg-2 border bg-body-tertiary">
        <Navbar :current-view="currentView" @update-view="currentView = $event" />
      </div>

      <div class="col-md-9 col-lg-10">
        <main class="container my-4">
          <h1 class="display-6">Sistema de tickets</h1>

          <keep-alive>
            <Transition mode="out-in" :appear="true">
              <component :is="defineViewComponent" :tickets="tickets" @delete="handleDeleteTicket"
                @toggle-status="handleStatusToggle" @create-ticket="createTicket" />
            </Transition>
          </keep-alive>
        </main>
      </div>
    </div>
  </div>
</template>

<style scoped>
.sidebar {
  height: 100vh;
}

.v-enter-active,
.v-leave-active {
  transition: opacity 0.5s ease;
}

.v-enter-from,
.v-leave-to {
  opacity: 0;
}
</style>
