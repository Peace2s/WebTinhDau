<template>
  <footer class="pt-16 pb-8 px-6 border-t border-border" style="background: var(--background);">
    <div class="max-w-7xl mx-auto">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
        <!-- Brand -->
        <div class="md:col-span-1">
          <div class="flex items-center gap-2 mb-4">
            <el-icon :size="18" style="color: var(--primary)"><i-lucide-leaf /></el-icon>
            <span style="font-family: 'Playfair Display', serif; color: var(--primary); letter-spacing: 0.08em;">
              AURA<span style="color: var(--foreground)">ESSENCE</span>
            </span>
          </div>
          <p class="text-sm leading-relaxed font-light" style="color: var(--muted-foreground);">
            Mang thiên nhiên thuần khiết đến từng ngôi nhà, chắp cánh cho hành trình wellness của bạn.
          </p>
          <div class="flex gap-3 mt-5">
            <a
              v-for="(icon, i) in socialIcons"
              :key="i"
              href="#"
              class="p-2 rounded-full transition-all duration-200 social-link"
              style="background: var(--secondary); color: var(--muted-foreground); border: 1px solid var(--border);"
            >
              <el-icon :size="16"><component :is="icon" /></el-icon>
            </a>
          </div>
        </div>

        <!-- Links -->
        <div v-for="col in footerColumns" :key="col.title">
          <h4 class="mb-4 text-xs tracking-widest uppercase font-medium" style="color: var(--primary);">
            {{ col.title }}
          </h4>
          <ul class="flex flex-col gap-2.5">
            <li v-for="link in col.links" :key="link">
              <a href="#" class="text-sm transition-all duration-200 font-light link-item" style="color: var(--muted-foreground);">
                {{ link }}
              </a>
            </li>
          </ul>
        </div>
      </div>

      <div class="flex flex-col md:flex-row items-center justify-between gap-3 pt-8 border-t text-xs border-border" style="color: var(--muted-foreground);">
        <p>© 2026 Aura Essence. Mọi quyền được bảo lưu.</p>
        <div class="flex gap-6">
          <a v-for="l in bottomLinks" :key="l" href="#" class="hover:opacity-100 transition-all link-item">
            {{ l }}
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
import { markRaw } from 'vue'
import { Leaf as ILucideLeaf, Instagram as ILucideInstagram, Facebook as ILucideFacebook, Youtube as ILucideYoutube } from 'lucide-vue-next'

const socialIcons = [
  markRaw(ILucideInstagram),
  markRaw(ILucideFacebook),
  markRaw(ILucideYoutube)
]

const footerColumns = [
  {
    title: "Sản Phẩm",
    links: ["Tinh Dầu Đơn", "Hỗn Hợp Trị Liệu", "Bộ Quà Tặng", "Phụ Kiện"],
  },
  {
    title: "Thông Tin",
    links: ["Về Chúng Tôi", "Blog Wellness", "Hướng Dẫn Dùng", "Chứng Nhận"],
  },
  {
    title: "Hỗ Trợ",
    links: ["Liên Hệ", "Vận Chuyển", "Đổi Trả", "FAQ"],
  },
]

const bottomLinks = ["Chính Sách Bảo Mật", "Điều Khoản Dịch Vụ", "Cookie"]
</script>

<style scoped>
.social-link:hover {
  color: var(--primary) !important;
  border-color: var(--primary) !important;
}
.link-item {
  color: var(--muted-foreground);
}
.link-item:hover {
  color: var(--foreground) !important;
}
</style>
