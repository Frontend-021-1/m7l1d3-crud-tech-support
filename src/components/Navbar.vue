<script setup>
import { Icon } from '@iconify/vue';

const props = defineProps(['currentView'])

const emit = defineEmits(['update-view'])
</script>

<template>
  <div>
    <div class="py-3 border-bottom">
      <a class="navbar-brand" href="#">TechSupport</a>
    </div>
    <ul class="nav flex-columns border-bottom">
      <li class="nav-item">
        <a href="#" class="nav-link" :class="{ 'active': currentView === 'dasboard' }"
          @click="$emit('update-view', 'dashboard')">
          <Icon icon="lucide:layout-dashboard" width="24" height="24" />
          Dashboard
        </a>
      </li>
      <li class="nav-item">
        <a href="#" class="nav-link" :class="{ 'active': currentView === 'ticketStats' }"
          @click="$emit('update-view', 'ticketStats')">
          <Icon icon="lucide:chart-area" width="24" height="24" />
          Ticket Stats
        </a>
      </li>
      <li class="nav-item">
        <a href="#" class="nav-link" :class="{ 'active': currentView === 'ticketForm' }"
          @click="$emit('update-view', 'ticketForm')">
          <Icon icon="lucide:circle-plus" width="24" height="24" />
          Crear Ticket
        </a>
      </li>
    </ul>
  </div>
</template>

<style scoped></style>