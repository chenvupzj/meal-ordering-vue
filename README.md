# 日常食堂｜Vue 點餐系統

以 Vue 3 製作的前端點餐介面練習專案。使用者可以瀏覽餐點、選擇數量與飲料甜度、管理購物車，並在確認訂單時填寫內用或外帶資訊。

![系統畫面](docs/images/系統畫面圖.png)

## 功能

- 依餐點分類篩選主餐、點心與飲料。
- 調整餐點數量，並將餐點加入購物車。
- 飲料可選擇正常糖、半糖或無糖；不同甜度會分開列在購物車。
- 查看購物車品項、小計與總金額，可增減數量、移除品項或清空購物車。
- 購物車內容會儲存在瀏覽器的 `localStorage`，重新整理頁面後仍可保留。
- 確認訂單時可選擇內用或外帶，並填寫桌號或取餐資訊。
- 檢查餐點供應狀態、必填欄位及手機號碼格式。

## 使用技術

- Vue 3（Composition API、`<script setup>`）
- JavaScript、HTML、CSS
- Vite
- 瀏覽器 `localStorage`

## 環境需求

- Node.js
- npm

## 安裝與啟動

```bash
git clone <repository-url>
cd meal-ordering-vue
npm install
npm run dev
```

啟動後，依終端機顯示的網址在瀏覽器開啟網站，通常是 `http://localhost:5173`。

## 其他指令

```bash
# 建置正式版檔案
npm run build

# 在本機預覽正式版建置結果
npm run preview
```

## 專案結構

```text
src/
├── components/
│   ├── CartTotal.vue       # 金額顯示
│   ├── MealCard.vue        # 餐點卡片與操作
│   └── OrderSummary.vue    # 訂單明細
├── data/
│   └── meals.js            # 餐點展示資料
├── styles/
│   └── meal-card.css       # 餐點卡片樣式
├── App.vue                 # 點餐頁面與主要狀態、操作邏輯
├── main.js                 # Vue 應用程式入口
└── style.css               # 全站樣式
```

## 系統流程圖

```mermaid
flowchart TD
    A[瀏覽餐點] --> B[篩選分類／選擇數量與甜度]
    B --> C[加入購物車]
    C --> D[更新購物車並儲存至 localStorage]
    D --> E{確認訂單}
    E -->|購物車為空或有停售餐點| F[顯示提示訊息]
    F --> A
    E -->|餐點可訂購| G[開啟訂單確認視窗]
    G --> H{選擇用餐方式}
    H -->|內用| I[選擇桌號]
    H -->|外帶| J[填寫取餐時間、姓名與手機]
    I --> K[送出前檢查資料]
    J --> K
    K -->|資料不完整或格式錯誤| L[顯示錯誤訊息並修改]
    L --> G
    K -->|資料正確| M[顯示確認完成訊息]
    M --> N[流程結束：尚未建立或傳送訂單]
```

## 訂單資料說明

目前餐點資料寫在 `src/data/meals.js`，購物車只儲存在目前瀏覽器的 `localStorage`。專案沒有串接後端或資料庫，因此不同裝置或瀏覽器之間不會共用購物車資料。

「送出訂單」目前會檢查填寫資料並顯示確認訊息，不會真的建立或傳送訂單。金流、庫存扣減、訂單管理與店家後台尚未實作。
