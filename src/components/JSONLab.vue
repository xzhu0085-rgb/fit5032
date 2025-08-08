<template>
    <section class="card">
      <h2>JSON Data & Vue Directives Lab</h2>
  
      <!-- Activity 1: Arrays -->
      <h3>Working with JSON Arrays</h3>
  
      <!-- A1.1 Iterate (click to highlight) -->
      <div class="block">
        <h4>Iterating through Arrays</h4>
        <ul>
          <li
            v-for="a in authors"
            :key="a.id ?? a.name"
            :class="{ highlight: isSelected(a) }"
            @click="toggleSelect(a)"
            class="clickable"
            title="Click to highlight"
          >
            {{ a.name }} — Born: {{ a.birthYear }}
          </li>
        </ul>
        <p class="hint">Tip: click a name to highlight; click another name to switch.</p>
      </div>
  
      <!-- A1.2 Filter -->
      <div class="block">
        <h4>Authors born after 1850</h4>
        <ul>
          <li v-for="a in authorsAfter1850" :key="a.id ?? a.name">
            {{ a.name }} ({{ a.birthYear }})
          </li>
        </ul>
      </div>
  
      <!-- A1.3 Map (names only) -->
      <div class="block">
        <h4>Names only</h4>
        <p>{{ authorNames.join(', ') }}</p>
      </div>
  
      <!-- A1.4 Find with input -->
      <div class="block">
        <h4>Find author by name</h4>
        <input v-model="query" placeholder="Type a name e.g. jane/orwell" />
        <p v-if="foundAuthor">Found: {{ foundAuthor.name }}</p>
        <p v-else>No match</p>
      </div>
  
      <hr />
  
      <!-- Activity 2: Objects -->
      <h3>Working with JSON Objects</h3>
  
      <div class="block">
        <h4>Accessing Properties</h4>
        <p>Company: {{ bookstore.company ?? 'N/A' }}</p>
        <p>Total Stores: {{ bookstore.totalStores ?? 'N/A' }}</p>
      </div>
  
      <div class="block">
        <h4>Store Types</h4>
        <ul>
          <li v-for="(count, type) in bookstore.storeTypes" :key="type">
            {{ type }}: {{ count }}
          </li>
        </ul>
      </div>
  
      <!-- Activity 3: v-if / v-else -->
      <div class="block">
        <h3>v-if & v-else</h3>
        <button @click="showDetails = !showDetails">
          {{ showDetails ? 'Hide Details' : 'Show Details' }}
        </button>
        <div v-if="showDetails" class="details">
          <p>Opening Hours: {{ openingHoursText }}</p>
          <p>#1 Seller: {{ bestSellerText }}</p>
        </div>
        <p v-else class="muted">Details are hidden.</p>
      </div>
  
      <!-- Activity 4: filter + count -->
      <div class="block">
        <h3>Filter & Count</h3>
        <label>Born ≥
          <input type="number" v-model.number="minYear" />
        </label>
        <p>Count: {{ authorsBornAfter.length }}</p>
        <ul>
          <li v-for="a in authorsBornAfter" :key="a.id ?? a.name">
            {{ a.name }} ({{ a.birthYear }})
          </li>
        </ul>
      </div>
    </section>
  </template>
  
  <script setup>
  import { ref, computed } from 'vue'
  import authors from '../assets/authors.json'
  import bookstore from '../assets/bookstores.json'
  
  /* --- author highlight state --- */
  const selectedAuthor = ref(null) // will store author object or null
  const isSelected = (a) => selectedAuthor.value && (selectedAuthor.value.name === a.name)
  const toggleSelect = (a) => {
    if (isSelected(a)) selectedAuthor.value = null
    else selectedAuthor.value = a
  }
  
  /* Activity 1 */
  const query = ref('')
  const authorsAfter1850 = computed(() => authors.filter(a => a.birthYear > 1850))
  const authorNames = computed(() => authors.map(a => a.name))
  const foundAuthor = computed(() =>
    authors.find(a => (a.name || '').toLowerCase().includes(query.value.toLowerCase()))
  )
  
  /* Activity 2 & 3 */
  const showDetails = ref(true)
  const minYear = ref(1850)
  const authorsBornAfter = computed(() =>
    authors.filter(a => a.birthYear >= (minYear.value || 0))
  )
  
  const openingHoursText = computed(() => {
    const w = bookstore?.openingHours?.weekdays
    const e = bookstore?.openingHours?.weekends
    if (w?.open && w?.close && e?.open && e?.close) {
      return `Weekdays: ${w.open} - ${w.close}, Weekends: ${e.open} - ${e.close}`
    }
    if (typeof bookstore?.openingHours === 'string') return bookstore.openingHours
    return 'N/A'
  })
  
  const bestSellerText = computed(() => bookstore?.bestSeller || bookstore?.best_seller || 'N/A')
  </script>
  
  <style scoped>
  .card{
    padding:16px;border-radius:12px;background:#fff;
    box-shadow:0 6px 20px rgba(0,0,0,.08);color:#111827
  }
  .block{margin:16px 0}
  h2,h3,h4,p,li{color:#111827;opacity:1}
  input,button{padding:6px 10px;border:1px solid #d1d5db;border-radius:8px}
  button{background:#f3f4f6;cursor:pointer} button:hover{background:#e5e7eb}
  
  .clickable{cursor:pointer;user-select:none}
  .highlight{
    background:#fef3c7;          /* warm yellow */
    border-radius:6px;
    padding:2px 4px;
    box-shadow:0 0 0 2px #fde68a inset;
  }
  .hint{font-size:12px;color:#6b7280;margin-top:6px}
  
  .details{background:#f0fdf4;border:1px solid #bbf7d0;border-radius:8px;padding:8px}
  .muted{opacity:1;color:#6b7280}
  </style>
  