# MERN E-Commerce Platform

A full-stack e-commerce web application built with the **MERN** stack (**MongoDB**, **Express.js**, **React**, and **Node.js**). It features a customer storefront with product search, category filtering, and shopping cart functionality, alongside an admin dashboard for managing products, categories, orders, and users.

---

## Features

- **Product Catalog & Search:** Browse products by category, brand, price range, and ratings with keyword search.
- **Shopping Cart & Checkout:** Persistent cart state, quantity updates, and streamlined checkout flow.
- **User Authentication & Authorization:** JWT-based authentication with role-based access control (`Customer` and `Admin`).
- **Admin Dashboard:** Create, update, and delete products, categories, and brands, and manage customer orders.
- **RESTful API Architecture:** Modular Express.js backend with structured controllers, models, and middleware.

---

## Tech Stack

- **Frontend:** React, Redux, React Router, Axios
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Mongoose ODM)
- **Authentication:** JSON Web Tokens (JWT), bcrypt

---

## Project Structure

```text
mern-ecommerce/
├── client/             # React frontend application
├── server/             # Express.js & MongoDB backend API
├── docker-compose.yml  # Containerized local development setup
└── package.json        # Root scripts for running client and server concurrently