# 🏝️ Far Away - Travel Packing List

A simple and interactive Travel Packing List app built with **React** to help users organize and track items for their trips.

---

## 🚀 Live Demo

👉 [View Live Demo](https://travel-list-3wnfaxdk1-bahaamedhat1s-projects.vercel.app/)

---

## 📸 Preview

![App Preview](./public/preview.png)

---

## 🚀 Features

- ➕ Add items with quantity
- ✅ Mark items as packed / unpacked
- ❌ Delete individual items
- 🧹 Clear the entire list
- 🔄 Sort items by:
  - Input order
  - Description
  - Packed status

- 📊 Live statistics showing packing progress

---

## 🛠️ Tech Stack

- React (useState)
- JavaScript (ES6+)
- CSS

---

## 📂 Project Structure

```
src/
│── App.js
│── Form.js
│── PackingList.js
│── Item.js
│── Stats.js
│── Logo.js
```

---

## ⚙️ How It Works

- State is managed in `App.js`
- Components communicate via props:
  - `Form` → adds items
  - `PackingList` → displays & manages items
  - `Stats` → shows progress

- Each item has the following structure:

```js
{
  (id, description, quantity, packed);
}
```

---

## ▶️ Getting Started

```bash
npm install
npm start
```

---

## 👨‍💻 Author

- GitHub: [BahaaMedhat1](https://github.com/BahaaMedhat1)
- LinkedIn: [Bahaa Wanas](https://www.linkedin.com/in/bahaa-wanas)
