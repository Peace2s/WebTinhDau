<template>
  <main class="py-24 px-6 min-h-screen" style="background: var(--background);">
    <div class="max-w-7xl mx-auto mt-8">
      <h1 class="text-3xl font-medium mb-12" style="color: var(--foreground); font-family: 'Playfair Display', serif;">
        Tiến Hành Thanh Toán
      </h1>

      <div v-if="cartItems?.length === 0" class="text-center py-20">
        <p style="color: var(--muted-foreground);" class="mb-6">Giỏ hàng của bạn đang trống. Hãy thêm sản phẩm trước khi thanh toán.</p>
        <router-link to="/products" class="inline-block px-8 py-3 rounded-full text-sm tracking-widest font-medium transition-all" style="background: var(--primary); color: var(--primary-foreground);">
          Tiếp Tục Mua Sắm
        </router-link>
      </div>

      <div v-else class="flex flex-col lg:flex-row gap-12">
        <!-- Billing Details -->
        <div class="flex-1">
          <h2 class="text-xl font-medium mb-6" style="color: var(--foreground);">Thông Tin Giao Hàng</h2>
          <form @submit.prevent="handleCheckout" class="space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div class="space-y-2">
                <label class="text-sm font-medium" style="color: var(--foreground);">Họ và tên *</label>
                <input required type="text" class="w-full px-4 py-3 rounded-lg border focus:outline-none focus:ring-1 focus:ring-primary transition-colors" style="background: var(--input-background); border-color: var(--border); color: var(--foreground);" placeholder="Nhập họ và tên" />
              </div>
              <div class="space-y-2">
                <label class="text-sm font-medium" style="color: var(--foreground);">Số điện thoại *</label>
                <input required type="tel" class="w-full px-4 py-3 rounded-lg border focus:outline-none focus:ring-1 focus:ring-primary transition-colors" style="background: var(--input-background); border-color: var(--border); color: var(--foreground);" placeholder="Nhập số điện thoại" />
              </div>
            </div>

            <div class="space-y-2">
              <label class="text-sm font-medium" style="color: var(--foreground);">Email *</label>
              <input required type="email" class="w-full px-4 py-3 rounded-lg border focus:outline-none focus:ring-1 focus:ring-primary transition-colors" style="background: var(--input-background); border-color: var(--border); color: var(--foreground);" placeholder="Nhập địa chỉ email" />
            </div>

            <div class="space-y-2">
              <label class="text-sm font-medium" style="color: var(--foreground);">Địa chỉ nhận hàng *</label>
              <input required type="text" class="w-full px-4 py-3 rounded-lg border focus:outline-none focus:ring-1 focus:ring-primary transition-colors" style="background: var(--input-background); border-color: var(--border); color: var(--foreground);" placeholder="Số nhà, tên đường, phường/xã, quận/huyện, tỉnh/thành phố" />
            </div>

            <div class="space-y-2">
              <label class="text-sm font-medium" style="color: var(--foreground);">Ghi chú đơn hàng (Tùy chọn)</label>
              <textarea rows="4" class="w-full px-4 py-3 rounded-lg border focus:outline-none focus:ring-1 focus:ring-primary transition-colors resize-none" style="background: var(--input-background); border-color: var(--border); color: var(--foreground);" placeholder="Lưu ý cho người giao hàng..."></textarea>
            </div>

            <h2 class="text-xl font-medium pt-6 mb-6 border-t" style="color: var(--foreground); border-color: var(--border);">Phương Thức Thanh Toán</h2>
            <div class="space-y-4">
              <label class="flex items-center gap-3 p-4 rounded-lg border cursor-pointer transition-colors" :style="{ borderColor: paymentMethod === 'cod' ? 'var(--primary)' : 'var(--border)', background: 'var(--secondary)' }">
                <input type="radio" name="payment" value="cod" v-model="paymentMethod" class="w-4 h-4 text-primary" />
                <span style="color: var(--foreground);">Thanh toán khi nhận hàng (COD)</span>
              </label>
              <label class="flex items-center gap-3 p-4 rounded-lg border cursor-pointer transition-colors" :style="{ borderColor: paymentMethod === 'bank' ? 'var(--primary)' : 'var(--border)', background: 'var(--secondary)' }">
                <input type="radio" name="payment" value="bank" v-model="paymentMethod" class="w-4 h-4 text-primary" />
                <span style="color: var(--foreground);">Chuyển khoản ngân hàng</span>
              </label>
            </div>

            <div v-if="paymentMethod === 'bank'" class="p-4 rounded-lg mt-4 text-sm" style="background: var(--muted); color: var(--muted-foreground);">
              <p class="font-medium mb-2" style="color: var(--foreground);">Thông tin chuyển khoản:</p>
              <p>Ngân hàng: Vietcombank</p>
              <p>STK: 0123456789</p>
              <p>Chủ tài khoản: NGUYEN VAN A</p>
              <p>Nội dung: Thanh toan don hang [Số điện thoại]</p>
            </div>

            <button type="submit" class="w-full py-4 mt-8 rounded-full text-sm tracking-widest font-medium transition-all hover:opacity-90" style="background: var(--primary); color: var(--primary-foreground);">
              Xác Nhận Đặt Hàng
            </button>
          </form>
        </div>

        <!-- Order Summary -->
        <div class="lg:w-96 flex-shrink-0">
          <div class="p-6 rounded-2xl sticky top-24" style="background: var(--card); border: 1px solid var(--border);">
            <h2 class="text-lg font-medium mb-6" style="color: var(--foreground);">Đơn Hàng Của Bạn</h2>
            
            <div class="space-y-4 mb-6 max-h-96 overflow-y-auto pr-2 custom-scrollbar">
              <div v-for="item in cartItems" :key="item.id" class="flex gap-4 items-center">
                <div class="relative w-16 h-16 rounded-md overflow-hidden flex-shrink-0">
                  <img :src="item.image" :alt="item.name" class="w-full h-full object-cover" />
                  <span class="absolute -top-2 -right-2 w-5 h-5 rounded-full flex items-center justify-center text-[10px]" style="background: var(--muted); color: var(--foreground); border: 1px solid var(--border);">
                    {{ item.quantity }}
                  </span>
                </div>
                <div class="flex-1 min-w-0">
                  <p class="text-sm truncate" style="color: var(--foreground);">{{ item.name }}</p>
                  <p class="text-xs mt-1" style="color: var(--muted-foreground);">{{ item.price.toLocaleString("vi-VN") }} ₫</p>
                </div>
                <div class="text-sm font-medium" style="color: var(--foreground);">
                  {{ (item.price * item.quantity).toLocaleString("vi-VN") }} ₫
                </div>
              </div>
            </div>

            <div class="space-y-3 pt-6 border-t" style="border-color: var(--border);">
              <div class="flex justify-between text-sm" style="color: var(--muted-foreground);">
                <span>Tạm tính</span>
                <span>{{ totalPrice.toLocaleString("vi-VN") }} ₫</span>
              </div>
              <div class="flex justify-between text-sm" style="color: var(--muted-foreground);">
                <span>Phí vận chuyển</span>
                <span>Miễn phí</span>
              </div>
            </div>

            <div class="flex justify-between items-end pt-6 mt-6 border-t" style="border-color: var(--border);">
              <span class="font-medium" style="color: var(--foreground);">Tổng cộng</span>
              <span class="text-xl font-bold" style="color: var(--primary);">{{ totalPrice.toLocaleString("vi-VN") }} ₫</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </main>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import type { CartItem } from '../components/Cart.vue'

const props = defineProps<{
  cartItems?: CartItem[]
}>()

const router = useRouter()
const paymentMethod = ref('cod')

const totalPrice = computed(() => {
  if (!props.cartItems) return 0
  return props.cartItems.reduce((sum, item) => sum + item.price * item.quantity, 0)
})

const handleCheckout = () => {
  // Demo purpose only
  alert('Đặt hàng thành công! Cảm ơn bạn đã mua sắm.')
  // Normally we would clear cart and navigate to a success page
  router.push('/')
}
</script>

<style scoped>
.custom-scrollbar::-webkit-scrollbar {
  width: 4px;
}
.custom-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}
.custom-scrollbar::-webkit-scrollbar-thumb {
  background: var(--border);
  border-radius: 4px;
}
</style>
