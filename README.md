# TAJ TRAVELS
### Vehicle Rental Management System

TAJ TRAVELS is a React-based Vehicle Rental Management System designed to simplify vehicle browsing, wishlist management, and rental booking operations through an interactive web application.

The application provides a platform where users can explore available vehicles, view vehicle details, manage their wishlists, and track their booking history.

It also includes administrative functionalities that allow administrators to manage vehicle listings and monitor customer bookings.

The project focuses on building a modular frontend application using React, Redux Toolkit, React Router, and API integration.

---

## 1. Problem Statement

Traditional vehicle rental processes often involve manual booking procedures, limited access to vehicle information, and difficulties in managing customer reservations.

Customers may find it difficult to explore available vehicles, compare rental prices, and maintain their booking information in one place.

Similarly, administrators need an organized interface to manage vehicle listings and monitor customer bookings.

These challenges create an opportunity to develop a centralized frontend application that simplifies vehicle exploration and rental management.

## 2. Proposed Solution

TAJ TRAVELS provides an interactive web interface that brings essential vehicle rental operations into a single application.

Users can register, log in, browse available vehicles, view vehicle details, add vehicles to their wishlists, and make rental bookings by selecting pickup and return dates.

Administrators can access dedicated interfaces to add new vehicles, update existing vehicle information, and view customer bookings.

The application is developed using React.js with Redux Toolkit for centralized state management, React Router for navigation, and Axios for API communication.

The objective is to deliver a user-friendly and organized vehicle rental experience through a responsive frontend application.

---

## 3. Key Features

### User Management
- User registration and login.
- User session management.
- Role-based navigation.
- Logout functionality.

### Vehicle Exploration
- Browse available vehicles.
- View detailed vehicle information.
- Display vehicle rental prices.
- Navigate between vehicle listings and detail pages.

### Booking Management
- Select pickup and return dates.
- Calculate rental duration.
- Calculate total rental amount.
- Create vehicle bookings.
- View personal booking history.
- Display booking information based on user roles.

### Wishlist Management
- Add vehicles to the wishlist.
- Remove vehicles from the wishlist.
- Maintain user-specific wishlist information.
- Display dynamic wishlist counts.

### Admin Management
- Add new vehicle listings.
- Edit existing vehicle information.
- Manage vehicle details.
- View customer booking records.
- Provide administrator-specific navigation and functionality.

### User Interface
- Component-based React architecture.
- Responsive page layouts.
- Interactive navigation.
- Toast notifications for user feedback.
- Dynamic rendering based on application state.

---

## 4. Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Builds reusable and interactive UI components. |
| JavaScript (ES6+) | Implements application logic and interactions. |
| HTML5 | Defines the structure of web pages. |
| CSS3 | Handles styling and responsive layouts. |
| Vite | Provides frontend development and build tooling. |

### State Management and Navigation

| Technology | Purpose |
|---|---|
| Redux Toolkit | Manages centralized application state. |
| React Router DOM | Handles client-side routing and navigation. |
| Session Storage | Maintains user session information. |

### API Integration and Notifications

| Technology | Purpose |
|---|---|
| Axios | Handles HTTP requests and API communication. |
| React Toastify | Displays notifications and application feedback. |
| JSON Server | Provides mock REST API functionality during frontend development. |

### Development Tools

| Tool | Purpose |
|---|---|
| Visual Studio Code | Code development and debugging. |
| Git | Version control. |
| GitHub | Source code hosting and project management. |
| npm | Package and dependency management. |

---

## 5. System Architecture

The application follows a component-based frontend architecture that separates UI components, application pages, state management, and API communication.

```text
                    USER / ADMIN
                         |
                         v
                   React Application
                         |
                         v
                  React Router DOM
                         |
              +----------+----------+
              |                     |
              v                     v
          User Pages            Admin Pages
              |                     |
              +----------+----------+
                         |
                         v
                   Redux Toolkit
                         |
                         v
                    API Services
                         |
                         v
                       Axios
                         |
                         v
                  REST API / JSON
                         |
                         v
                  Application Data
```

### Application Workflow

1. Users access the application through the React interface.
2. React Router manages navigation between application pages.
3. Users register or log in to access application functionalities.
4. Redux Toolkit manages shared application state.
5. Axios communicates with the configured REST API.
6. Users browse vehicles and manage their wishlists.
7. Customers submit booking information through the application.
8. Administrators manage vehicle listings and view booking records.

---

## 6. Core Application Workflows

### User Authentication

1. User navigates to the registration page.
2. User enters the required registration details.
3. Registration information is submitted through the API service.
4. The user completes the OTP verification workflow.
5. Verified users can log in.
6. User session information is maintained using session storage.
7. Users can log out to clear their active session.

