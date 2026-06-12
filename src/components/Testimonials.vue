<template>
  <section class="py-24 px-6" style="background: var(--background);">
    <div class="max-w-6xl mx-auto">
      <div class="text-center mb-16">
        <p class="text-xs tracking-[0.3em] uppercase mb-3" style="color: var(--primary);">
          Khách Hàng Nói Gì
        </p>
        <h2 style="color: var(--foreground); font-size: clamp(1.8rem, 3vw, 2.5rem); font-weight: 500;">
          Những Trải Nghiệm <em style="color: var(--primary); font-style: italic;">Chân Thực</em>
        </h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div
          v-for="t in testimonials"
          :key="t.name"
          class="p-8 rounded-2xl flex flex-col gap-5 transition-all duration-300"
          style="background: var(--card); border: 1px solid var(--border);"
        >
          <!-- Stars -->
          <div class="flex gap-1">
            <el-icon v-for="i in t.rating" :key="i" :size="14" style="color: var(--primary);">
              <i-lucide-star fill="var(--primary)" />
            </el-icon>
          </div>

          <!-- Text -->
          <p class="text-sm leading-relaxed flex-1 font-light italic" style="color: var(--muted-foreground);">
            "{{ t.text }}"
          </p>

          <!-- Author -->
          <div class="flex items-center gap-3 border-t pt-5 border-border">
            <div class="w-10 h-10 rounded-full flex items-center justify-center text-xs font-medium" style="background: rgba(201,169,110,0.15); color: var(--primary); border: 1px solid rgba(201,169,110,0.3);">
              {{ t.avatar }}
            </div>
            <div>
              <p style="font-family: 'Playfair Display', serif; color: var(--foreground); font-size: 0.9rem;">
                {{ t.name }}
              </p>
              <p class="text-xs" style="color: var(--muted-foreground);">
                {{ t.role }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { Star as ILucideStar } from 'lucide-vue-next'

const testimonials = [
  {
    name: "Nguyễn Minh Anh",
    role: "Yoga Instructor",
    avatar: "NMA",
    rating: 5,
    text: "Tinh dầu Lavender của Aura Essence đã thay đổi hoàn toàn chất lượng giấc ngủ của tôi. Hương thơm nhẹ nhàng, tinh khiết không giống bất kỳ sản phẩm nào tôi từng dùng.",
  },
  {
    name: "Trần Bảo Châu",
    role: "Spa Owner",
    avatar: "TBC",
    rating: 5,
    text: "Là chủ spa, tôi rất kén chọn tinh dầu. Aura Essence vượt qua mọi kỳ vọng với chất lượng nhất quán và hương thơm kéo dài suốt nhiều giờ.",
  },
  {
    name: "Lê Hoàng Nam",
    role: "Wellness Coach",
    avatar: "LHN",
    rating: 5,
    text: "Tôi đã giới thiệu Aura Essence cho toàn bộ khách hàng của mình. Tinh dầu Tea Tree của họ là tốt nhất thị trường — mạnh mẽ, thuần khiết và hiệu quả.",
  },
]
</script>
