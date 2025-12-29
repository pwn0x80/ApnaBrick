# ApnaBrick 🧱

**ApnaBrick** is a full-stack building material selling application designed to simplify the buying and selling of construction materials. The application is built using **React** for the frontend and **Express.js + TypeScript** for the backend, with MongoDB as the database.

---

## Table of Contents

- [Features](#features)  
- [Tech Stack](#tech-stack)  
- [Folder Structure](#folder-structure)  
- [Installation](#installation)  
- [Running the Application](#running-the-application)  

---

## Features

- Browse and search building materials.  
- Add products to cart and manage orders.  
- User authentication and authorization.  
- Admin dashboard to manage products and orders.  
- Responsive UI using TailwindCSS.  
- Real-time notifications for orders.  

---

## Tech Stack

**Frontend:**  
- React 18  
- Redux Toolkit  
- React Router DOM  
- Tailwind CSS  
- Axios  
- Framer Motion  

**Backend:**  
- Express.js + TypeScript  
- MongoDB + Mongoose  
- JWT Authentication  
- Multer (for image uploads)  
- Cors, dotenv, body-parser  

---

## Folder Structure

```text
├── backend
│   ├── Dockerfile
│   ├── mvnw
│   ├── mvnw.cmd
│   ├── pom.xml
│   ├── README.md
│   └── src
│       ├── main
│       │   ├── java
│       │   │   └── com
│       │   │       └── example
│       │   │           └── todobackend
│       │   │               ├── config
│       │   │               │   └── CorsConfig.java
│       │   │               ├── controller
│       │   │               │   └── TaskController.java
│       │   │               ├── exception
│       │   │               │   └── GlobalExceptionHandler.java
│       │   │               ├── model
│       │   │               │   └── Task.java
│       │   │               ├── repository
│       │   │               │   └── TaskRepository.java
│       │   │               ├── service
│       │   │               │   ├── TaskHandler.java
│       │   │               │   └── TaskService.java
│       │   │               └── TodobackendApplication.java
│       │   └── resources
│       │       ├── application.properties
│       │       └── application.yml
│       └── test
│           └── java
│               └── com
│                   └── example
│                       └── todobackend
│                           └── TodobackendApplicationTests.java
├── frontend
│   ├── package.json
│   ├── package-lock.json
│   ├── public
│   │   ├── background.png
│   │   ├── favicon.ico
│   │   ├── index.html
│   │   ├── logo192.png
│   │   ├── logo512.png
│   │   ├── manifest.json
│   │   ├── _redirects
│   │   └── robots.txt
│   ├── README.md
│   ├── src
│   │   ├── App.test.tsx
│   │   ├── App.tsx
│   │   ├── components
│   │   │   ├── Card
│   │   │   │   └── Card.tsx
│   │   │   ├── NavBar
│   │   │   │   └── SideNavbar.tsx
│   │   │   └── TaskFilter
│   │   │       └── TaskFilter.tsx
│   │   ├── index.css
│   │   ├── index.tsx
│   │   ├── logo.svg
│   │   ├── pages
│   │   │   ├── AddTask
│   │   │   │   └── AddTask.tsx
│   │   │   ├── TaskDetails
│   │   │   │   └── TaskDetails.tsx
│   │   │   ├── TaskList
│   │   │   │   └── TaskList.tsx
│   │   │   └── UpdateTask
│   │   │       └── UpdateTask.tsx
│   │   ├── react-app-env.d.ts
│   │   ├── reportWebVitals.ts
│   │   ├── setupTests.ts
│   │   └── utils
│   │       └── icons
│   │           ├── icons.tsx
│   │           └── index.tsx
│   ├── tailwind.config.js
│   └── tsconfig.json
└── README.md

34 directories, 47 files
```
## Installation
Backend

`cd backend
npm install`

Frontend

`cd frontend`

`npm install`

## Running the Application

Backend (Development)

`npm run start:dev`

Frontend (Development)

`npm start`


Open http://localhost:3000
 to view the frontend.
