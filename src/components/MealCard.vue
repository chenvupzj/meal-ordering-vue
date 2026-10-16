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
  hasSweetness: {
    type: Boolean,
    default: false,
  },
  sweetness: {
    type: String,
    default: "regular",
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
const emit = defineEmits([
  "add-to-cart",
  "increase",
  "decrease",
  "change-sweetness",
]);

function handleSweetnessChange(event) {
  emit("change-sweetness", event.target.value);
}
</script>

<template>
  <article class="meal-card">
    <h3>{{ name }}</h3>
    <p>NT${{ price }}</p>
    <p>{{ description }}</p>
    <label
      v-if="hasSweetness"
      class="sweetness-field"
    >
      甜度

      <select
        :value="sweetness"
        @change="handleSweetnessChange"
      >
        <option value="regular">正常糖</option>
        <option value="half">半糖</option>
        <option value="none">無糖</option>
      </select>
    </label>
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
      class="add-to-cart"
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
  padding: 24px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 16px;
}

.meal-card button {
  min-width: 44px;
  min-height: 44px;
  padding: 8px 14px;
  border: 1px solid var(--color-border);
  border-radius: 8px;
  background-color: var(--color-surface);
  color: var(--color-text);
}

.meal-card button + button {
  margin-left: 8px;
}

.meal-card button:disabled {
  opacity: 0.45;
}

.meal-card button:not(:disabled):hover {
  background-color: #eef3ed;
}

.meal-card .add-to-cart {
  width: 100%;
  margin-top: 8px;
  background-color: var(--color-primary);
  border-color: var(--color-primary);
  color: #ffffff;
}

.meal-card .add-to-cart:not(:disabled):hover {
  background-color: #294e33;
}
</style>
