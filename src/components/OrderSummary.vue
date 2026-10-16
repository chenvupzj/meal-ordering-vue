<script setup>
import CartTotal from "./CartTotal.vue";

defineProps({
  diningType: {
    type: String,
    required: true,
  },
  tableNumber: {
    type: String,
    required: true,
  },
  pickupTimeText: {
    type: String,
    required: true,
  },
  items: {
    type: Array,
    required: true,
  },
  total: {
    type: Number,
    required: true,
  },
});

const sweetnessLabels = {
  regular: "正常糖",
  half: "半糖",
  none: "無糖",
};
</script>

<template>
  <section class="order-summary">
    <h2>請確認訂單</h2>

    <p>用餐方式：{{ diningType === "dine-in" ? "內用" : "外帶" }}</p>
    <p v-if="diningType === 'dine-in'">桌號：{{ tableNumber }} 號桌</p>
    <p v-else>取餐時間：{{ pickupTimeText }}</p>

    <ul class="summary-items">
      <li
        v-for="item in items"
        :key="item.cartKey"
      >
        {{ item.name }}
        <span v-if="item.sweetness">
          （{{ sweetnessLabels[item.sweetness] }}）
        </span>
        × {{ item.quantity }}： NT${{ item.price * item.quantity }}
      </li>
    </ul>

    <CartTotal
      label="應付金額"
      :total="total"
    />
    <p class="summary-note">此訂單尚未送出。</p>
  </section>
</template>

<style scoped>
.order-summary {
  margin-top: 32px;
  padding: 24px;
  border: 1px solid var(--color-primary);
  border-radius: 16px;
  background-color: var(--color-surface);
}

.order-summary h2 {
  margin-top: 0;
}

.summary-items {
  list-style: none;
  margin: 20px 0;
  padding: 0;
}

.summary-items li {
  padding-block: 12px;
  border-bottom: 1px solid var(--color-border);
  overflow-wrap: anywhere;
}

.summary-note {
  margin: 16px 0 0;
  color: var(--color-muted);
  font-size: 14px;
}
</style>
