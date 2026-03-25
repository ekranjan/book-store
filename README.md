# book-store Ecommerce Frontend

A scalable frontend architecture for a **Book E-commerce Store** built using **TypeScript** and ***React***.

This project demonstrates real-world frontend design patterns used in modern applications, including:

- Component-driven architecture
- API integration (REST & GraphQL)
- Cart state management
- Filters & search
- Scalable folder structure

---

## 🚀 Features

- 📖 Browse books with pagination
- 🔎 Filter by category, price, rating, search
- 🛒 Add / remove / update cart items
- ⚡ Real-time UI updates
- 🔌 API integration ready
- 🧠 Clean and scalable TypeScript interfaces

---

## 🧱 Tech Stack

- TypeScript
- React (extendable)
- Fetch API / GraphQL
- useState / useReducer

---

## 📂 Project Structure

src/
│── models/ # TypeScript interfaces
│── api/ # API calls
│── state/ # Cart & filter logic
│── components/ # UI components
│── pages/ # Screens (Home, Cart, etc.)
│── utils/ # Helpers


---

## 🧠 Data Models e.g.

### Book
```ts
interface Book {
  id: string;
  title: string;
  author: string;
  price: number;
  rating: number;
  category: string;
  tags: string[];
  coverImage: string;
  stock: number;
}
