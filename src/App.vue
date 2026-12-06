<script setup>
import { ref, computed, onMounted, watch } from 'vue'

const API_URL = import.meta.env.VITE_API_URL

const lessons = ref([])
const cart = ref([])
const sortBy = ref('topic')
const sortOrder = ref('asc')
const showCart = ref(false)

const searchText = ref('')
const teachers = ref([])
const selectedTeacher = ref('')
const matchingLessonIds = ref(null)
const filterLoading = ref(false)
const filterError = ref('')
const teacherError = ref('')
const teachersLoading = ref(true)

let filterRequest = 0

const customerName = ref('')
const customerPhone = ref('')
const orderMessage = ref('')
const loadError = ref('')
const checkoutError = ref('')

const loading = ref(true)
const submitting = ref(false)
const pendingUpdates = ref(null)
const orderUncertain = ref(false)

const checkoutLocked = computed(() => {
  return submitting.value ||
    pendingUpdates.value !== null ||
    orderUncertain.value
})

async function readResponse(response) {
  const data = await response.json().catch(() => ({}))

  if (!response.ok) {
    const error = new Error(
      data.message || data.error || 'Request failed.'
    )

    error.status = response.status
    throw error
  }

  return data
}

async function getLessons() {
  const response = await fetch(`${API_URL}/lessons`)
  return readResponse(response)
}

async function loadLessons() {
  loading.value = true
  loadError.value = ''

  try {
    lessons.value = await getLessons()
  } catch (error) {
    loadError.value = 'Unable to load lessons. Please try again.'
    console.error(error)
  } finally {
    loading.value = false
  }
}

const filterQuery = computed(() => {
  const params = new URLSearchParams()

  if (searchText.value.trim()) {
    params.set('search', searchText.value.trim())

    params.set('cart', JSON.stringify(
      cart.value.map(item => ({
        lessonId: item.lessonId,
        quantity: item.quantity
      }))
    ))
  }

  if (selectedTeacher.value !== '') {
    params.set('teacherId', selectedTeacher.value)
  }

  return params.toString()
})

async function applyFilters() {
  const request = ++filterRequest
  filterError.value = ''

  if (loading.value || loadError.value || !filterQuery.value) {
    matchingLessonIds.value = null
    filterLoading.value = false
    return
  }

  filterLoading.value = true

  try {
    const response = await fetch(
      `${API_URL}/lessons?${filterQuery.value}`
    )

    const results = await readResponse(response)

    if (request === filterRequest) {
      matchingLessonIds.value = results.map(lesson => lesson.id)
    }
  } catch (error) {
    if (request === filterRequest) {
      matchingLessonIds.value = []
      filterError.value = 'Unable to filter lessons. Please try again.'
    }

    console.error(error)
  } finally {
    if (request === filterRequest) {
      filterLoading.value = false
    }
  }
}

async function loadTeachers() {
  teachersLoading.value = true
  teacherError.value = ''

  try {
    const response = await fetch(`${API_URL}/teachers`)
    teachers.value = await readResponse(response)
  } catch (error) {
    teacherError.value = 'Unable to load teachers.'
    console.error(error)
  } finally {
    teachersLoading.value = false
  }
}

watch([filterQuery, loading], () => {
  applyFilters()
})

onMounted(() => {
  loadLessons()
  loadTeachers()
})

async function saveOrder(order) {
  const response = await fetch(`${API_URL}/orders`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(order)
  })

  return readResponse(response)
}

async function updateLessonSpace(id, space) {
  const response = await fetch(`${API_URL}/lessons/${id}`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ space })
  })

  return readResponse(response)
}

