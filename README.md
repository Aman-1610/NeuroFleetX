# 🚗 NeuroFleetX: AI-Powered Urban Fleet & Traffic Intelligence

NeuroFleetX is a full-stack, enterprise-grade urban mobility and smart fleet management platform. Built with **Spring Boot 3.2** and **React 19**, it leverages real-time vehicle telemetry, AI-driven route and load optimization, predictive vehicle maintenance, and role-based operational workflows.

---

## 🌟 Key Features & Modules

### 1. 🛡️ Role-Based Access Control (RBAC) & Security
- **Stateless JWT Authentication**: Secure user login and registration powered by Spring Security and JSON Web Tokens.
- **Granular Role Permissions**: Support for 4 distinct operational roles:
  - **Admin**: Full system overview, user management, revenue metrics, and database administrative controls.
  - **Fleet Manager**: Vehicle inventory management, telemetry monitoring, maintenance dispatching, and route optimization.
  - **Driver**: Active trip tracking, earnings reports, performance analytics, and shift management.
  - **Customer**: Direct vehicle booking engine, upcoming trips, expense tracking, and favorite routes.

### 2. 🛰️ Real-Time Telemetry & Heatmap Visualizations
- Interactive Leaflet-powered dark mode maps highlighting live demand spots and vehicle locations across **Delhi NCR**.
- Real-time monitoring of vehicle speed, fuel consumption rates, GPS coordinates, and engine alerts.

### 3. ⚡ AI Route & Load Optimization
- Algorithmic payload distribution and capacity management to prevent axle overload.
- Dynamic route planning comparing fastest, eco-friendly, and shortest paths to minimize transit overhead.

### 4. 🔧 Predictive Maintenance & Vehicle Health
- Real-time engine health indicators, wear monitoring, and service alert triggers.
- Automated service scheduling to reduce unexpected vehicle breakdowns on active routes.

### 5. 🎨 3D Glassmorphic Interface & Live Simulator
- Futuristic dark-themed user interface utilizing glassmorphism (`backdrop-filter: blur`) and 3D perspective animations.
- **Interactive Telemetry Simulator** on the landing page allowing users to tweak speed and payload variables to visualize dynamic safety alerts and fuel consumption calculations.

---

## 🛠️ Technology Stack

| Component | Technologies Used |
| :--- | :--- |
| **Frontend** | React 19, Vite, Vanilla CSS (Glassmorphism & 3D UI), Leaflet / React-Leaflet, Axios, Lucide Icons |
| **Backend** | Java 17, Spring Boot 3.2, Spring Security, Spring Data JPA, Hibernate, JWT (`jwt-decode`) |
| **Database** | MySQL (Cloud-hosted via Aiven with SSL mode) |
| **DevOps & Cloud** | Docker (Multi-stage build), Render (Backend Web Service), Netlify (Frontend SPA), Git & GitHub |

---

## 📂 Project Architecture

```text
NeuroFleetX/
├── backend/                        # Spring Boot 3.2 Backend Service
│   ├── src/main/java/com/neurofleetx/backend/
│   │   ├── controller/             # REST API Controllers (Auth, Fleet, Bookings, Analytics)
│   │   ├── model/                  # JPA Entities (User, Vehicle, Booking, Telemetry)
│   │   ├── repository/             # Spring Data JPA Repositories
│   │   ├── security/               # JWT Utilities, Filters & Security Config
│   │   └── service/                # Core Business Logic Services
│   ├── src/main/resources/
│   │   └── application.properties  # Database & JWT App Configuration
│   └── Dockerfile                  # Multi-stage Docker build for deployment
├── public/                         # Public assets & Netlify SPA _redirects configuration
├── src/                            # React 19 Frontend Application
│   ├── assets/                     # 3D vehicle renders & static assets
│   ├── components/                 # Reusable UI components & ProtectedRoute wrappers
│   ├── dashboards/                 # Role-specific dashboards (Admin, Manager, Driver, Customer)
│   ├── pages/                      # Feature modules (Booking, Maintenance, Fleet Inventory)
│   ├── services/                   # Axios API client & API service calls
│   ├── styles/                     # Glassmorphic CSS modules & 3D animation keyframes
│   └── utils/                      # Authentication token management & helpers
├── package.json                    # Frontend dependencies & scripts
└── vite.config.js                  # Vite build configuration
```

---

## 🚀 Quick Start & Local Setup

### Prerequisites
- **Node.js** (v18+) and **npm**
- **Java JDK 17+**
- **Apache Maven 3.8+**
- **MySQL Database** (Local or Cloud instance)

---

### 1. Database Setup
1. Create a MySQL database named `defaultdb` (or `neurofleetx`):
   ```sql
   CREATE DATABASE defaultdb;
   ```
2. Set the `DB_PASSWORD` environment variable in your terminal session:
   - **PowerShell (Windows)**:
     ```powershell
     $env:DB_PASSWORD="your_mysql_password"
     ```
   - **Bash (Linux/macOS)**:
     ```bash
     export DB_PASSWORD="your_mysql_password"
     ```

---

### 2. Backend Setup
1. Navigate into the backend directory:
   ```bash
   cd backend
   ```
2. Build and run the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```
   The backend API will start on `http://localhost:8082`.

---

### 3. Frontend Setup
1. In a new terminal, navigate to the project root:
   ```bash
   cd NeuroFleetX
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   The frontend application will launch at `http://localhost:5173`.

---

## 🌐 Production Deployment

### Backend (Render + Docker)
The backend includes a multi-stage `Dockerfile` optimized for containerized deployment:
1. Deployed on **Render** as a Docker Web Service.
2. Root directory set to `backend`.
3. Environment variables configured on Render dashboard:
   - `DB_PASSWORD`: Managed MySQL password.
   - `JAVA_VERSION`: `17`
   - `SERVER_PORT`: `10000`

### Frontend (Netlify)
1. Deployed on **Netlify** with automatic continuous deployment from GitHub `main` branch.
2. Production API endpoint mapped in `src/services/apiClient.js` pointing to the Render backend URL.
3. Includes `public/_redirects` (`/* /index.html 200`) for seamless client-side Single Page Application (SPA) routing on page refresh.

---

## 📝 License

This project was created as part of the **Infosys Springboard Internship 6.0 Program**. All rights reserved.
