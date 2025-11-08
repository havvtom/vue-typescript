<template>
  <div class="app">
    <header>
      <div class="order">
        <button @click="handleClick('title')" >Order by title</button>
        <button @click="handleClick('location')" >Order by location</button>
        <button @click="handleClick('salary')" >Order by salary</button>
      </div>
    </header>
    
    <JobListings  :jobs="jobs"  :order="order" />
  </div>
</template>

<script lang="ts">
import { defineComponent, ref } from 'vue';
import Job from './types/Job';
import OrderTerm from './types/OrderTerm';
import JobListings from './components/JobListings.vue'

export default defineComponent({
  name: 'App',
  components: { JobListings },
  setup() {
    
    
    const jobs = ref<Job[]>([
      { title: 'Junior Software Developer', location: 'Joburg', salary: 31200, id: '1' },
      { title: 'Junior Software Tester', location: 'Cape Town', salary: 31200, id: '2' },
      { title: 'Software Developer', location: 'Durban', salary: 50000, id: '3' },
      { title: 'Software Tester', location: 'Pretoria', salary: 50000, id: '4' },
      { title: 'Database Administrator', location: 'Bloemfontein', salary: 80000, id: '4' }
    ])

    const order = ref<OrderTerm>('title')

    const handleClick = ( term: OrderTerm ) => {
      order.value = term
    }

    return { jobs, handleClick, order }

  }

})
  
</script>

<style>
  header {
    text-align: center;
  }
  header .order {
    margin-top: 20px;
  }
  button {
    margin: 0 10px;
    color: #1195c9;
    border: 3px solid #1195c9;
    background: #d5f0ff;
    padding: 8px 16px;
    border-radius: 4px;
    cursor: pointer;
    font-weight: bold;
  }
</style>
