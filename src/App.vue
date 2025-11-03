<script setup>
import { ref } from 'vue';
import Calendar from './components/Calendar.vue';
const date = ref('')

</script>

<template>
  <Calendar v-model="date"/>  
  <p>Выбрана дата: {{ date }}</p>
</template>