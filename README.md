

# My AirBnB — Full-Stack AirBnB Clone (Spring Boot + React)

A complete full-stack accommodation booking platform inspired by AirBnB, built using **Spring Boot (Java)** for the backend and **ReactJS** for the frontend.
The application supports **Guests**, **Hosts**, and **Admins**, with full booking, listing, messaging, review, authentication, and recommendation features.

---

## 🚀 Tech Stack

### **Backend**

* Java, Spring Boot
* Spring Security + JWT Authentication
* JPA / Hibernate
* Gradle
* PostgreSQL
* Custom Recommender System (SVD-based)
* REST API Architecture

### **Frontend**

* ReactJS
* React Router
* Context API Authentication
* Custom UI Components
* OpenStreetMap Integration

---

## 📁 Project Structure

```
My_AirBnB/
│
├── api-hits/                      # Sample API payloads for quick testing
│
├── back-end/
│   ├── AirBnB/                    # Main Spring Boot project
│   │   ├── controller/            # REST controllers
│   │   ├── converter/             # Entity ↔ DTO converters
│   │   ├── model/                 # Entities, DTOs, enums
│   │   ├── payload/               # Login & JWT response models
│   │   ├── repository/            # JPA repositories
│   │   ├── security/              # JWT, filters, security config
│   │   ├── service/               # Services & implementations
│   │   ├── util/                  # Helpers & recommendation logic
│   │   └── resources/             # Properties & SQL seed data
│   └── sql/                       # Schema + initial data scripts
│
└── front-end/
    └── airbnb/                    # ReactJS frontend
        ├── components/            # UI components (Admin, Host, Guest)
        ├── pages/                 # Login, Register, Home, Profile
        ├── services/              # API services
        ├── helpers/               # Auth helpers, navigation helpers
        └── routes/                # Role-protected routes
```

---

## 🧠 Features

### **Guest**

* Explore & filter listings
* View details with images, map & amenities
* Book listings
* Leave reviews
* Message hosts

### **Host**

* Create & manage property listings
* Edit listing details
* Respond to guest messages
* Manage bookings & reviews

### **Admin**

* Manage all users
* Manage listings
* View reviews
* Access application data & analytics

### **Authentication**

* Secure login with JWT
* Role-based route protection
* Protected backend endpoints

### **Recommender System**

* SVD matrix factorization
* Generates personalized listing recommendations

---

## 🛠 Installation & Setup

### **1) Backend Setup (Spring Boot + Gradle)**

#### Requirements

* JDK 17+
* Gradle installed
* PostgreSQL database
* Create database schema named: **`airbnb`**

#### Start Backend

```bash
cd back-end/AirBnB
gradle build
gradle bootRun
```

Backend runs at:
**[http://localhost:8080](http://localhost:8080)**

---

### **2) Frontend Setup (ReactJS)**

#### Install Dependencies

```bash
cd front-end/airbnb
npm install
```

#### Run Development Server

```bash
npm start
```

Frontend runs at:
**[http://localhost:3000](http://localhost:3000)**

---

## 📡 API Examples

Sample request bodies provided in `/api-hits/` directory:

* `booking_post.txt`
* `listing_post.txt`
* `listing_put.txt`
* `message_post.txt`
* `review_post.txt`
* `user_post.txt`

These files contain ready-to-use JSON payloads for testing your REST API.

---



## 🧪 Testing

Run backend tests:

```bash
gradle test
```

---
