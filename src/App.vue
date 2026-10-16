<script setup>
import { ref, computed, watch } from "vue";
import { meals } from "./data/meals.js";
import CartTotal from "./components/CartTotal.vue";
import MealCard from "./components/MealCard.vue";
import OrderSummary from "./components/OrderSummary.vue";

const maxQuantity = 5;
const diningType = ref("takeout");
const tableNumber = ref("");
const pickupTime = ref("asap");
const orderMessage = ref("");
const showOrderSummary = ref(false);
const selectedCategory = ref("all"); //記錄目前選擇的分類，預設 "all" 代表全部

const initialQuantities = {};
meals.forEach((meal) => {
  initialQuantities[meal.id] = 1;
});
const quantities = ref(initialQuantities);

const cart = ref(loadCart());

const cartItemCount = computed(() => {
  let count = 0;

  cart.value.forEach((item) => {
    count += item.quantity;
  });

  return count;
});

const pickupTimeText = computed(() => {
  if (pickupTime.value === "asap") {
    return "儘快取餐";
  }
  return `${pickupTime.value} 分鐘後`;
});

const filteredMeals = computed(() => {
  if (selectedCategory.value === "all") {
    return meals;
  }

  return meals.filter((meal) => {
    return meal.category === selectedCategory.value;
  });
});

//watch() 負責儲存
watch(
  cart,
  () => {
    try {
      const cartText = JSON.stringify(cart.value);
      localStorage.setItem("meal-ordering-vue-cart", cartText);
    } catch (error) {
      console.warn("購物車暫時無法儲存。", error);
    }
  },
  {
    deep: true,
  },
);

//讀取函式
function loadCart() {
  try {
    const cartText = localStorage.getItem("meal-ordering-vue-cart");

    if (cartText === null) {
      return [];
    }

    const savedCart = JSON.parse(cartText);
    if (!Array.isArray(savedCart)) {
      return [];
    }
    const isValid = savedCart.every((item) => {
      return (
        item !== null &&
        typeof item === "object" &&
        typeof item.mealId === "string" &&
        typeof item.name === "string" &&
        Number.isFinite(item.price) &&
        item.price >= 0 &&
        Number.isInteger(item.quantity) &&
        item.quantity >= 1
      );
    });
    if (!isValid) {
      return [];
    }
    return savedCart;
  } catch (error) {
    console.warn("無法讀取已儲存的購物車。", error);
    return [];
  }
}

const cartTotal = computed(() => {
  let total = 0;

  cart.value.forEach((item) => {
    total += item.price * item.quantity;
  });
  return total;
});

//這裡的 mealId 告訴函式要增加哪份餐點。
function increaseMealQuantity(mealId) {
  if (quantities.value[mealId] >= maxQuantity) {
    return;
  }
  quantities.value[mealId] += 1;
}

function decreaseMealQuantity(mealId) {
  if (quantities.value[mealId] <= 1) {
    return;
  }
  quantities.value[mealId] -= 1;
}

function addToCart(meal) {
  if (!meal.isAvailable) {
    return;
  }

  //取得這次準備加入的份數
  const selectedQuantity = quantities.value[meal.id];

  const existingItem = cart.value.find((item) => {
    return item.mealId === meal.id;
  });

  //已經有這份餐點，就增加數量
  if (existingItem) {
    existingItem.quantity += selectedQuantity;
  } else {
    //還沒有這份餐點，就新增項目
    cart.value.push({
      mealId: meal.id,
      name: meal.name,
      price: meal.price,
      quantity: selectedQuantity,
    });
  }
  console.log(JSON.stringify(cart.value, null, 2));
}

function increaseCartQuantity(mealId) {
  const cartItem = cart.value.find((item) => {
    return item.mealId === mealId;
  });

  if (!cartItem) {
    return;
  }

  cartItem.quantity += 1;
}

function decreaseCartQuantity(mealId) {
  const cartItem = cart.value.find((item) => {
    return item.mealId === mealId;
  });

  if (!cartItem) {
    return;
  }

  if (cartItem.quantity <= 1) {
    return;
  }
  cartItem.quantity -= 1;
}

function removeFromCart(mealId) {
  //filter() 會建立新陣列，保留條件為 true 的項目。
  const remainingItems = cart.value.filter((item) => {
    return item.mealId !== mealId;
  });

  //把篩選結果放回購物車。
  cart.value = remainingItems;
}