### Vehicle Browsing

1. User opens the Vehicles page.
2. Available vehicle information is displayed.
3. User selects a vehicle.
4. The application navigates to the corresponding vehicle details page.
5. User can explore the vehicle information and rental price.

### Vehicle Booking

1. User selects a vehicle.
2. User enters pickup and return dates.
3. The application calculates the rental duration.
4. Total rental cost is calculated using the daily rental price.
5. Booking information is submitted.
6. The booking is displayed in the user's booking history.

### Wishlist Management

1. User selects a vehicle to add to the wishlist.
2. Wishlist state is updated.
3. The wishlist count is reflected in the navigation bar.
4. User can access the wishlist page.
5. User can remove previously added vehicles.

### Admin Management

1. Administrator logs in with an authorized account.
2. Admin-specific navigation options become available.
3. Administrator can add new vehicles.
4. Existing vehicle information can be edited.
5. Administrator can access customer booking records.

---

## 7. Project Folder Structure

The project is organized into reusable components, individual pages, Redux state management, and API service modules.

```text
vehicle_rental/
│
├── public/
│
├── src/
│   ├── components/
│   │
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
├── package.json
├── vite.config.js
└── README.md
```

*Note: This is a high-level representation. Actual project directories may vary.*

---

## 8. Installation and Local Setup

### Prerequisites

Install the following software:

- Node.js
- npm
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd vehicle_rental
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure API Services

Configure the API base URL in the API service file according to the REST API or mock API being used.

### Step 5: Start the Development Server

```bash
npm run dev
```

### Step 6: Access the Application

Open the URL displayed in the terminal.

Default Vite development URL:

```text
http://localhost:5173
```

### Step 7: Start the Mock API (If Using JSON Server)

Open another terminal in the project directory and run:

```bash
npx json-server --watch db.json --port 3000
```

The mock API will be available at:

```text
http://localhost:3000
```

---

## 9. Challenges and Lessons Learned

### State Management

**Challenge:** Maintaining consistent wishlist and booking information across multiple pages.

**Approach:** Used Redux Toolkit to manage shared application state and simplify state updates.

### Routing and Navigation

**Challenge:** Managing navigation between different user and administrator pages.

**Approach:** Implemented React Router DOM to organize application routes and provide role-based navigation.

### API Integration

**Challenge:** Handling API requests, responses, and validation errors from the frontend.

**Approach:** Used Axios to centralize API communication through a reusable service module.

### Authentication and Session Management

**Challenge:** Maintaining user login information and controlling access to different application features.

**Approach:** Implemented login and registration workflows with session storage and role-based frontend navigation.

### Booking Calculations

**Challenge:** Calculating rental duration and total booking cost based on selected dates.

**Approach:** Implemented JavaScript date calculations and dynamic rental amount calculations.

---

## 10. Current Limitations

- Vehicle availability is not synchronized in real time.
- Online payment functionality is not implemented.
- Advanced vehicle filtering can be improved.
- Booking cancellation and modification features can be extended.
- Frontend access restrictions should be supported by backend authorization.
- The application currently depends on the configured API or mock data service.

---

## 11. Future Improvements

- Integrate an online payment gateway.
- Implement real-time vehicle availability.
- Add advanced vehicle search and filtering.
- Introduce booking cancellation and modification.
- Add customer reviews and ratings.
- Improve the admin dashboard.
- Add vehicle comparison functionality.
- Deploy the application to a production environment.
- Improve frontend testing and performance.

---

## 12. Security Considerations

- Avoid storing passwords or sensitive credentials in frontend code.
- Keep API configuration separate from application components.
- Validate user inputs before submitting API requests.
- Protect administrative operations through backend authorization.
- Avoid exposing sensitive user information.
- Use HTTPS in production.
- Treat frontend role checks as a user-interface restriction, not a security boundary.

---

## 13. Project Status

**Status:** Frontend Development Completed

TAJ TRAVELS demonstrates the practical implementation of a vehicle rental frontend application using React.js.

The project covers component-based development, centralized state management, client-side routing, API integration, authentication workflows, wishlist management, and booking operations.

Future enhancements will focus on improving application functionality, user experience, and production readiness.

---

## 14. Author

**Manoj Kumar**

GitHub: [koppisettimanoj26-lang](https://github.com/koppisettimanoj26-lang)

**Project:** TAJ TRAVELS – Vehicle Rental Management System

---

*Developed to demonstrate practical frontend development skills using React.js, Redux Toolkit, React Router, JavaScript, and REST API integration.*
