<script setup>
import { ref } from 'vue'
import lessonData from './data/lessons.js'

const lessons = ref(lessonData)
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

        <button class="cart-button" disabled>
          <i class="fa-solid fa-bag-shopping" aria-hidden="true"></i>
          Cart (0)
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

        
<div class="results-info">
  {{ lessons.length }} lessons available
</div>

<div class="lesson-grid">

  <article
    v-for="lesson in lessons"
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
        :disabled="lesson.space === 0"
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
