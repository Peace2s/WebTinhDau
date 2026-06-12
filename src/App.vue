<template>
  <div style="min-height: 100vh; background: var(--background);">
    <Navbar :cartCount="cartCount" @cart-click="cartOpen = true" />
    <router-view 
      :cartItems="cartItems"
      @add-to-cart="handleAddToCart"
      @remove="handleRemove"
      @update-qty="handleUpdateQty"
    />
    <Footer />

    <Cart
      v-if="cartOpen"
      :items="cartItems"
      @close="cartOpen = false"
      @remove="handleRemove"
      @update-qty="handleUpdateQty"
    />
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'
import Cart from './components/Cart.vue'
import type { Product } from './components/ProductCard.vue'
import type { CartItem } from './components/Cart.vue'

const cartOpen = ref(false)
const cartItems = ref<CartItem[]>([])

const handleAddToCart = (product: Product) => {
  const existing = cartItems.value.find((i) => i.id === product.id)
  if (existing) {
    existing.quantity++
  } else {
    cartItems.value.push({ ...product, quantity: 1 })
  }
  cartOpen.value = true
}

const handleRemove = (id: number) => {
  cartItems.value = cartItems.value.filter((i) => i.id !== id)
}

const handleUpdateQty = (id: number, qty: number) => {
  if (qty <= 0) {
    handleRemove(id)
  } else {
    const item = cartItems.value.find((i) => i.id === id)
    if (item) {
      item.quantity = qty
    }
  }
}

const cartCount = computed(() => {
  return cartItems.value.reduce((s, i) => s + i.quantity, 0)
})
</script>
