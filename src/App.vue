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
const selectedCategory = ref("all");
const selectedSweetness = ref("regular");
const orderDialog = ref(null);
const customerName = ref("");
const customerPhone = ref("");
const dialogMessage = ref("");

function submitOrder() {
  dialogMessage.value = "";

  if (diningType.value === "dine-in") {
    if (tableNumber.value === "") {
      dialogMessage.value = "請選擇桌號";
      return;
    }
  } else {
    if (customerName.value.trim() === "") {
      dialogMessage.value = "請填寫取餐人姓名";
      return;
    }

    const phone = customerPhone.value.trim();

    if (phone === "") {
      dialogMessage.value = "請填寫聯絡手機";
      return;
    }

    if (!/^09[0-9]{8}$/.test(phone)) {
      dialogMessage.value = "請填寫 09 開頭的 10 碼手機號碼，不含空格或連字號";
      return;
    }
  }

  dialogMessage.value = "資料確認完成，目前尚未送出訂單。";
}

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

const sweetnessLabels = {
  regular: "正常糖",
  half: "半糖",
  none: "無糖",
};

watch(
  [customerName, customerPhone, diningType, tableNumber, pickupTime],
  () => {
    dialogMessage.value = "";
  },
);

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
        typeof item.cartKey === "string" &&
        typeof item.mealId === "string" &&
        typeof item.name === "string" &&
        Number.isFinite(item.price) &&
        item.price >= 0 &&
        Number.isInteger(item.quantity) &&
        item.quantity >= 1 &&
        (item.sweetness === null ||
          ["regular", "half", "none"].includes(item.sweetness)) &&
        item.cartKey === JSON.stringify([item.mealId, item.sweetness])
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

  const sweetness = meal.hasSweetness ? selectedSweetness.value : null;

  const cartKey = JSON.stringify([meal.id, sweetness]);
  const selectedQuantity = quantities.value[meal.id];

  const existingItem = cart.value.find((item) => {
    return item.cartKey === cartKey;
  });

  if (existingItem) {
    existingItem.quantity += selectedQuantity;
  } else {
    cart.value.push({
      cartKey,
      mealId: meal.id,
      name: meal.name,
      price: meal.price,
      quantity: selectedQuantity,
      sweetness,
    });
  }
}

function increaseCartQuantity(cartKey) {
  const cartItem = cart.value.find((item) => {
    return item.cartKey === cartKey;
  });

  if (!cartItem) {
    return;
  }

  cartItem.quantity += 1;
}

function decreaseCartQuantity(cartKey) {
  const cartItem = cart.value.find((item) => {
    return item.cartKey === cartKey;
  });

  if (!cartItem || cartItem.quantity <= 1) {
    return;
  }

  cartItem.quantity -= 1;
}

function removeFromCart(cartKey) {
  cart.value = cart.value.filter((item) => {
    return item.cartKey !== cartKey;
  });
}

