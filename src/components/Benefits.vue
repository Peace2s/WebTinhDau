<template>
  <section class="py-24 px-6" style="background: var(--secondary);">
    <div class="max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <p class="text-xs tracking-[0.3em] uppercase mb-3" style="color: var(--primary);">
          Cam Kết Của Chúng Tôi
        </p>
        <h2 style="color: var(--foreground); font-size: clamp(1.8rem, 3vw, 2.5rem); font-weight: 500;">
          Tại Sao Chọn <em style="color: var(--primary); font-style: italic;">Aura Essence?</em>
        </h2>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <div
          v-for="benefit in benefits"
          :key="benefit.title"
          class="p-8 rounded-2xl flex flex-col items-start gap-4 transition-all duration-300 benefit-card"
          style="background: var(--card); border: 1px solid var(--border);"
        >
          <div class="p-3 rounded-xl" style="background: rgba(201,169,110,0.12);">
            <el-icon :size="22" style="color: var(--primary);">
              <component :is="benefit.icon" />
            </el-icon>
          </div>
          <h3 style="color: var(--foreground); font-size: 1rem; font-weight: 500;">
            {{ benefit.title }}
          </h3>
          <p class="text-sm leading-relaxed font-light" style="color: var(--muted-foreground);">
            {{ benefit.desc }}
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { Droplets as ILucideDroplets, Shield as ILucideShield, Leaf as ILucideLeaf, Award as ILucideAward } from 'lucide-vue-next'
import { markRaw } from 'vue'

const benefits = [
  {
    icon: markRaw(ILucideLeaf),
    title: "100% Thiên Nhiên",
    desc: "Chiết xuất thuần túy từ thực vật, không chất bảo quản hay phụ gia tổng hợp.",
  },
  {
    icon: markRaw(ILucideShield),
    title: "Kiểm Nghiệm GC/MS",
    desc: "Mỗi lô sản phẩm được phân tích sắc ký khí để đảm bảo tinh khiết tuyệt đối.",
  },
  {
    icon: markRaw(ILucideDroplets),
    title: "Nguồn Gốc Bền Vững",
    desc: "Hợp tác trực tiếp với nông trại hữu cơ tại 12 quốc gia trên thế giới.",
  },
  {
    icon: markRaw(ILucideAward),
    title: "Chứng Nhận Quốc Tế",
    desc: "Đạt chuẩn USDA Organic, ECOCERT và ISO 9001 cho mọi sản phẩm.",
  },
]
</script>

<style scoped>
.benefit-card:hover {
  border-color: rgba(201, 169, 110, 0.4) !important;
}
</style>
