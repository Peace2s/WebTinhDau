<template>
  <main class="py-24 px-6 min-h-screen" style="background: var(--background);">
    <div class="max-w-7xl mx-auto mt-16">
      <div class="mb-12">
        <h1 style="color: var(--foreground); font-size: clamp(2rem, 3vw, 3rem); font-weight: 500; line-height: 1.2;">
          Tất Cả <em style="color: var(--primary); font-style: italic;">Sản Phẩm</em>
        </h1>
        <p class="text-sm mt-4 max-w-2xl" style="color: var(--muted-foreground);">
          Khám phá bộ sưu tập tinh dầu thiên nhiên cao cấp của chúng tôi. Mỗi giọt tinh dầu là sự kết tinh của tinh hoa đất trời, mang lại sự thư giãn và sức khỏe cho bạn và gia đình.
        </p>
      </div>

      <!-- Filters & Sorting (Mock UI) -->
      <div class="flex flex-col md:flex-row justify-between items-center mb-8 gap-4 pb-4 border-b border-gray-200 dark:border-gray-800">
        <div class="flex gap-2 w-full md:w-auto overflow-x-auto pb-2 md:pb-0">
          <button
            v-for="cat in categories"
            :key="cat"
            @click="activeCategory = cat"
            class="px-4 py-2 rounded-full text-xs tracking-wide transition-all duration-200 whitespace-nowrap"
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
        <div class="w-full md:w-auto">
          <select class="w-full md:w-48 px-4 py-2 rounded border focus:outline-none focus:ring-1 focus:ring-primary text-sm" style="background: var(--secondary); border-color: var(--border); color: var(--foreground);">
            <option>Mới nhất</option>
            <option>Giá tăng dần</option>
            <option>Giá giảm dần</option>
            <option>Bán chạy nhất</option>
          </select>
        </div>
      </div>

      <!-- Products Grid -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
        <ProductCard
          v-for="product in displayedProducts"
          :key="product.id"
          :product="product"
          @add-to-cart="(p) => $emit('add-to-cart', p)"
        />
      </div>
      
      <!-- Empty State -->
      <div v-if="displayedProducts.length === 0" class="text-center py-20">
        <p style="color: var(--muted-foreground);">Không tìm thấy sản phẩm nào trong danh mục này.</p>
      </div>
    </div>
  </main>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import ProductCard from '../components/ProductCard.vue'
import type { Product } from '../components/ProductCard.vue'

defineEmits<{
  (e: 'add-to-cart', product: Product): void
}>()

const activeCategory = ref("Tất Cả")

const categories = ["Tất Cả", "Thư Giãn", "Kháng Khuẩn", "Cao Cấp", "Mới Về", "Trị Liệu"]

const allProducts = ref<Product[]>([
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
    category: "Thư Giãn"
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
    category: "Trị Liệu"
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
    category: "Kháng Khuẩn"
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
    category: "Cao Cấp"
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
    category: "Thư Giãn"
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
    category: "Mới Về"
  },
  {
    id: 7,
    name: "Tinh Dầu Sả Chanh",
    nameEn: "Lemongrass",
    price: 250000,
    image: "https://images.unsplash.com/photo-1608528577891-eb0559d18e58?w=500&h=480&fit=crop&auto=format",
    rating: 4,
    reviews: 412,
    tag: "Bán Chạy",
    description: "Hương thơm tươi mát, đuổi muỗi hiệu quả và khử mùi không gian.",
    category: "Kháng Khuẩn"
  },
  {
    id: 8,
    name: "Tinh Dầu Gỗ Đàn Hương",
    nameEn: "Sandalwood",
    price: 950000,
    image: "https://images.unsplash.com/photo-1615397323282-3112bdcfbd9c?w=500&h=480&fit=crop&auto=format",
    rating: 5,
    reviews: 120,
    tag: "Cao Cấp",
    description: "Hương gỗ ấm áp, sang trọng, giúp tĩnh tâm và thiền định sâu sắc.",
    category: "Cao Cấp"
  }
])

const displayedProducts = computed(() => {
  if (activeCategory.value === "Tất Cả") {
    return allProducts.value
  }
  return allProducts.value.filter(p => p.category === activeCategory.value)
})
</script>
