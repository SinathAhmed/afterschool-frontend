<script setup>
import { ref, computed } from 'vue'
import lessonData from './data/lessons.js'

const lessons = ref(lessonData.map(lesson => ({ ...lesson })))

const sortBy = ref('topic')
const sortOrder = ref('asc')

const sortedLessons = computed(() => {
  return [...lessons.value].sort((a, b) => {
    const first = a[sortBy.value]
    const second = b[sortBy.value]

    let comparison

    if (typeof first === 'string') {
      comparison = first.localeCompare(second)
    } else {
      comparison = first - second
    }

    return sortOrder.value === 'asc'
      ? comparison
      : -comparison
  })
})


const cart = ref([])

const cartCount = computed(() => {
  return cart.value.reduce((total, item) => {
    return total + item.quantity
  }, 0)
})

function addToCart(lesson) {
  if (lesson.space <= 0) {
    return
  }

  const existingItem = cart.value.find(
    item => item.lessonId === lesson.id
  )

  if (existingItem) {
    existingItem.quantity++
  } else {
    cart.value.push({
      lessonId: lesson.id,
      topic: lesson.topic,
      location: lesson.location,
      price: lesson.price,
      quantity: 1,
      icon: lesson.icon
    })
  }

  lesson.space--
}

</script>


<template>
  <div class="app">

    <!-- Navigation -->
    <header class="header">
      <div class="container navbar">

        <a href="#" class="logo">
          <i class="fa-solid fa-graduation-cap" aria-hidden="true"></i>
          AfterSchool<span>.</span>
        </a>

        
      <button
        class="cart-button"
        :disabled="cartCount === 0"
      >
        <i class="fa-solid fa-bag-shopping" aria-hidden="true"></i>
        Cart ({{ cartCount }})
      </button>


      </div>
    </header>

    <main class="container">

      <!-- Hero Section -->
      <section class="hero">
        <p class="eyebrow">LEARN. EXPLORE. GROW.</p>

        <h1>Learning beyond<br>the classroom.</h1>

        <p class="hero-description">
          Discover after-school activities designed to inspire
          curiosity, develop new skills and unlock potential.
        </p>

        <a href="#lessons" class="hero-button">
          Explore Lessons
          <i class="fa-solid fa-arrow-down" aria-hidden="true"></i>
        </a>
      </section>

      <!-- Lessons Section -->
      <section id="lessons" class="lessons-section">

        <div class="section-heading">
          <div>
            <p class="eyebrow">FIND YOUR NEXT ADVENTURE</p>
            <h2>Explore Lessons</h2>
            <p>Find the perfect activity for your interests.</p>
          </div>
        </div>


<div class="filter-bar">

  <div class="filter-group">
    <label for="sort-by">
      <i class="fa-solid fa-arrow-down-wide-short"></i>
      Sort by
    </label>

    <select id="sort-by" v-model="sortBy">
      <option value="topic">Subject</option>
      <option value="location">Location</option>
      <option value="price">Price</option>
      <option value="space">Availability</option>
    </select>
  </div>

  <div class="filter-group">
    <label for="sort-order">Order</label>

    <select id="sort-order" v-model="sortOrder">
      <option value="asc">Ascending</option>
      <option value="desc">Descending</option>
    </select>
  </div>

</div>

        
<div class="results-info">
  {{ lessons.length }} lessons available
</div>

<div class="lesson-grid">

  <article
    v-for="lesson in sortedLessons"
    :key="lesson.id"
    class="lesson-card"
  >

    <div class="lesson-icon">
      <i
        :class="['fa-solid', lesson.icon]"
        aria-hidden="true"
      ></i>
    </div>

    <div class="lesson-content">

      <h3>{{ lesson.topic }}</h3>

      <p class="lesson-location">
        <i class="fa-solid fa-location-dot" aria-hidden="true"></i>
        {{ lesson.location }}
      </p>

      <div class="lesson-details">
        <span class="lesson-price">
          £{{ lesson.price }}
        </span>

        <span class="lesson-space">
          {{ lesson.space }} spaces left
        </span>
      </div>

      <button
          class="add-to-cart"
          v-on:click="addToCart(lesson)"
          :disabled="lesson.space <= 0"
      >
        <i class="fa-solid fa-plus" aria-hidden="true"></i>
        Add to Cart
      </button>

    </div>

  </article>

</div>


      </section>

    </main>

    <!-- Footer -->
    <footer class="footer">
      <div class="container footer-content">
        <a href="#" class="logo">AfterSchool.</a>
        <p>© 2026 AfterSchool Hub. All rights reserved.</p>
      </div>
    </footer>

  </div>
</template>
