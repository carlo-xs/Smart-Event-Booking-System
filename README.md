<div align="center">

<!-- I-upload ang generated banner image sa root ng repo bilang banner.png -->
<img src="banner.png" alt="CED Event & Catering Management Banner" width="100%" />

# ✨ Smart Event Booking System
### *CED EVENT & CATERING MANAGEMENT*

> ***"Plan • Book • Celebrate — Turn your special moments into unforgettable memories."***

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

[📖 Overview](#-project-overview) • [🚀 Features](#-project-features) • [🧠 OOP Principles](#-oop-principles-applied) • [📂 Architecture](#-project-structure--uml-diagram) • [⚙️ Setup](#️-how-to-run-the-program) • [👥 Team](#-team-members)

</div>

---

## 📖 Project Overview

**Smart Event Booking System** *(branded as **CED EVENT & CATERING MANAGEMENT**)* is a full-stack, web-based event reservation and management application built with **Java**, **Spring Boot**, **Thymeleaf**, **HTML**, **CSS**, **JavaScript**, and **MySQL** (`golden_moments_db`) powered by **Spring Data JPA / Hibernate**.

It delivers a seamless end-to-end event planning experience:
- 🌐 **Public Showcase (`/`)**: Welcoming landing page highlighting venue and catering offerings.
- 🔐 **Session-Protected Customer Portal (`/login`, `/register`, `/logout`)**: Secure account creation and session-based access control.
- 📅 **Smart Reservation Engine (`/booking`)**: Interactive event booking with real-time duplicate venue/date/time-slot conflict detection and live status tracking.
- 🛡️ **Administrative Workflow (`/admin`, `/admin/login`, `/admin/dashboard`)**: Centralized management dashboard to approve, update, or remove event bookings.

---

## 🚀 Project Features

### 🏠 1. Home & Brand Showcase (`/`)
- Renders `index.html` presenting **CED EVENT & CATERING MANAGEMENT**.
- Features intuitive navigation across **Home**, **About**, **Events**, **Admin**, and **Log In**.
- Highlights core service pillars (*Easy Booking*, *Memorable Events*, *Trusted Service*) paired with a prominent ***Explore Our Events*** call-to-action.

### 📝 2. Customer Registration (`/register`)
- Validates required input fields (`fullName`, `email`, `phone`, `password`, and optional `username`).
- Prevents duplicate accounts against the `users` table via case-insensitive checks (`existsByEmailIgnoreCase` and `existsByUsernameIgnoreCase`).
- Persists new `CustomerUser` entities to MySQL and smoothly redirects to `/login?registered=true`.

### 🔐 3. Customer Login & Session Protection (`/login` & `/logout`)
- Authenticates credentials by matching either email or username (case-insensitive) and password via `CustomerUserRepository.findByEmailIgnoreCaseOrUsernameIgnoreCase`.
- Stores active session attributes (`loggedInUser`, `loggedInUserName`, `loggedInUserId`) inside `HttpSession`.
- Protects `/booking` by redirecting unauthenticated visitors to `/login`, and cleanly invalidates sessions upon `/logout`.

### 📅 4. Event Booking & Conflict Validation (`/booking` & `POST /api/bookings`)
- Renders `booking.html` for authenticated sessions with existing reservations sorted newest-first (`findAllByOrderByIdDesc`).
- Exposes the `POST /api/bookings` REST endpoint with built-in safeguards:
  - **`401 Unauthorized`**: Blocks unauthenticated booking attempts.
  - **`409 Conflict`**: Automatically rejects overlapping reservations sharing the same `venueArea`, `eventDate`, and `timeSlot`.
  - **`201 Created`**: Assigns default `Unpaid` payment status and `Pending` booking status before saving new `Booking` records.

### 🛠️ 5. Admin Portal & Dashboard (`/admin`, `/admin/login`, `/admin/dashboard`)
- Renders `admin.html` and `admin-dashboard.html` for event coordinators.
- Supports real-time status transitions via `POST /admin/bookings/update` (`paymentStatus` and `bookingStatus`) and record cleanup via `POST /admin/bookings/delete`.

---

## 🧠 OOP Principles Applied

| Principle | Implementation in Smart Event Booking System |
| :--- | :--- |
| 🔒 **Encapsulation** | Domain models and controllers bundle state and behavior while restricting direct field access. `HomeController.CustomerUser` declares `private` fields (`id`, `fullName`, `username`, `email`, `phone`, `password`) with public getters/setters; `Booking` encapsulates reservation attributes; and `HomeController` encapsulates session attribute keys (`SESSION_USER`), credential checks, and request routing. |
| 🧬 **Inheritance** | Data access interfaces extend Spring Data JPA's `JpaRepository` interface to inherit built-in CRUD operations (`save`, `findAll`, `findById`, `existsById`, `deleteById`) alongside custom query methods (`CustomerUserRepository` extends `JpaRepository<HomeController.CustomerUser, Long>` and `BookingRepository` extends `JpaRepository<Booking, Long>`). |
| 🎭 **Polymorphism** | Methods and HTTP endpoints handle varied runtime inputs and response types through shared interfaces. `HomeController.createBooking` returns `ResponseEntity<?>`—dynamically yielding `401 UNAUTHORIZED`, `409 CONFLICT`, or `201 CREATED` depending on session and conflict states—while `Optional<HomeController.CustomerUser>` and `List<Booking>` standardize query outcomes. |
| 🧩 **Abstraction** | Spring Boot, Spring Data JPA, and Thymeleaf abstract away low-level JDBC connection pooling, SQL generation, HTTP session handling, and view rendering. Repositories declare expressive method signatures (`findByEmailIgnoreCaseOrUsernameIgnoreCase`, `existsByEmailIgnoreCase`, `existsByUsernameIgnoreCase`, `findAllByOrderByIdDesc`, `existsByVenueAreaAndEventDateAndTimeSlot`) without manual SQL boilerplate. |

---

## 📂 Project Structure & UML Diagram

<details>
<summary><b>📁 Click to expand Folder Structure</b></summary>

```text
smart-event-system/
└── smart-event-system/
    ├── pom.xml
    ├── mvnw
    ├── mvnw.cmd
    └── src/
        ├── main/
        │   ├── java/
        │   │   └── com/
        │   │       └── smartevent/
        │   │           ├── SmartEventSystemApplication.java
        │   │           ├── HomeController.java
        │   │           ├── Booking.java
        │   │           ├── BookingRepository.java
        │   │           └── CustomerUserRepository.java
        │   └── resources/
        │       ├── application.properties
        │       ├── static/
        │       │   ├── style.css
        │       │   └── script.js
        │       └── templates/
        │           ├── index.html
        │           ├── booking.html
        │           ├── admin.html
        │           └── admin-dashboard.html
        └── test/
📐 UML Class Diagram
Code snippet
classDiagram
    class SmartEventSystemApplication {
        +main(String[] args) void
    }

    class HomeController {
        -BookingRepository bookingRepository
        -CustomerUserRepository customerUserRepository
        +home() String
        +loginPage(...) String
        +login(...) String
        +registerPage(Model) String
        +register(...) String
        +logout(HttpSession) String
        +bookingPage(HttpSession, Model) String
        +createBooking(Booking, HttpSession) ResponseEntity~?~
        +adminLoginPage() String
        +adminDashboard(Model) String
        +updateBookingStatus(...) ResponseEntity~String~
        +deleteBooking(Long) ResponseEntity~String~
    }

    class CustomerUser {
        -Long id
        -String fullName
        -String username
        -String email
        -String phone
        -String password
    }

    class Booking {
        -Long id
        -String eventType
        -String venueArea
        -String eventDate
        -String timeSlot
        -Integer guests
        -String packageType
        -String paymentStatus
        -String bookingStatus
        -String customerName
        -String customerEmail
    }

    class CustomerUserRepository {
        <<interface>>
        +findByEmailIgnoreCaseOrUsernameIgnoreCase(String, String) Optional~CustomerUser~
        +existsByEmailIgnoreCase(String) boolean
        +existsByUsernameIgnoreCase(String) boolean
    }

    class BookingRepository {
        <<interface>>
        +findAllByOrderByIdDesc() List~Booking~
        +existsByVenueAreaAndEventDateAndTimeSlot(String, String, String) boolean
    }

    HomeController --> CustomerUserRepository : uses
    HomeController --> BookingRepository : uses
    HomeController ..> CustomerUser : authenticates/registers
    HomeController ..> Booking : creates/updates
    CustomerUserRepository ..> CustomerUser : manages
    BookingRepository ..> Booking : manages
⚙️ How to Run the Program
Start MySQL and Verify Configuration
Ensure MySQL is running on localhost:3306 with the golden_moments_db database configured inside src/main/resources/application.properties.

Navigate to the Maven Project Directory
Open PowerShell and change into the inner project directory containing mvnw.cmd and pom.xml:

PowerShell
cd "C:\Users\erikk\Downloads\smart-event-system\smart-event-system"
Clear Port 8081 (If Needed) and Start Spring Boot
Stop any lingering process using port 8081 and launch the application:

PowerShell
Get-NetTCPConnection -LocalPort 8081 -ErrorAction SilentlyContinue | Select-Object -ExpandProperty OwningProcess -Unique | ForEach-Object { Stop-Process -Id $_ -Force }
.\mvnw.cmd clean spring-boot:run
Open in Browser
Visit http://localhost:8081 to explore the Home Page (/), register or log in (/register, /login), manage reservations (/booking), log out (/logout), or access the Admin Dashboard (/admin).

📸 Sample Screenshots, Output & Highlights
💡 Upload your actual screenshot files under a screenshots/ folder in the repository and replace the image paths below before final submission.

Screen / Output	Description	Preview
🏠 Home Page (/)	Displays the landing page (index.html) for CED EVENT & CATERING MANAGEMENT with navigation links and service highlights.	![Home Page](screenshots/home.png)
🔐 Login & Registration (/login, /register)	Displays the authentication and registration interface (booking.html) with validation, duplicate checks, and error/success alerts.	![Login & Register](screenshots/auth.png)
📅 Booking Page (/booking)	Displays the authenticated booking form and reservation list, including venue area, date, time slot, guest count, package selection, 409 Conflict duplicate alerts, and /logout.	![Booking Page](screenshots/booking.png)
🛡️ Admin Dashboard (/admin, /admin/dashboard)	Displays admin.html and admin-dashboard.html for reviewing reservations, updating paymentStatus / bookingStatus, and deleting records.	![Admin Dashboard](screenshots/admin.png)
🖥️ Console Startup Output
Plaintext
Tomcat initialized with port 8081 (http)
HikariPool-1 - Start completed.
Tomcat started on port 8081 (http) with context path '/'
Started SmartEventSystemApplication
💌 Thank You Message
Thank you for exploring the Smart Event Booking System (CED EVENT & CATERING MANAGEMENT). We appreciate your time in reviewing our application and hope it demonstrates practical object-oriented design and full-stack web application integration.

👥 Team Members
Name	GitHub
Dela Roca, Erikka Stephanie A.	@erikka-dr
Malabanan, Ma. Divine Grace D.	@divinegrace-malabanan
Plantilla, John Carlo M.	@carlo-xs
Velasco, Bless R.	@velascobless3
🙏 Acknowledgement
We extend our sincere gratitude to our instructor for the guidance, feedback, and support throughout this course, as well as to our teammates and everyone who helped us build, test, and refine this project.

Made with ❤️ • CED Event & Catering Management
