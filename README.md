# 🍔 Food App - Frontend

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![React](https://img.shields.io/badge/Frontend-React-blue)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6)](https://www.typescriptlang.org/)
[![TailwindCSS](https://img.shields.io/badge/Styling-TailwindCSS-06B6D4)](https://tailwindcss.com/)
[![shadcn/ui](https://img.shields.io/badge/UI-shadcn%2Fui-000000)](https://ui.shadcn.com/)
[![Auth0](https://img.shields.io/badge/Auth-Auth0-orange)](https://auth0.com/)
[![Stripe](https://img.shields.io/badge/Payments-Stripe-635BFF)](https://stripe.com/)
[![Cloudinary](https://img.shields.io/badge/Images-Cloudinary-blue)](https://cloudinary.com/)

This is the **frontend** of the Food App, built with **React, TypeScript, TailwindCSS, and shadcn/ui**.  
It communicates with the backend API for authentication, orders, menu items, and payments.

---

## 🚀 Tech Stack

- **React + TypeScript** – Core UI framework
- **Vite** – Build tooling and dev server
- **Tailwind CSS** – Utility-first CSS framework
- **shadcn/ui** – Accessible UI components
- **React Hook Form** – Form handling and validation
- **Auth0** – Authentication & Authorization
- **Stripe** – Payments integration
- **Cloudinary** – Image management

---

## 📂 Project Structure

```
src/
├─ components/ # UI components
├─ pages/ # Page-level views (Menu, Checkout, Orders, etc.)
├─ hooks/ # Custom React hooks
├─ utils/ # Helpers & utilities
├─ services/ # API calls to backend
└─ main.tsx # App entry point
```

---

## ⚙️ Setup & Installation

1. Clone the repo:
  ```bash
  git clone https://github.com/ansonne/food-app-frontend.git
  cd food-app-frontend
  ```
2. Install dependencies:
  ```bash
  npm install
  ```
3. Create `.env` file (see `.env.example`):
  ```bash
  VITE_API_URL=http://localhost:7000
  VITE_AUTH0_DOMAIN=auth0-domain
  VITE_AUTH0_CLIENT_ID=auth0-client-id
  VITE_STRIPE_PUBLIC_KEY=stripe-key
  VITE_CLOUDINARY_URL=cloudinary-url
  ```
4. Start development server:
  ```bash
  npm run dev
  ```

---

## 📦 Build

To build for production:
  ```bash
  npm run build
  ```

---

## 🔑 Features

- Browse restaurants & menus
- Add to cart, update quantities
- Secure checkout with Stripe
- User authentication via Auth0
- Image storage with Cloudinary
- Responsive design with Tailwind + shadcn

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.