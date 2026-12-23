# TAJ TRAVELS
### Vehicle Rental Management System

TAJ TRAVELS is a web-based Vehicle Rental Management System developed using React.js to simplify the process of browsing, booking, and managing rental vehicles.

The application provides a user-friendly platform where customers can explore vehicles, manage their wishlists, make bookings, and track their booking history. It also includes administrative functionalities for managing vehicle listings and monitoring customer bookings.

The project focuses on implementing practical frontend development concepts, state management, user authentication, API integration, and role-based application functionality.

---

## 1. Problem Statement

Traditional vehicle rental processes often involve manual booking procedures, limited access to vehicle information, and difficulties in managing customer reservations.

Customers may need to contact rental providers directly to check vehicle availability, compare options, and manage their bookings.

Similarly, administrators require an organized system to maintain vehicle listings and monitor customer reservations.

These challenges create an opportunity to develop a centralized web application that simplifies vehicle browsing, booking, and rental management.

## 2. Proposed Solution

TAJ TRAVELS provides an interactive vehicle rental platform that brings essential rental operations into a single application.

The application allows customers to register, log in, explore available vehicles, add vehicles to their wishlists, and make rental bookings by selecting pickup and return dates.

Administrators have access to dedicated functionalities for adding vehicles, updating vehicle information, and monitoring customer bookings.

The application is developed using React.js, with Redux Toolkit for centralized state management, React Router for navigation, and Axios for API communication.

The backend authentication module uses FastAPI and MySQL, with email-based OTP verification for account registration.

The primary objective is to provide a convenient and organized vehicle rental experience through a structured web application.

---

## 3. Key Features

### User Management
- User registration and login.
- Email-based OTP verification.
- User authentication and session management.
- Logout functionality.
- Role-based access for users and administrators.

### Vehicle Exploration
- Browse available rental vehicles.
- View individual vehicle details.
- Explore vehicle information and rental prices.
- Navigate between different application sections.

### Booking Management
- Book vehicles by selecting pickup and return dates.
- Calculate rental duration.
- Calculate the total rental amount.
- View personal booking history.
- Display booking information based on user roles.
- Allow administrators to monitor customer bookings.

### Wishlist Management
- Add vehicles to the wishlist.
- Remove vehicles from the wishlist.
- Maintain user-specific wishlist information.
- Display wishlist item counts.

### Administrative Management
- Add new vehicles.
- Update existing vehicle information.
- Manage vehicle listings.
- View customer booking records.
- Access administrative functionalities through role-based authorization.

---

## 4. Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Builds the interactive user interface. |
| JavaScript (ES6+) | Implements application logic and interactions. |
| HTML5 | Defines the structure of application pages. |
| CSS3 | Handles styling and responsive layouts. |
| Vite | Provides frontend development and build tooling. |
| React Router DOM | Manages client-side navigation and routing. |
| Redux Toolkit | Provides centralized application state management. |
| Axios | Handles HTTP requests and API communication. |
| React Toastify | Displays application notifications and feedback. |

### Backend

| Technology | Purpose |
|---|---|
| Python | Implements backend application logic. |
| FastAPI | Provides REST API endpoints and request handling. |
| Pydantic | Validates incoming request data. |
| Uvicorn | Runs the FastAPI application. |
| MySQL Connector | Enables communication between Python and MySQL. |
| pwdlib | Supports secure password hashing. |
| SMTP | Handles email-based OTP delivery. |

### Database

| Technology | Purpose |
|---|---|
| MySQL | Stores relational application data. |
| SQL | Used for database queries and data management. |

### Development Tools

| Tool | Purpose |
|---|---|
| Visual Studio Code | Code development and debugging. |
| Git | Version control. |
| GitHub | Source code management and project hosting. |
| Swagger UI | API testing and documentation. |

JSON Server was also used during initial frontend development for mock REST API operations.

---

## 5. System Architecture

The application follows a modular architecture that separates the frontend, backend, and database responsibilities.

```text
                  CUSTOMER / ADMIN
                         |
                         |
                         v
                   React Frontend
                         |
                         |
                  React Router DOM
                         |
                         |
                  Redux Toolkit
                         |
                         |
                    Axios API
                         |
                         v
                   FastAPI Backend
                         |
              +----------+----------+
              |                     |
              v                     v
        Authentication         Application
           Module              API Routes
              |                     |
              v                     v
         OTP Verification     Business Logic
              |                     |
              +----------+----------+
                         |
                         v
                       MySQL
                         |
                         v
                  Database Records
```

### Application Workflow

1. Users access the application through the React frontend.
2. New users register and complete email OTP verification.
3. Registered users log in to access application functionalities.
4. The frontend communicates with backend APIs through Axios.
5. Users browse vehicles and manage their wishlists.
6. Customers select rental dates and submit booking requests.
7. Booking information is managed through the application's data services.
8. Administrators manage vehicle listings and monitor bookings.

*Note: The backend integration and data persistence should be described according to the currently connected API modules.*

---

## 6. Core Application Workflows

### User Registration and Authentication

The registration process includes email verification to improve account registration security.

Workflow:

1. User enters registration details.
2. Frontend submits the registration request.
3. Backend validates the submitted information.
4. An OTP is generated and sent to the registered email address.
5. User enters the received OTP.
6. Backend verifies the OTP.
7. After successful verification, the account becomes eligible for login.

Passwords are stored using secure password hashing rather than plain-text storage.

### Vehicle Booking Workflow

The booking module allows customers to reserve vehicles based on their rental requirements.

Workflow:

