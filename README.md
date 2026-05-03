# Full-Stack E-Commerce App

A modern, full-stack e-commerce application built with the MERN stack (MongoDB, Express.js, React, Node.js), Redis, and Stripe for payments.

## Features

*   **User Authentication & Authorization**: Secure signup, login, and robust protection using JSON Web Tokens (JWT) and Redis for session management.
*   **Product Management**: Browse products by category, view featured products, and get recommendations.
*   **Admin Dashboard**: Dedicated admin area for managing products (CRUD operations) and viewing analytics.
*   **Shopping Cart**: Fully functional cart system with state management using Zustand.
*   **Secure Checkout & Payments**: Integration with Stripe for secure payment processing.
*   **Responsive Design**: Beautiful and responsive UI built with Tailwind CSS and Framer Motion.
*   **Cloud Storage**: Integration with Cloudinary for product image hosting.

## Tech Stack

### Frontend
*   React 19
*   Vite
*   Tailwind CSS v4
*   Zustand (State Management)
*   React Router
*   Stripe.js
*   Framer Motion
*   Axios

### Backend
*   Node.js & Express.js
*   MongoDB (Mongoose)
*   Redis (Upstash)
*   Stripe API
*   Cloudinary
*   JWT (JSON Web Tokens)
*   Bcryptjs

## Prerequisites

Make sure you have the following installed on your machine:
*   [Node.js](https://nodejs.org/en/)
*   [MongoDB](https://www.mongodb.com/) (Local or Atlas)
*   Redis instance (e.g., [Upstash](https://upstash.com/))
*   [Stripe Account](https://stripe.com/)
*   [Cloudinary Account](https://cloudinary.com/)

## Environment Variables

Create a `.env` file in the root directory and add the following variables:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
UPSTASH_REDIS_URL=your_upstash_redis_url

# Stripe
STRIPE_SECRET_KEY=your_stripe_secret_key

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# JWT
JWT_SECRET=your_jwt_secret
```

## Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/ecommercestore.git
    cd ecommercestore
    ```

2.  **Install dependencies for the backend:**
    ```bash
    npm install
    ```

3.  **Install dependencies for the frontend:**
    ```bash
    cd frontend
    npm install
    cd ..
    ```

4.  **Run the development server:**
    ```bash
    npm run dev
    ```
    This will start both the backend server (on `http://localhost:5000`) and the Vite development server for the frontend (which proxies API requests to the backend). Note: use the dev script.

## Scripts

*   `npm run dev`: Starts the backend server using nodemon. (Note: Run the dev script in the `frontend` folder separately to start the React app in development mode, or use a tool like `concurrently` if configured).
*   `npm start`: Starts the backend server using node.
*   `npm run build`: Installs all dependencies and builds the React frontend for production.

## License

This project is licensed under the ISC License.
