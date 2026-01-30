# 🐾 Pet Shelter 

A pet adoption platform built with the MERN stack (MongoDB, Express, React, Node.js). It allows users to add pets to a shelter, view pet details, update information, and adopt pets.


# Features

-*Add Pets* - Submit new pets to the shelter 
-*View All Pets* - Browse all available pets
-*Pet Details* - View comprehensive information about each pet
-*Edit Pets* - Update pet information 
-*Adopt Pets* - Removes pets from the database when they find a home
-*Like System* - Show love to pets with by pressing the like button
-*Real-time Validation* - Form validation with helpful error messages
-*Toast Notifications* - Success or error notifications for user actions
-*Responsive Design* - Works on desktop, tablet, and mobile devices

## Technologies Used

# Frontend
-*React* - UI library
-*React Router* - Client-side routing
-*Axios* - HTTP requests
-*CSS3* - Custom styling with animations

# Backend
-**Node.js* - Runtime environment
-*Express.js* - Web framework
-*MongoDB* - NoSQL database
-*Mongoose* - ODM for MongoDB

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14 or higher)
- **npm** or **yarn**
- **MongoDB** (running locally on port 27017)

# Project Structure

```
pet-shelter
├─ client                # React frontend
│   ├─ public
│   ├─ src
│   │   ├─ Components
│   │   │   ├─ Main.js        - Home page with pet list
│   │   │   ├─ Form.js        - Add new pet form
│   │   │   ├─ Edit.js        - Edit pet form
│   │   │   └──Details.js      -Pet details page
│   │   ├─ App.js
│   │   ├─ App.css            - Main stylesheet
│   │   └─ index.js
│   └─ package.json
│
└─ server                 -Node/Express backend
    ├─ Configure
    │   └─ exam.config.js      -MongoDB connection
    ├─ Controllers
    │   └─ exam.controllers.js  -Business logic
    ├─ Model
    │   └─ exam.model.js      -Mongoose schema
    ├─ Routes
    │   └─ exam.routes.js      -API endpoints
    ├─ server.js               -Entry point
    └─ package.json
```