function validateOrder() {
  dialogMessage.value = "";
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

  orderDialog.value.showModal();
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
  },
  { deep: true },
);
</script>
<template>
  <main>
    <h1>日常食堂</h1>

    <!-- 標題與分類移到左右兩欄外面 -->
    <div class="menu-toolbar">
      <h2 id="menu-title">餐點清單</h2>

      <div class="category-filter">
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
      </div>
    </div>

    <!-- 左側菜單、右側購物車 -->
    <div class="ordering-layout">
      <section
        class="menu-panel"
        aria-labelledby="menu-title"
      >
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
            :has-sweetness="meal.hasSweetness"
            :sweetness="selectedSweetness"
            @change-sweetness="selectedSweetness = $event"
            :is-available="meal.isAvailable"
            :quantity="quantities[meal.id]"
            :max-quantity="maxQuantity"
            @increase="increaseMealQuantity(meal.id)"
            @decrease="decreaseMealQuantity(meal.id)"
            @add-to-cart="addToCart(meal)"
          />
        </div>
      </section>

      <section
        class="cart-panel"
        aria-labelledby="cart-title"
      >
        <h2 id="cart-title">購物車</h2>
        <p>共 {{ cartItemCount }} 份餐點</p>

        <p v-if="cart.length === 0">尚未加入餐點。</p>

        <ul class="cart-list">
          <li
            v-for="item in cart"
            :key="item.cartKey"
            class="cart-item"
          >
            <p class="cart-item-text">
              {{ item.name }}
              <span v-if="item.sweetness">
                （{{ sweetnessLabels[item.sweetness] }}） </span
              >× {{ item.quantity }}： NT${{ item.price * item.quantity }}
            </p>

            <div class="cart-item-actions">
              <button
                type="button"
                :aria-label="`增加一份${item.name}`"
                @click="increaseCartQuantity(item.cartKey)"
              >
                +
              </button>

              <button
                type="button"
                :aria-label="`減少一份${item.name}`"
                :disabled="item.quantity <= 1"
                @click="decreaseCartQuantity(item.cartKey)"
              >
                -
              </button>

              <button
                type="button"
                :aria-label="`移除${item.name}`"
                @click="removeFromCart(item.cartKey)"
              >
                移除
              </button>
            </div>
          </li>
        </ul>

        <CartTotal
          label="購物車合計"
          :total="cartTotal"
        />

        <div class="cart-actions">
          <button
            class="checkout-button"
            type="button"
            @click="validateOrder"
          >
            確認訂單
          </button>

          <button
            class="clear-cart-button"
            type="button"
            :disabled="cart.length === 0"
            @click="clearCart"
          >
            清空購物車
          </button>
        </div>

        <p
          class="order-message"
          role="status"
        >
          {{ orderMessage }}
        </p>
      </section>
    </div>

    <!-- 訂單摘要 -->
    <dialog
      ref="orderDialog"
      class="order-dialog"
      aria-labelledby="order-dialog-title"
    >
      <button
        type="button"
        @click="orderDialog.close()"
      >
        返回修改
      </button>
      <h2 id="order-dialog-title">請確認訂單</h2>
      <!-- 用餐方式 -->
      <fieldset class="dining-panel">
        <legend>用餐方式</legend>

        <label class="dining-option">
          <input
            type="radio"
            name="dining-type"
            value="takeout"
            v-model="diningType"
          />
          外帶
        </label>

        <label class="dining-option">
          <input
            type="radio"
            name="dining-type"
            value="dine-in"
            v-model="diningType"
          />
          內用
        </label>

        <div
          v-if="diningType === 'dine-in'"
          class="dining-field"
        >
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

        <div
          v-if="diningType === 'takeout'"
          class="dining-field"
        >
          <label for="pickup-time">取餐時間</label>

          <select
            id="pickup-time"
            v-model="pickupTime"
          >
            <option value="asap">儘快取餐</option>
            <option value="30">30 分鐘後</option>
            <option value="60">60 分鐘後</option>
          </select>

          <label for="customer-name">取餐人姓名</label>
          <input
            id="customer-name"
            type="text"
            autocomplete="name"
            maxlength="50"
            v-model="customerName"
          />

          <label for="customer-phone">聯絡電話</label>
          <input
            id="customer-phone"
            type="tel"
            autocomplete="tel"
            v-model="customerPhone"
          />
          <p>請輸入 09 開頭的 10 碼手機號碼，不含空格或連字號。</p>
        </div>
      </fieldset>

      <OrderSummary
        :dining-type="diningType"
        :table-number="tableNumber"
        :pickup-time-text="pickupTimeText"
        :items="cart"
        :total="cartTotal"
      />
      <p role="status">{{ dialogMessage }}</p>

      <button
        class="checkout-button"
        type="button"
        @click="submitOrder"
      >
        送出訂單
      </button>
    </dialog>
  </main>
</template>

<style scoped src="./styles/meal-card.css"></style>
