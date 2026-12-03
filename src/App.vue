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

  orderMessage.value = ''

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


// Controls which page is displayed
const showCart = ref(false)

// Calculate total order price
const cartTotal = computed(() => {
  return cart.value.reduce((total, item) => {
    return total + item.price * item.quantity
  }, 0)
})

// Switch between the lessons and cart pages
function toggleCart() {
  if (cartCount.value > 0) {
    showCart.value = !showCart.value
    window.scrollTo(0, 0)
  }
}

// Remove one booked space from the cart
function removeFromCart(item) {
  const lesson = lessons.value.find(
    lesson => lesson.id === item.lessonId
  )

  if (lesson) {
    lesson.space++
  }

  item.quantity--

  if (item.quantity === 0) {
    cart.value = cart.value.filter(
      cartItem => cartItem.lessonId !== item.lessonId
    )
  }

  if (cart.value.length === 0) {
    showCart.value = false
    window.scrollTo(0, 0)
  }
}


// Checkout form state
const customerName = ref('')
const customerPhone = ref('')
const orderMessage = ref('')

// Validate name: letters only
const validName = computed(() => {
  return /^[A-Za-z]+$/.test(customerName.value)
})

// Validate phone: numbers only
const validPhone = computed(() => {
  return /^[0-9]+$/.test(customerPhone.value)
})

// Enable checkout only when the form is valid
const canCheckout = computed(() => {
  return (
    validName.value &&
    validPhone.value &&
    cartCount.value > 0
  )
})

// Submit the order
function checkout() {
  if (!canCheckout.value) {
    return
  }

  const order = {
    name: customerName.value,
    phone: customerPhone.value,
    lessons: cart.value.map(item => ({
      lessonId: item.lessonId,
      quantity: item.quantity
    })),
    total: cartTotal.value
  }

  console.log('Local order preview:', order)

  orderMessage.value =
    `Thank you, ${customerName.value}! Your order has been submitted in this local preview.`

  cart.value = []
  customerName.value = ''
  customerPhone.value = ''
  showCart.value = false

  window.scrollTo(0, 0)
}

</script>


<template>
  <div class="app">

    <!-- Navigation -->
    <header class="header">
      <div class="container navbar">

        <a href="#" class="logo" v-on:click="showCart = false">
          <i class="fa-solid fa-graduation-cap" aria-hidden="true"></i>
          AfterSchool<span>.</span>
        </a>

        

    <button
      class="cart-button"
      v-on:click="toggleCart"
      :disabled="cartCount === 0"
    >
      <i
        :class="[
          'fa-solid',
          showCart ? 'fa-arrow-left' : 'fa-bag-shopping'
        ]"
        aria-hidden="true"
      ></i>

      {{ showCart ? 'Back to Lessons' : `Cart (${cartCount})` }}
    </button>



      </div>
    </header>

    <main class="container">


<div
  v-if="orderMessage"
  class="order-confirmation"
  role="status"
>
  <i class="fa-solid fa-circle-check"></i>

  <p>{{ orderMessage }}</p>

  <button
    type="button"
    class="close-message"
    v-on:click="orderMessage = ''"
    aria-label="Dismiss confirmation"
  >
    <i class="fa-solid fa-xmark"></i>
  </button>
</div>


      <!-- Hero Section -->
      <section v-if="!showCart" class="hero">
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
      <section v-if="!showCart" id="lessons" class="lessons-section">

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

      
<!-- Shopping Cart Page -->
<section v-if="showCart" class="cart-page">

  <p class="eyebrow">YOUR SELECTED ACTIVITIES</p>
  <h1>Shopping Cart.</h1>

  <p class="cart-description">
    Review your selected lessons before placing your order.
  </p>

  <div class="cart-layout">

    <div class="cart-items">

      <article
        v-for="item in cart"
        :key="item.lessonId"
        class="cart-item"
      >

        <div class="cart-item-icon">
          <i
            :class="['fa-solid', item.icon]"
            aria-hidden="true"
          ></i>
        </div>

        <div class="cart-item-info">

          <h3>{{ item.topic }}</h3>

          <p>
            <i class="fa-solid fa-location-dot"></i>
            {{ item.location }}
          </p>

          <p>
            {{ item.quantity }}
            {{ item.quantity === 1 ? 'space' : 'spaces' }}
            × £{{ item.price }}
          </p>

          <button
            class="remove-button"
            v-on:click="removeFromCart(item)"
          >
            <i class="fa-solid fa-minus"></i>
            Remove one space
          </button>

        </div>

        <strong class="cart-item-price">
          £{{ item.price * item.quantity }}
        </strong>

      </article>

    </div>

    <aside class="order-summary">

      <h2>Order Summary</h2>

      <div class="summary-row">
        <span>Total spaces</span>
        <strong>{{ cartCount }}</strong>
      </div>

      <div class="summary-row summary-total">
        <span>Total price</span>
        <strong>£{{ cartTotal }}</strong>
      </div>


<form
  class="checkout-form"
  v-on:submit.prevent="checkout"
>

  <h3>Checkout Details</h3>

  <div class="form-group">

    <label for="customer-name">Name</label>

    <input
      id="customer-name"
      type="text"
      v-model="customerName"
      placeholder="Enter your name"
      autocomplete="given-name"
      required
    />

    <p
      v-if="customerName && !validName"
      class="validation-message"
      role="alert"
    >
      <i class="fa-solid fa-circle-exclamation"></i>
      Name must contain letters only.
    </p>

  </div>

  <div class="form-group">

    <label for="customer-phone">Phone Number</label>

    <input
      id="customer-phone"
      type="tel"
      inputmode="numeric"
      v-model="customerPhone"
      placeholder="Enter your phone number"
      autocomplete="tel"
      required
    />

    <p
      v-if="customerPhone && !validPhone"
      class="validation-message"
      role="alert"
    >
      <i class="fa-solid fa-circle-exclamation"></i>
      Phone number must contain numbers only.
    </p>

  </div>

  <button
    type="submit"
    class="checkout-button"
    :disabled="!canCheckout"
  >
    <i class="fa-solid fa-lock"></i>
    Checkout
  </button>

</form>

    </aside>

  </div>

</section>


    </main>

    <!-- Footer -->
    <footer class="footer">
      <div class="container footer-content">
        <a href="#" class="logo" v-on:click="showCart = false">AfterSchool.</a>
        <p>© 2026 AfterSchool Hub. All rights reserved.</p>
      </div>
    </footer>

  </div>
</template>
