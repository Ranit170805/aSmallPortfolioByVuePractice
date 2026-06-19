<template>
  <div>
    <h1>Project Detail</h1>

    <h2>{{ project.title }}</h2>
    <p>{{ project.description }}</p>
  </div>
</template>

<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()

const projects = [
  {
    id: 1,
    title: 'POS System',
    description: 'Point of Sale Project'
  },
  {
    id: 2,
    title: 'Finance Tracker',
    description: 'Track income and expenses'
  },
  {
    id: 3,
    title: 'E-Commerce Website',
    description: 'Online Shopping Website'
  }
]

const project = projects.find(
  p => p.id == route.params.id
)
</script>