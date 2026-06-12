<template>
  <main>
    <Hero />
    <Benefits />
    <Products @add-to-cart="(p) => $emit('add-to-cart', p)" />
    <Testimonials />
    <Newsletter />
  </main>
</template>

<script setup lang="ts">
import Hero from '../components/Hero.vue'
import Benefits from '../components/Benefits.vue'
import Products from '../components/Products.vue'
import Testimonials from '../components/Testimonials.vue'
import Newsletter from '../components/Newsletter.vue'
import type { Product } from '../components/ProductCard.vue'

defineEmits<{
  (e: 'add-to-cart', product: Product): void
}>()
</script>
