<template>
  <section class="py-24 px-6 relative overflow-hidden" style="background: var(--secondary);">
    <div class="absolute inset-0 opacity-5" :style="{ backgroundImage: `url('data:image/svg+xml,%3Csvg width=\\'60\\' height=\\'60\\' viewBox=\\'0 0 60 60\\' xmlns=\\'http://www.w3.org/2000/svg\\'%3E%3Cg fill=\\'none\\' fill-rule=\\'evenodd\\'%3E%3Cg fill=\\'%23c9a96e\\' fill-opacity=\\'1\\'%3E%3Cpath d=\\'M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z\\'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E')` }"></div>
    
    <div class="relative max-w-2xl mx-auto text-center">
      <p class="text-xs tracking-[0.3em] uppercase mb-3" style="color: var(--primary);">
        Nhận Ưu Đãi Đặc Biệt
      </p>
      <h2 style="color: var(--foreground); font-size: clamp(1.8rem, 3vw, 2.4rem); font-weight: 500; line-height: 1.3;">
        Đăng Ký Nhận <em style="color: var(--primary); font-style: italic;">Bí Quyết</em><br />
        Chăm Sóc Sức Khỏe
      </h2>
      <p class="mt-4 text-sm leading-relaxed font-light" style="color: var(--muted-foreground);">
        Nhận ngay 15% cho đơn đầu tiên cùng kiến thức về aromatherapy và wellness hàng tuần.
      </p>

      <div v-if="submitted" class="mt-8 px-8 py-4 rounded-full inline-block" style="background: rgba(201,169,110,0.15); border: 1px solid var(--primary);">
        <p style="color: var(--primary); font-size: 0.9rem;">
          ✓ Cảm ơn bạn! Kiểm tra email để nhận mã giảm giá.
        </p>
      </div>

      <form v-else @submit.prevent="handleSubmit" class="mt-8 flex gap-2 max-w-md mx-auto">
        <input
          type="email"
          v-model="email"
          placeholder="email@example.com"
          required
          class="flex-1 px-5 py-3 rounded-full text-sm outline-none transition-all input-email"
          style="background: var(--card); color: var(--foreground); border: 1px solid var(--border);"
        />
        <button
          type="submit"
          class="w-11 h-11 flex items-center justify-center flex-shrink-0 rounded-full transition-all duration-200 submit-btn"
          style="background: var(--primary); color: var(--primary-foreground);"
        >
          <el-icon :size="18" class="ml-0.5"><i-lucide-send /></el-icon>
        </button>
      </form>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { Send as ILucideSend } from 'lucide-vue-next'

const email = ref("")
const submitted = ref(false)

const handleSubmit = () => {
  if (email.value) {
    submitted.value = true
  }
}
</script>

<style scoped>
.input-email:focus {
  border-color: var(--primary) !important;
}
.submit-btn:hover {
  opacity: 0.85;
}
</style>