1. User explores available vehicles.
2. User selects a vehicle.
3. Vehicle details and rental price are displayed.
4. User selects pickup and return dates.
5. Rental duration is calculated.
6. Total rental cost is calculated.
7. Booking information is submitted.
8. The booking appears in the user's booking history.

**Rental Amount Calculation:**

```python
rental_days = (return_date - pickup_date).days

total_amount = rental_days * daily_price
```

The final implementation should also validate the selected dates and minimum rental duration.

### Wishlist Workflow

1. User browses the vehicle listings.
2. User selects a vehicle to add to the wishlist.
3. The selected vehicle is added to the user's wishlist.
4. Wishlist information is maintained using application state.
5. Users can remove vehicles whenever required.

### Admin Workflow

1. Administrator logs in with authorized access.
2. Administrator accesses vehicle management functionality.
3. New vehicles can be added.
4. Existing vehicle information can be updated.
5. Administrators can view customer booking records.

---

## 7. Project Folder Structure

The project is organized into separate frontend and backend directories.

```text
vehicle_rental/
│
├── frontend/
│   ├── public/
│   │
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   │   └── slices/
│   │   ├── services/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   │   └── auth.py
│   │   ├── main.py
│   │   └── database.py
│   │
│   ├── .env
│   └── requirements.txt
│
└── README.md
```

*This is a high-level representation. Actual directories and files may differ depending on the current implementation.*

---

## 8. Installation and Local Setup

### Prerequisites

Install the following software before running the application:

- Node.js and npm.
- Python 3.12 or a compatible version.
- MySQL Server.
- Visual Studio Code.
- Git.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd vehicle_rental
```

### Step 2: Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install the required dependencies:

```bash
npm install
```

### Step 3: Backend Setup

Open another terminal and navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv project
```

Activate the environment on Windows:

```bash
project\Scripts\activate
```

Install the backend dependencies:

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file inside the backend directory and configure the required database and email settings.

Example:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=your_username
DB_PASSWORD=your_password
DB_NAME=vehicle_rental

OTP_SECRET=your_secret_key

SMTP_HOST=your_smtp_host
SMTP_PORT=587
SMTP_EMAIL=your_email
SMTP_APP_PASSWORD=your_app_password
```

Use your own configuration values.

**Important:** Never upload actual database passwords, SMTP credentials, or secret keys to GitHub.

### Step 5: Start the Backend Server

From the backend directory:

```bash
uvicorn app.main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### Step 6: Start the Frontend

From the frontend directory:

```bash
npm run dev
```

Open the local development URL displayed by Vite.

Default URL:

```text
http://localhost:5173
```

Ensure that the frontend API configuration points to the correct backend URL.

---

## 9. Challenges and Lessons Learned

Developing this project provided practical experience in handling frontend application workflows and integrating backend services.

### State Management

**Challenge:** Maintaining consistent application data across different pages, including wishlist and booking information.

**Approach:** Used Redux Toolkit to organize application state and manage updates across components.

### Authentication and OTP Verification

**Challenge:** Implementing a registration process that verifies users through email before allowing login.

**Approach:** Developed authentication API endpoints using FastAPI, password hashing, OTP generation, and email delivery through SMTP.

### API Integration

**Challenge:** Connecting frontend components with backend endpoints and handling API responses and validation errors.

**Approach:** Used Axios for HTTP communication and implemented request handling in the frontend service layer.

### Role-Based Functionality

**Challenge:** Providing different functionalities for customers and administrators.

**Approach:** Implemented role-based application logic to control access to administrative features.

### Booking Calculations

**Challenge:** Calculating rental duration and total rental cost based on customer-selected dates.

**Approach:** Implemented date-based rental calculations and booking data management.

---

## 10. Current Limitations

- Real-time vehicle availability synchronization requires further implementation.
- Payment gateway integration is not currently included.
- Advanced vehicle filtering and recommendation functionality can be improved.
- Booking cancellation and modification workflows can be extended.
- Production-level deployment and security configuration require additional work.
- Backend integration should be completed and verified for all application modules.

---

## 11. Future Improvements

The following enhancements can further improve the application:

- Integrate an online payment gateway.
- Implement real-time vehicle availability tracking.
- Introduce advanced search and filtering.
- Add booking cancellation and modification.
- Implement customer reviews and ratings.
- Add automated booking confirmation emails.
- Improve admin dashboard analytics.
- Deploy the application to a production environment.
- Expand automated testing for frontend and backend functionality.

---

## 12. Security Considerations

- Store passwords using secure password hashing.
- Protect sensitive configuration using environment variables.
- Exclude `.env` files from version control.
- Validate incoming API requests.
- Restrict administrative operations to authorized users.
- Configure appropriate CORS policies.
- Implement secure authentication and session management.
- Avoid exposing sensitive user information in API responses.

---

## 13. Project Status

**Status:** Under Development

TAJ TRAVELS provides a foundation for managing vehicle rental operations through a React-based web application.

The project demonstrates practical implementation of component-based frontend development, centralized state management, user authentication, OTP verification, API communication, and vehicle booking workflows.

Further improvements are planned to strengthen backend integration, vehicle availability management, application security, and production readiness.

---

## 14. Author

**Manoj Kumar**

- GitHub: [koppisettimanoj26-lang](https://github.com/koppisettimanoj26-lang)

**Project:** TAJ TRAVELS – Vehicle Rental Management System

---

*Developed to demonstrate practical skills in React.js, Python, FastAPI, MySQL, REST API integration, and full-stack application development.*
