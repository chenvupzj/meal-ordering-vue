<script setup>
//defineProps : 接收資料，（父元件 → 子元件），例子：父元件傳餐點名稱。
defineProps({
  name: {
    type: String,
    required: true,
  },
  price: {
    type: Number,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  isAvailable: {
    type: Boolean,
    required: true,
  },
  quantity: {
    type: Number,
    required: true,
  },
  maxQuantity: {
    type: Number,
    required: true,
  },
});

//defineEmits() 主要用途是：讓子元件可以「發送事件」，通知父元件執行某件事情（子元件 → 父元件），例子：子元件通知按鈕被點擊
const emit = defineEmits(["add-to-cart", "increase", "decrease"]);
</script>

<template>
  <article class="meal-card">
    <h3>{{ name }}</h3>
    <p>NT${{ price }}</p>
    <p>{{ description }}</p>
    <p>{{ isAvailable ? "供應中" : "今日售完" }}</p>
    <p>數量：{{ quantity }}</p>
    <button
      type="button"
      :disabled="quantity >= maxQuantity"
      :aria-label="`增加${name}的選取數量`"
      @click="emit('increase')"
    >
      +
    </button>

    <button
      type="button"
      :disabled="quantity <= 1"
      :aria-label="`減少${name}的選取數量`"
      @click="emit('decrease')"
    >
      -
    </button>
    <p>小計：NT${{ price * quantity }}</p>
    <button
      type="button"
      :disabled="!isAvailable"
      @click="emit('add-to-cart')"
    >
      {{ isAvailable ? "加入購物車" : "已售完" }}
    </button>
  </article>
</template>

<style scoped>
.meal-card {
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 12px;
}
</style>
