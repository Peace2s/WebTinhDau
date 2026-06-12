<template>
  <nav class="fixed top-0 left-0 right-0 z-50 border-b border-border" style="background: rgba(26,35,24,0.92); backdrop-filter: blur(12px);">
    <div class="max-w-7xl mx-auto px-6 h-16 flex items-center justify-between">
      <!-- Logo -->
      <router-link to="/" class="flex items-center gap-2 hover:opacity-90 transition-opacity">
        <el-icon :size="20" style="color: var(--primary)"><i-lucide-leaf /></el-icon>
        <span style="font-family: 'Playfair Display', serif; color: var(--primary); letter-spacing: 0.08em;" class="text-lg">
          AURA<span style="color: var(--foreground)">ESSENCE</span>
        </span>
      </router-link>

      <!-- Desktop links -->
      <div class="hidden md:flex items-center gap-8">
        <a v-for="link in links" :key="link" href="#" class="text-sm tracking-wide transition-all duration-200 nav-link">
          {{ link }}
        </a>
      </div>

      <!-- Cart -->
      <div class="flex items-center gap-4">
        <button @click="$emit('cart-click')" class="relative p-2 rounded-full transition-all cart-btn">
          <el-icon :size="20"><i-lucide-shopping-cart /></el-icon>
          <span v-if="cartCount > 0" class="absolute -top-1 -right-1 w-5 h-5 rounded-full flex items-center justify-center text-xs" style="background: var(--primary); color: var(--primary-foreground);">
            {{ cartCount }}
          </span>
        </button>

        <button class="md:hidden p-2" style="color: var(--foreground)" @click="menuOpen = !menuOpen">
          <el-icon :size="20">
            <i-lucide-x v-if="menuOpen" />
            <i-lucide-menu v-else />
          </el-icon>
        </button>
      </div>
    </div>

    <!-- Mobile menu -->
    <div v-if="menuOpen" class="md:hidden border-t border-border px-6 py-4 flex flex-col gap-4" style="background: rgba(26,35,24,0.97);">
      <a v-for="link in links" :key="link" href="#" class="text-sm tracking-wide py-1 text-muted-foreground hover:text-primary transition-colors" @click="menuOpen = false">
        {{ link }}
      </a>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { Leaf as ILucideLeaf, ShoppingCart as ILucideShoppingCart, Menu as ILucideMenu, X as ILucideX } from 'lucide-vue-next'

defineProps<{
  cartCount: number
}>()

defineEmits<{
  (e: 'cart-click'): void
}>()

const menuOpen = ref(false)
const links = ["Sản Phẩm", "Bộ Sưu Tập", "Về Chúng Tôi", "Blog"]
</script>

<style scoped>
.nav-link {
  color: var(--muted-foreground);
}
.nav-link:hover {
  color: var(--primary);
}
.cart-btn {
  color: var(--foreground);
}
.cart-btn:hover {
  color: var(--primary);
}
</style>
