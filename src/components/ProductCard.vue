<template>
  <div class="group relative rounded-2xl overflow-hidden flex flex-col transition-all duration-300 product-card" style="background: var(--card); border: 1px solid var(--border);">
    <!-- Image -->
    <div class="relative overflow-hidden" style="height: 240px; background: var(--secondary);">
      <img
        :src="product.image"
        :alt="product.name"
        class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
      />
      <div class="absolute inset-0" style="background: linear-gradient(to top, rgba(26,35,24,0.5) 0%, transparent 50%);"></div>

      <span
        v-if="product.tag"
        class="absolute top-3 left-3 text-xs px-3 py-1 rounded-full tracking-wider font-medium"
        style="background: var(--primary); color: var(--primary-foreground);"
      >
        {{ product.tag }}
      </span>
      <span
        v-if="discount"
        class="absolute top-3 right-3 text-xs px-2 py-1 rounded-full"
        style="background: rgba(192,57,43,0.85); color: #fff;"
      >
        -{{ discount }}%
      </span>
    </div>

    <!-- Content -->
    <div class="p-5 flex flex-col flex-1">
      <p class="text-xs tracking-widest uppercase mb-1" style="color: var(--muted-foreground);">
        {{ product.nameEn }}
      </p>
      <h3 style="color: var(--foreground); font-size: 1.1rem; font-weight: 500;">
        {{ product.name }}
      </h3>
      <p class="mt-2 text-sm leading-relaxed flex-1 font-light" style="color: var(--muted-foreground);">
        {{ product.description }}
      </p>

      <!-- Rating -->
      <div class="flex items-center gap-1 mt-3">
        <el-icon v-for="i in 5" :key="i" :size="12" :style="{ color: 'var(--primary)' }">
          <i-lucide-star :fill="i <= Math.floor(product.rating) ? 'var(--primary)' : 'transparent'" />
        </el-icon>
        <span class="text-xs ml-1" style="color: var(--muted-foreground);">
          ({{ product.reviews }})
        </span>
      </div>

      <!-- Price & Cart -->
      <div class="flex items-center justify-between mt-4">
        <div>
          <span style="color: var(--primary); font-size: 1.2rem; font-weight: 600;">
            {{ product.price.toLocaleString("vi-VN") }} ₫
          </span>
          <span v-if="product.originalPrice" class="ml-2 text-xs line-through" style="color: var(--muted-foreground);">
            {{ product.originalPrice.toLocaleString("vi-VN") }} ₫
          </span>
        </div>
        <button
          @click="$emit('add-to-cart', product)"
          class="p-2.5 rounded-full transition-all duration-200 cart-btn"
          style="background: var(--primary); color: var(--primary-foreground);"
          title="Thêm vào giỏ"
        >
          <el-icon :size="16"><i-lucide-shopping-cart /></el-icon>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { Star as ILucideStar, ShoppingCart as ILucideShoppingCart } from 'lucide-vue-next'

export interface Product {
  id: number;
  name: string;
  nameEn: string;
  price: number;
  originalPrice?: number;
  image: string;
  rating: number;
  reviews: number;
  tag?: string;
  category?: string;
  description: string;
}

const props = defineProps<{
  product: Product
}>()

defineEmits<{
  (e: 'add-to-cart', product: Product): void
}>()

const discount = computed(() => {
  if (props.product.originalPrice) {
    return Math.round((1 - props.product.price / props.product.originalPrice) * 100)
  }
  return null
})
</script>

<style scoped>
.product-card:hover {
  border-color: rgba(201,169,110,0.4) !important;
  transform: translateY(-4px);
  box-shadow: 0 20px 40px rgba(0,0,0,0.3);
}

.cart-btn:hover {
  opacity: 0.8;
  transform: scale(1.08);
}
</style>
