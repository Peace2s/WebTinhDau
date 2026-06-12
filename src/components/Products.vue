<template>
  <section class="py-24 px-6" style="background: var(--background);" id="products">
    <div class="max-w-7xl mx-auto">
      <!-- Header -->
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
        <div>
          <p class="text-xs tracking-[0.3em] uppercase mb-3" style="color: var(--primary);">
            Bộ Sưu Tập
          </p>
          <h2 style="color: var(--foreground); font-size: clamp(2rem, 3.5vw, 2.8rem); font-weight: 500; line-height: 1.2;">
            Tinh Dầu <em style="color: var(--primary); font-style: italic;">Tiêu Biểu</em>
          </h2>
        </div>

        <!-- Category filter -->
        <div class="flex flex-wrap gap-2">
          <button
            v-for="cat in categories"
            :key="cat"
            @click="activeCategory = cat"
            class="px-4 py-2 rounded-full text-xs tracking-wide transition-all duration-200"
            :style="{
              background: activeCategory === cat ? 'var(--primary)' : 'var(--secondary)',
              color: activeCategory === cat ? 'var(--primary-foreground)' : 'var(--muted-foreground)',
              border: '1px solid',
              borderColor: activeCategory === cat ? 'var(--primary)' : 'var(--border)',
            }"
          >
            {{ cat }}
          </button>
        </div>
      </div>

      <!-- Grid -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <ProductCard
          v-for="product in allProducts"
          :key="product.id"
          :product="product"
          @add-to-cart="(p) => $emit('add-to-cart', p)"
        />
      </div>

      <div class="text-center mt-12">
        <router-link to="/products" class="inline-block px-10 py-3 rounded-full text-sm tracking-widest border transition-all duration-300 btn-all">
          Xem Tất Cả Sản Phẩm
        </router-link>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import ProductCard from './ProductCard.vue'
import type { Product } from './ProductCard.vue'

defineEmits<{
  (e: 'add-to-cart', product: Product): void
}>()

const activeCategory = ref("Tất Cả")

const categories = ["Tất Cả", "Thư Giãn", "Kháng Khuẩn", "Cao Cấp", "Mới Về"]

const allProducts: Product[] = [
  {
    id: 1,
    name: "Tinh Dầu Hoa Oải Hương",
    nameEn: "Lavender",
    price: 490000,
    image: "https://images.unsplash.com/photo-1512867957657-38dbae50a35b?w=500&h=480&fit=crop&auto=format",
    rating: 5,
    reviews: 248,
    tag: "Bán Chạy",
    description: "Hương lavender Pháp thuần khiết, giúp thư giãn và cải thiện giấc ngủ sâu.",
  },
  {
    id: 2,
    name: "Tinh Dầu Bạc Hà",
    nameEn: "Peppermint",
    price: 320000,
    originalPrice: 420000,
    image: "https://images.unsplash.com/photo-1671492241117-116140bdc1dd?w=500&h=480&fit=crop&auto=format",
    rating: 4,
    reviews: 183,
    tag: "Giảm Giá",
    description: "Mát lạnh và tỉnh táo, giúp giảm đau đầu và tăng cường sự tập trung.",
  },
  {
    id: 3,
    name: "Tinh Dầu Tràm Trà",
    nameEn: "Tea Tree",
    price: 380000,
    image: "https://images.unsplash.com/photo-1671492241057-e0ad01ceb1c8?w=500&h=480&fit=crop&auto=format",
    rating: 5,
    reviews: 321,
    description: "Kháng khuẩn tự nhiên mạnh mẽ, chăm sóc da và làm sạch không khí.",
  },
  {
    id: 4,
    name: "Tinh Dầu Hoa Hồng",
    nameEn: "Rose",
    price: 890000,
    originalPrice: 1100000,
    image: "https://images.unsplash.com/photo-1693567397897-61ea5c665078?w=500&h=480&fit=crop&auto=format",
    rating: 5,
    reviews: 97,
    tag: "Cao Cấp",
    description: "Tinh chất từ 10.000 cánh hoa hồng Bulgaria, mang lại hương thơm quyến rũ.",
  },
  {
    id: 5,
    name: "Tinh Dầu Chanh Bergamot",
    nameEn: "Bergamot",
    price: 445000,
    image: "https://images.unsplash.com/photo-1777107857475-3a1bcede9ae9?w=500&h=480&fit=crop&auto=format",
    rating: 4,
    reviews: 155,
    description: "Hương cam bergamot tươi mát, nâng cao tâm trạng và giảm lo âu hiệu quả.",
  },
  {
    id: 6,
    name: "Tinh Dầu Nhục Đậu Khấu",
    nameEn: "Frankincense",
    price: 650000,
    image: "https://images.unsplash.com/photo-1779782468294-b757974a7152?w=500&h=480&fit=crop&auto=format",
    rating: 5,
    reviews: 74,
    tag: "Mới",
    description: "Nhũ hương linh thiêng từ Oman, sâu lắng và meditational.",
  },
]
</script>

<style scoped>
.btn-all {
  border-color: var(--primary);
  color: var(--primary);
  background: transparent;
}
.btn-all:hover {
  background: var(--primary);
  color: var(--primary-foreground);
}
</style>