function validateOrder() {
  //先隱藏舊摘要
  showOrderSummary.value = false;
  orderMessage.value = "";

  if (cart.value.length === 0) {
    orderMessage.value = "請先加入餐點";
    return;
  }

  for (const cartItem of cart.value) {
    const meal = meals.find((meal) => {
      return meal.id === cartItem.mealId;
    });

    if (!meal || !meal.isAvailable) {
      orderMessage.value = `「${cartItem.name}目前無法供應，請先從購物車移除。」`;
      return;
    }
  }

  if (diningType.value === "dine-in" && tableNumber.value === "") {
    orderMessage.value = "請選擇桌號";
    return;
  }

  orderMessage.value = "資料檢查通過，尚未送出訂單。";
  showOrderSummary.value = true;
}

function clearCart() {
  const confirmed = window.confirm("確定要清空購物車嗎？");

  if (!confirmed) {
    return;
  }

  cart.value = [];
}

//其中任何一份改變，就執行：orderMessage.value = "";
watch(
  [cart, diningType, tableNumber, pickupTime],
  () => {
    orderMessage.value = "";
    showOrderSummary.value = false;
  },
  { deep: true },
);
</script>

<template>
  <main>
    <h1>日常食堂</h1>

    <fieldset>
      <legend>用餐方式</legend>
      <label>
        <input
          type="radio"
          name="dining-type"
          value="takeout"
          v-model="diningType"
        />
        外帶
      </label>

      <label>
        <input
          type="radio"
          name="dining-type"
          value="dine-in"
          v-model="diningType"
        />
        內用
      </label>

      <div v-if="diningType === 'dine-in'">
        <label for="table-number">內用桌號</label>
        <select
          id="table-number"
          v-model="tableNumber"
        >
          <option value="">請選擇桌號</option>
          <option value="1">1 號桌</option>
          <option value="2">2 號桌</option>
          <option value="3">3 號桌</option>
        </select>
      </div>
      <div v-if="diningType === 'takeout'">
        <label for="pickup-time">取餐時間</label>

        <select
          id="pickup-time"
          v-model="pickupTime"
        >
          <option value="asap">儘快取餐</option>
          <option value="30">30 分鐘後</option>
          <option value="60">60 分鐘後</option>
        </select>
      </div>
    </fieldset>

    <h2>餐點清單</h2>
    <label for="meal-category">餐點分類</label>

    <select
      id="meal-category"
      v-model="selectedCategory"
    >
      <option value="all">全部</option>
      <option value="main">主餐</option>
      <option value="snack">點心</option>
      <option value="drink">飲料</option>
    </select>

    <p v-if="filteredMeals.length === 0">
      這個分類目前沒有餐點，請看看其他分類。
    </p>

    <div class="meal-grid">
      <MealCard
        v-for="meal in filteredMeals"
        :key="meal.id"
        :name="meal.name"
        :price="meal.price"
        :description="meal.description"
        :is-available="meal.isAvailable"
        :quantity="quantities[meal.id]"
        :max-quantity="maxQuantity"
        @increase="increaseMealQuantity(meal.id)"
        @decrease="decreaseMealQuantity(meal.id)"
        @add-to-cart="addToCart(meal)"
      />
    </div>

    <section>
      <h2>購物車</h2>
      <p>共 {{ cartItemCount }} 份餐點</p>
      <button
        type="button"
        :disabled="cart.length === 0"
        @click="clearCart"
      >
        清空購物車
      </button>
      <p v-if="cart.length === 0">尚未加入餐點。</p>
      <ul>
        <li
          v-for="item in cart"
          :key="item.mealId"
        >
          {{ item.name }}x{{ item.quantity }}:NT${{
            item.price * item.quantity
          }}
          <button
            type="button"
            @click="increaseCartQuantity(item.mealId)"
          >
            +
          </button>
          <button
            type="button"
            @click="decreaseCartQuantity(item.mealId)"
            :disabled="item.quantity <= 1"
          >
            -
          </button>
          <button
            type="button"
            @click="removeFromCart(item.mealId)"
          >
            移除
          </button>
        </li>
      </ul>
      <CartTotal
        label="購物車合計"
        :total="cartTotal"
      />
      <button
        type="button"
        @click="validateOrder"
      >
        確認訂單
      </button>

      <p role="status">{{ orderMessage }}</p>
    </section>

    <OrderSummary
      v-if="showOrderSummary"
      :dining-type="diningType"
      :table-number="tableNumber"
      :pickup-time-text="pickupTime"
      :items="cart"
      :total="cartTotal"
    />
  </main>
</template>

<style scoped src="./styles/meal-card.css"></style>
