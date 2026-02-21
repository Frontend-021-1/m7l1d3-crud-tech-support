<script setup>
import { computed } from 'vue'
import { Icon } from '@iconify/vue'
import StatsCard from './StatsCard.vue'

const props = defineProps(['tickets'])
const total = computed(() => props.tickets.length)
const pendientes = computed(() => props.tickets.filter(tickets => !tickets.status).length)
</script>

<template>
  <div>
    <h3 class="my-3">Resumen de IT</h3>
    <div class="row row-cols-1 row-cols-md-3 g-3">
      <div class="col">
        <StatsCard>
          <template #body>
            <h5 class="card-title">
              <Icon icon="lucide:ticket" width="24" height="24" class="me-2" />Total tickets
            </h5>
            <p class="lead">Tickets recibidos: {{ total }}</p>
          </template>
        </StatsCard>
      </div>
      <div class="col">
        <StatsCard>
          <template #body>
            <h5 class="card-title">
              <Icon icon="lucide:ticket-x" width="24" height="24" class="me-2" />Tickets pendientes
            </h5>
            <p class="lead">Tickets sin resolver: {{ pendientes }}</p>
          </template>
        </StatsCard>
      </div>
      <StatsCard>
        <template #body>
          <h5 class="card-title">
            <Icon icon="lucide:ticket-check" width="24" height="24" class="me-2" />resueltos
          </h5>
          <p class="lead">Tickets cerrados: {{ total - pendientes }}</p>
        </template>
      </StatsCard>
    </div>
    <!-- <ul class="list-group">
      <li class="list-group-item">Total tickets: {{ total }}</li>
      <li class="list-group-item">Tickets pendientes: {{ pendientes }}</li>
      <li class="list-group-item">Tickets resueltos: {{ total - pendientes }}</li>
    </ul> -->
  </div>
</template>

<style scoped></style>