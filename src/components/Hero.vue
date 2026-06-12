<template>
  <section class="relative min-h-screen flex items-center overflow-hidden pt-16" style="background: var(--background);">
    <!-- Background image with overlay -->
    <div class="absolute inset-0">
      <img
        src="https://images.unsplash.com/photo-1676852148076-7a92002419f3?w=1800&h=1200&fit=crop&auto=format"
        alt="Essential oils collection"
        class="w-full h-full object-cover"
        style="opacity: 0.18;"
      />
      <div
        class="absolute inset-0"
        style="background: linear-gradient(135deg, rgba(26,35,24,1) 0%, rgba(26,35,24,0.7) 50%, rgba(26,35,24,0.9) 100%);"
      ></div>
    </div>

    <!-- Decorative orbs -->
    <div class="absolute top-1/4 right-1/4 w-96 h-96 rounded-full blur-3xl opacity-10" style="background: var(--primary);"></div>
    <div class="absolute bottom-1/4 left-1/4 w-64 h-64 rounded-full blur-3xl opacity-[0.08]" style="background: #6a9b5e;"></div>

    <div class="relative max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center py-20">
      <!-- Text -->
      <div>
        <p class="text-xs tracking-[0.3em] uppercase mb-6" style="color: var(--primary);">
          Tinh dầu thuần nhiên
        </p>
        <h1 style="color: var(--foreground); line-height: 1.15; font-size: clamp(2.8rem, 5vw, 4.5rem); font-weight: 500;">
          Hương Thơm<br />
          <em style="color: var(--primary); font-style: italic;">Chữa Lành</em><br />
          Tâm Hồn
        </h1>
        <p class="mt-6 text-base leading-relaxed max-w-md font-light" style="color: var(--muted-foreground);">
          Được chiết xuất từ những loại thảo dược quý hiếm nhất thế giới, bộ sưu tập tinh dầu Aura Essence mang đến trải nghiệm wellness thuần khiết và sang trọng.
        </p>

        <div class="mt-10 flex flex-wrap gap-4">
          <button class="btn-primary flex items-center gap-2 px-8 py-3 rounded-full text-sm tracking-wider font-medium transition-all duration-300">
            Khám Phá Ngay <el-icon><i-lucide-arrow-right /></el-icon>
          </button>
          <button class="btn-outline flex items-center gap-2 px-8 py-3 rounded-full text-sm tracking-wider border transition-all duration-300">
            Bộ Sưu Tập
          </button>
        </div>

        <!-- Stats -->
        <div class="mt-16 grid grid-cols-3 gap-6 border-t pt-8 border-border">
          <div v-for="stat in stats" :key="stat.label">
            <p style="font-family: 'Playfair Display', serif; color: var(--primary); font-size: 1.6rem; font-weight: 600;">
              {{ stat.num }}
            </p>
            <p class="text-xs mt-1 tracking-wide" style="color: var(--muted-foreground);">
              {{ stat.label }}
            </p>
          </div>
        </div>
      </div>

      <!-- Hero image -->
      <div class="relative hidden md:flex justify-center">
        <div class="relative w-80 h-96 rounded-3xl overflow-hidden border border-border">
          <img
            src="https://images.unsplash.com/photo-1707858950463-d47f5fcaacfa?w=640&h=800&fit=crop&auto=format"
            alt="Essential oil bottle in hand"
            class="w-full h-full object-cover"
          />
          <div class="absolute inset-0" style="background: linear-gradient(to top, rgba(26,35,24,0.6) 0%, transparent 60%);"></div>
        </div>

        <!-- Floating badge -->
        <div class="absolute -bottom-4 -left-8 rounded-2xl px-5 py-4 border border-border" style="background: var(--card);">
          <p class="text-xs tracking-wide mb-1" style="color: var(--muted-foreground);">Bán chạy nhất</p>
          <p style="font-family: 'Playfair Display', serif; color: var(--foreground); font-size: 0.9rem;">
            Lavender Pháp
          </p>
          <p style="color: var(--primary); font-size: 0.85rem; font-weight: 500;">
            490.000 ₫
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ArrowRight as ILucideArrowRight } from 'lucide-vue-next'

const stats = [
  { num: "100%", label: "Thiên nhiên" },
  { num: "50+", label: "Loại tinh dầu" },
  { num: "15K+", label: "Khách hàng" },
]
</script>

<style scoped>
.btn-primary {
  background: var(--primary);
  color: var(--primary-foreground);
}
.btn-primary:hover {
  opacity: 0.85;
  transform: translateY(-1px);
}
.btn-outline {
  border-color: var(--border);
  color: var(--foreground);
  background: transparent;
}
.btn-outline:hover {
  border-color: var(--primary);
  color: var(--primary);
}
</style>
