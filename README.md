# PlotNest – Real Estate Plot Management Platform

**PlotNest** is a full-stack web application designed to simplify real estate plot management. It provides a seamless platform for buyers, sellers, dealers, and admins to interact, manage plot listings, handle inquiries, and facilitate transactions in the real estate and construction industry.


---

## 📑 Table of Contents
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
  - [Available Scripts](#available-scripts)
- [Contributing](#contributing)


---

## 🚀 Key Features
- **User Authentication**: Secure login and registration with role-based access for buyers, sellers, dealers, and admins.

- **Plot Management**: Create, view, and browse plots with advanced search and filtering options.

- **Inquiry & Booking System**: Instantly book visits and manage inquiries for seamless transactions.

 - **Dealer Matchmaking**: Assign trusted dealers to plots for handling buyer interactions and deal closure.

- **Admin Dashboard**: Manage users, verify sellers, assign dealers, and track platform activity.

- **Plot Timeline Tracker**: View real-time plot activity including inquiries, visits, and status updates.

- **Seller Verification Badge**: Build trust with admin-approved verified seller indicators.

- **Real-Time Chat**: Communicate instantly between buyers, sellers, and dealers during negotiations.

- **esponsive Design**: Mobile-friendly, modern UI for consistent experience across all devices.

- **Secure Access Control**: Role-based permissions and protected routes to ensure data privacy.

---

## 🛠️ Technology Stack
### Frontend
- **React**: Dynamic and interactive user interface.
- **Vite**: Fast, modern build tool for optimized development.
- **Tailwind CSS**: Utility-first CSS framework for responsive, modern designs.
- **React Router**: Client-side routing for seamless navigation.
- **Axios**: Promise-based HTTP client for API communication.
- **React Icons**: Lightweight icon library for enhanced UI.

### Backend
- **Node.js**: Scalable server-side runtime environment.
- **Express**: Minimal and flexible web application framework.

### Database
- **MongoDB**: NoSQL database for flexible, scalable data storage (configurable for other databases as needed).

---

## 🏁 Getting Started
Follow these steps to set up and run PlotNest locally.

### Prerequisites
Ensure the following are installed:
- **Node.js** (v16 or higher)
- **MongoDB** (local or cloud instance, e.g., MongoDB Atlas)
- **npm** or **yarn** (package managers)
- A modern web browser

 ### Installation

1. **Clone the Repository**

```bash
git clone https://github.com/ritesh6569/PLOTNEST.git
cd plotnest
```

2. **Install Frontend Dependencies**

```bash
cd client
npm install
```

3. **Install Backend Dependencies**

```bash
cd ../server
npm install
```

4. **Configure Environment Variables**

Create a `.env` file in the server directory and add the following variables:

```
MONGO_URI=your_mongodb_connection_string
PORT=5000
JWT_SECRET=your_secret_key
```

---

## ▶️ Running the Application

Start the backend server:

```bash
cd server
npm start
```

Start the frontend application:

```bash
cd client
npm run dev
```

The application will run at:

```
http://localhost:5173
```

---

## 📜 Available Scripts

In the project directory, you can run:

### `npm run dev`
Runs the frontend in development mode using Vite.

### `npm start`
Starts the backend server.

### `npm run build`
Builds the frontend application for production.

### `npm run preview`
Previews the production build locally.

---

## 🤝 Contributing

Contributions are welcome! Follow these steps to contribute:

1. **Fork the repository**
2. **Clone your forked repository**

```bash
git clone https://github.com/your-username/PLOTNEST.git
```

3. **Create a new branch**

```bash
git checkout -b feature-name
```

4. **Make your changes and commit**

```bash
git commit -m "Added new feature"
```

5. **Push the changes**

```bash
git push origin feature-name
```

6. **Create a Pull Request**

---
<img width="1917" height="1070" alt="Screenshot 2026-07-15 111402" src="https://github.com/user-attachments/assets/0854eb9b-7148-498c-94ea-eff27647a0f2" />
<img width="1917" height="1068" alt="Screenshot 2026-07-15 111410" src="https://github.com/user-attachments/assets/5d5b5d60-93b7-4d17-9435-a480143dc7b2" />
<img width="1917" height="1078" alt="Screenshot 2026-07-15 111433" src="https://github.com/user-attachments/assets/ec1b0394-81a9-40b0-add1-7122726c2f80" />
<img width="1917" height="1077" alt="Screenshot 2026-07-15 111536" src="https://github.com/user-attachments/assets/05c299e5-94c6-4d22-8c5f-d5c509a7bd4a" />

⭐ If you find this project helpful, please consider giving it a star on GitHub!