const sortedLessons = computed(() => {
  if (loading.value || loadError.value ||
      filterLoading.value || filterError.value) {
    return []
  }

  return lessons.value.filter(lesson =>
    matchingLessonIds.value === null ||
    matchingLessonIds.value.includes(lesson.id)
  ).sort((a, b) => {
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

const cartCount = computed(() => {
  return cart.value.reduce((total, item) => {
    return total + item.quantity
  }, 0)
})

const cartTotal = computed(() => {
  return cart.value.reduce((total, item) => {
    return total + item.price * item.quantity
  }, 0)
})

function addToCart(lesson) {
  if (lesson.space <= 0 || checkoutLocked.value || loading.value) {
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

function toggleCart() {
  if (cartCount.value > 0 && !checkoutLocked.value) {
    showCart.value = !showCart.value
    window.scrollTo(0, 0)
  }
}

function removeFromCart(item) {
  if (checkoutLocked.value) {
    return
  }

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

const validName = computed(() => {
  return /^[A-Za-z]+$/.test(customerName.value)
})

const validPhone = computed(() => {
  return /^[0-9]+$/.test(customerPhone.value)
})

const canCheckout = computed(() => {
  return validName.value &&
    validPhone.value &&
    cartCount.value > 0 &&
    !submitting.value &&
    !orderUncertain.value
})

async function checkout() {
  if (!canCheckout.value) {
    return
  }

  submitting.value = true
  checkoutError.value = ''

  try {
    if (pendingUpdates.value === null) {
      const latestLessons = await getLessons()

      const updates = cart.value.map(item => {
        const lesson = latestLessons.find(
          lesson => lesson.id === item.lessonId
        )

        if (!lesson || lesson.space < item.quantity) {
          throw new Error(
            `Not enough spaces for ${item.topic}.`
          )
        }

        if (lesson.price !== item.price) {
          throw new Error(
            'Lesson price has changed. Please refresh and try again.'
          )
        }

        return {
          id: lesson.id,
          space: lesson.space - item.quantity
        }
      })

      const order = {
        name: customerName.value,
        phone: customerPhone.value,
        lessons: cart.value.map(item => ({
          lessonId: item.lessonId,
          quantity: item.quantity
        })),
        total: cartTotal.value
      }

      orderUncertain.value = true

      try {
        await saveOrder(order)
      } catch (error) {
        if ([400, 404, 409, 422].includes(error.status)) {
          orderUncertain.value = false
        }

        throw error
      }

      pendingUpdates.value = updates
      orderUncertain.value = false

      lessons.value = latestLessons.map(lesson => {
        const update = updates.find(
          item => item.id === lesson.id
        )

        return {
          ...lesson,
          space: update ? update.space : lesson.space
        }
      })
    }

    while (pendingUpdates.value.length > 0) {
      const update = pendingUpdates.value[0]

      await updateLessonSpace(update.id, update.space)

      pendingUpdates.value.shift()
    }

    pendingUpdates.value = null

    orderMessage.value =
      `Thank you, ${customerName.value}! Your order has been submitted successfully.`

    cart.value = []
    customerName.value = ''
    customerPhone.value = ''
    showCart.value = false

    window.scrollTo(0, 0)

    await loadLessons()
  } catch (error) {
    if (orderUncertain.value) {
      checkoutError.value =
        'Order status could not be confirmed. Please verify before submitting again.'
    } else if (pendingUpdates.value !== null) {
      checkoutError.value =
        'Order saved, but availability update failed. Please retry the update.'
    } else {
      checkoutError.value =
        error.message || 'Checkout failed. Please try again.'
    }

    console.error(error)
  } finally {
    submitting.value = false
  }
}
</script>



<template>
  <div class="app">

    
    <header class="header">
      <div class="container navbar">

        <a href="#" class="logo" v-on:click.prevent="!checkoutLocked && (showCart = false)">
          <i class="fa-solid fa-graduation-cap" aria-hidden="true"></i>
          AfterSchool<span>.</span>
        </a>

        

    <button
      class="cart-button"
      v-on:click="toggleCart"
      :disabled="cartCount === 0 || checkoutLocked"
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

      
      <section v-if="!showCart" id="lessons" class="lessons-section">

        <div class="section-heading">
          <div>
            <p class="eyebrow">FIND YOUR NEXT ADVENTURE</p>
            <h2>Explore Lessons</h2>
            <p>Find the perfect activity for your interests.</p>
          </div>
        </div>


<div class="filters">
<div class="filter-group">
  <label for="lesson-search">
    <i class="fa-solid fa-magnifying-glass"></i>
    Search
  </label>

  <input
    id="lesson-search"
    type="search"
    v-model="searchText"
    placeholder="Search lessons..."
  />
</div>

<div class="filter-group">
  <label for="teacher-select">
    <i class="fa-solid fa-chalkboard-user"></i>
    Teacher
  </label>

  <select
    id="teacher-select"
    v-model="selectedTeacher"
    :disabled="teachersLoading || !!teacherError"
  >
    <option value="">
      {{ teachersLoading ? 'Loading teachers...' : 'All Teachers' }}
    </option>

    <option
      v-for="teacher in teachers"
      :key="teacher.id"
      :value="teacher.id"
    >
      {{ teacher.firstName }} {{ teacher.lastName }}
    </option>
  </select>
</div>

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

        
<div class="results-info" role="status">
  {{
    loading
      ? 'Loading lessons...'
      : loadError
        ? loadError
        : filterLoading
          ? 'Searching lessons...'
          : filterError
            ? filterError
            : `${sortedLessons.length} lessons available`
  }}
</div>

<button
  v-if="filterError"
  type="button"
  class="hero-button"
  v-on:click="applyFilters"
>
  Retry Search
</button>

<p v-if="teacherError" class="results-info">
  {{ teacherError }}

  <button
    type="button"
    class="cart-button"
    v-on:click="loadTeachers"
  >
    Retry
  </button>
</p>

<button
  v-if="loadError && !loading && cartCount === 0"
  type="button"
  class="hero-button"
  v-on:click="loadLessons"
>
  Try Again
</button>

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
          :disabled="lesson.space <= 0 || checkoutLocked || loading"
      >
        <i class="fa-solid fa-plus" aria-hidden="true"></i>
        Add to Cart
      </button>

    </div>

  </article>

</div>


      </section>

      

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
            :disabled="checkoutLocked"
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
      :disabled="checkoutLocked"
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
      :disabled="checkoutLocked"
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

<p
  v-if="checkoutError"
  class="validation-message"
  role="alert"
>
  <i class="fa-solid fa-circle-exclamation"></i>
  {{ checkoutError }}
</p>

<button
  type="submit"
  class="checkout-button"
  :disabled="!canCheckout"
>
  <i class="fa-solid fa-lock"></i>
  {{
    submitting
      ? 'Processing...'
      : pendingUpdates !== null
        ? 'Retry Update'
        : 'Checkout'
  }}
</button>

</form>

    </aside>

  </div>

</section>


    </main>

    
    <footer class="footer">
      <div class="container footer-content">
        <a href="#" class="logo" v-on:click.prevent="!checkoutLocked && (showCart = false)">AfterSchool.</a>
        <p>© 2026 AfterSchool Hub. All rights reserved.</p>
      </div>
    </footer>

  </div>
</template>
