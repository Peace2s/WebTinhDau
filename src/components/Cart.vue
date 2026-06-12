<template>
  <!-- Backdrop -->
  <div
    class="fixed inset-0 z-50"
    style="background: rgba(0,0,0,0.6); backdrop-filter: blur(4px);"
    @click="$emit('close')"
  ></div>

  <!-- Panel -->
  <div
    class="fixed right-0 top-0 h-full w-full max-w-md z-50 flex flex-col"
    style="background: var(--card); border-left: 1px solid var(--border);"
  >
    <!-- Header -->
    <div class="flex items-center justify-between px-6 py-5 border-b border-border">
      <div class="flex items-center gap-2">
        <el-icon :size="18" style="color: var(--primary)"><i-lucide-shopping-bag /></el-icon>
        <h2 style="color: var(--foreground); font-size: 1.1rem;">
          Giỏ Hàng
        </h2>
        <span
          class="text-xs px-2 py-0.5 rounded-full"
          style="background: var(--primary); color: var(--primary-foreground);"
        >
          {{ totalItems }}
        </span>
      </div>
      <button @click="$emit('close')" class="close-btn" style="color: var(--muted-foreground);">
        <el-icon :size="20"><i-lucide-x /></el-icon>
      </button>
    </div>

    <!-- Items -->
    <div class="flex-1 overflow-y-auto px-6 py-4 flex flex-col gap-4">
      <div v-if="items.length === 0" class="flex-1 flex flex-col items-center justify-center gap-4 text-center py-20">
        <el-icon :size="48" style="color: var(--muted-foreground); opacity: 0.4;"><i-lucide-shopping-bag /></el-icon>
        <p style="color: var(--muted-foreground);">
          Giỏ hàng trống
        </p>
      </div>
      
      <div
        v-for="item in items"
        :key="item.id"
        class="flex gap-4 p-4 rounded-xl"
        style="background: var(--secondary); border: 1px solid var(--border);"
      >
        <div class="w-16 h-16 rounded-lg overflow-hidden flex-shrink-0">
          <img :src="item.image" :alt="item.name" class="w-full h-full object-cover" />
        </div>
        <div class="flex-1 min-w-0">
          <p style="color: var(--foreground); font-size: 0.9rem;" class="truncate">
            {{ item.name }}
          </p>
          <p class="text-xs mt-0.5" style="color: var(--primary);">
            {{ item.price.toLocaleString("vi-VN") }} ₫
          </p>

          <div class="flex items-center gap-2 mt-2">
            <button
              @click="$emit('update-qty', item.id, item.quantity - 1)"
              class="w-6 h-6 rounded-full flex items-center justify-center text-sm transition-all qty-btn"
              style="background: var(--muted); color: var(--foreground);"
            >
              −
            </button>
            <span class="text-sm w-4 text-center" style="color: var(--foreground);">
              {{ item.quantity }}
            </span>
            <button
              @click="$emit('update-qty', item.id, item.quantity + 1)"
              class="w-6 h-6 rounded-full flex items-center justify-center text-sm transition-all qty-btn"
              style="background: var(--muted); color: var(--foreground);"
            >
              +
            </button>
          </div>
        </div>
        <button
          @click="$emit('remove', item.id)"
          class="self-start p-1 transition-all remove-btn"
          style="color: var(--muted-foreground);"
        >
          <el-icon :size="14"><ILucideTrash2 /></el-icon>
        </button>
      </div>
    </div>

    <!-- Footer -->
    <div v-if="items.length > 0" class="px-6 py-5 border-t border-border">
      <div class="flex justify-between mb-4">
        <span style="color: var(--muted-foreground); font-size: 0.9rem;">
          Tổng cộng
        </span>
        <span style="color: var(--primary); font-size: 1.2rem; font-weight: 600;">
          {{ totalPrice.toLocaleString("vi-VN") }} ₫
        </span>
      </div>
      <router-link to="/checkout" @click="$emit('close')" class="w-full flex justify-center py-3.5 rounded-full text-sm tracking-widest font-medium transition-all duration-200 checkout-btn" style="background: var(--primary); color: var(--primary-foreground);">
        Tiến Hành Thanh Toán
      </router-link>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { X as ILucideX, Trash2 as ILucideTrash2, ShoppingBag as ILucideShoppingBag } from 'lucide-vue-next'
import type { Product } from './ProductCard.vue'

export interface CartItem extends Product {
  quantity: number;
}

const props = defineProps<{
  items: CartItem[]
}>()

defineEmits<{
  (e: 'close'): void
  (e: 'remove', id: number): void
  (e: 'update-qty', id: number, qty: number): void
}>()

const totalItems = computed(() => {
  return props.items.reduce((s, i) => s + i.quantity, 0)
})

const totalPrice = computed(() => {
  return props.items.reduce((sum, item) => sum + item.price * item.quantity, 0)
})
</script>

<style scoped>
.close-btn:hover {
  color: var(--foreground) !important;
}
.remove-btn:hover {
  color: #c0392b !important;
}
.checkout-btn:hover {
  opacity: 0.85;
}
.qty-btn:hover {
  opacity: 0.8;
}
</style>
