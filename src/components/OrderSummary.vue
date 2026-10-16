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
</script>

<template>
  <section>
    <h2>請確認訂單</h2>

    <p>用餐方式：{{ diningType === "dine-in" ? "內用" : "外帶" }}</p>
    <p v-if="diningType === 'dine-in'">桌號：{{ tableNumber }} 號桌</p>
    <p v-else>取餐時間：{{ pickupTimeText }}</p>

    <ul>
      <li
        v-for="item in cart"
        :key="item.mealId"
      >
        {{ item.name }} × {{ item.quantity }}： NT${{
          item.price * item.quantity
        }}
      </li>
    </ul>

    <CartTotal
      label="應付金額"
      :total="cartTotal"
    />
    <p>此訂單尚未送出。</p>
  </section>
</template>
