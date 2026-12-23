🚗 **TAJ TRAVELS – Vehicle Rental Management System**

A React-based Vehicle Rental Management System designed to make vehicle browsing and booking simple and convenient. Users can explore available vehicles, manage their wishlists, book vehicles, and track their booking history. Admins can manage vehicle listings and monitor bookings.

🌟 **Features**

👤 **User Features**

User Registration and Login.

User authentication and session management.

Browse available vehicles.

View detailed vehicle information.

Add or remove vehicles from the wishlist.

Book vehicles by selecting pickup and return dates.

View personal booking history.

Logout functionality.

🔐 **Admin Features**

Admin-specific access and functionalities.

Add new vehicles.

Edit existing vehicle details.

Manage vehicle listings.

View all customer bookings.

🎨 **UI Features**

Responsive and user-friendly interface.

Navigation using React Router.

Toast notifications for user feedback.

Dynamic wishlist and booking counts.

🛠️ **Technologies Used**

Technology

Purpose

React.js

Frontend development

JavaScript

Application logic

HTML5

Page structure

CSS3

Styling and responsive design

Redux Toolkit

State management

React Router DOM

Navigation and routing

Axios

API requests

JSON Server

Mock REST API

React Toastify

Notifications

📂 **Project Structure**

vehicle_rental/
│
├── public/
│
├── src/
│   ├── components/
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Vehicles.jsx
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Wishlist.jsx
│   │   └── MyBookings.jsx
│   │
│   ├── redux/
│   │   └── slices/
│   │
│   ├── services/
│   │   └── api.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── db.json
├── package.json
└── README.md

Note: Update the folder structure above if your actual project structure differs.

⚙️ Installation and Setup

1. Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the Project Directory

cd vehicle_rental

3. Install Dependencies

npm install

4. Start the JSON Server

npx json-server --watch db.json --port 3000

5. Start the React Application

npm run dev

Open your browser and visit:

http://localhost:5173

🔑**User Roles**

User:

Register and log in.

Browse and book vehicles.

Manage wishlist.

Track booking history.

Admin:

Add and update vehicle information.

Manage vehicle listings.

View all bookings.

🚀 **Future Enhancements**

Online payment gateway integration.

Advanced vehicle search and filtering.

Real-time vehicle availability.

Booking cancellation functionality.

Customer reviews and ratings.

Deployment with a production backend.

👨‍💻 **Developer**

Manoj Kumar

GitHub: koppisettimanoj26-lang

⭐ If you find this project useful, consider giving it a star!
