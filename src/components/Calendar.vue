<script setup>
import { ref, computed, watch } from 'vue';

const props = defineProps({
  startDate: { type: String, default: '' }
})
const emit = defineEmits(['update:modelValue', 'date-selected'])
const lang = ref('ru')

const langData = {
  ru: {
    months: ['Январь','Февраль','Март','Апрель','Май','Июнь','Июль','Август','Сентябрь','Октябрь','Ноябрь','Декабрь'],
    week: ['Пн','Вт','Ср','Чт','Пт','Сб','Вс']
  },
  en: {
    months: ['January','February','March','April','May','June','July','August','September','October','November','December'],
    week: ['Mon','Tue','Wed','Thu','Fri','Sat','Sun']
  }
}
const today = new Date()
const months = computed(() => langData[lang.value].months)
const week = computed(() => langData[lang.value].week)
const currentDay = ref(props.startDate? new Date(props.startDate) : today)
const currentYear = ref(currentDay.value.getFullYear())
const currentMonth = ref(currentDay.value.getMonth())


const daysInMonth = computed(() => {
  const days = [];
  const firstDay = new Date(currentYear.value, currentMonth.value, 1)
  const lastDay = new Date(currentYear.value, currentMonth.value + 1, 0)
  const totalDays = lastDay.getDate()
  const offset = (firstDay.getDay() + 6) % 7

  for (let i = 0; i < offset; i++) {
    days.push({ day: '', date: null })
  }

  for (let i = 1; i <= totalDays; i++) {
    days.push({
      day: i,
      date: new Date(currentYear.value, currentMonth.value, i)
    })
  }
  return days
})



const prevMonth = () => {
  if(currentMonth.value == 0){
    currentMonth.value = 11
    currentYear.value--
  } else currentMonth.value--
}

const nextMonth = () => {
  if(currentMonth.value == 11){
    currentMonth.value = 0
    currentYear.value++
  } else currentMonth.value++
}

const isToday = (date) => date ? new Date(date).toDateString() == today.toDateString() : false
const isSelected = (date) => date? new Date(date).toDateString() == currentDay.value.toDateString(): false
const selectDate = (date) => {
  currentDay.value = new Date(date);
  emit('update:modelValue', currentDay.value.toLocaleDateString('sv-SE'));
  emit('date-selected', currentDay.value);
};
watch(
    () => props.startDate, 
    (newVal) => {
  if(newVal){
    const date = new Date(newVal)
    currentDay = date
    currentMonth.value = date.getMonth()
    currentYear.value = date.getFullYear()   
      }
})
</script>

<template>
  <div class="calendar">    
    <div class="header">
      <button @click="prevMonth"> ◀ </button>
      <span>{{ months[currentMonth] }} {{ currentYear }}</span>
      <button @click="nextMonth"> ▶ </button>
    </div>
    
    <div class="week">
      <div v-for="day in week" :key="day">{{ day }}</div>
    </div>


    <div class="days">
      <div 
        v-for="(day, index) in daysInMonth" 
        :key="index"
        :class="{
          day: true,
          empty: !day.date,
          today: day.date && isToday(day.date),
          selected: day.date &&isSelected(day.date)
        }"       
        @click="day.date && selectDate(day.date)">                 
        {{ day.day }}
      </div>
    </div>
 
    <div class="lang">
      <label>Язык: </label>
      <select v-model="lang">
        <option value="ru">Русский</option>
        <option value="en">English</option>
      </select>
    </div>
  </div>
</template>

<style scoped>
.calendar {
  width: 340px;
  border: 2px solid black;
  padding: 10px;  
  background: white;  
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  font-weight: bold;
}

.week, .days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  text-align: center;
}

.week {
  font-weight: bold;
  padding: 5px 0;  
}

.day {
  padding: 10px 0;    
}

.day.empty {
  border: none;   
}

.day.today {
  border: 4px solid red; 
  border-radius: 50%;
}

.day.selected {
  background-color: #ffc7c0;
  border-radius: 50%;
}

.lang {
  margin-top: 10px;
  text-align: center;
}
</style>
