# BTBS499 TERM PROJECT
## EVENT & TICKET MANAGEMENT SYSTEM — COMPREHENSIVE PROJECT REPORT

---

## 1. Project Description

### a. Project Scenario
In the modern entertainment, academic conference, and corporate event landscape, organizing, discovering, and attending events often suffers from fragmented workflows. Attendees struggle with disjointed ticketing platforms, lack of real-time seat availability updates, and cumbersome paper tickets. Event organizers face operational challenges managing venue capacities, configuring multiple ticket tiers (General Admission, VIP), tracking sales, and executing rapid gate check-ins. Furthermore, platform administrators require robust audit trails, user management controls, and catalog oversight to ensure system security and quality.

To solve these challenges, we developed the **Event & Ticket Management System** (branded as **EventHub & Ticketing**)—a centralized, native Android mobile application designed to streamline the entire event lifecycle. The platform connects three distinct user roles (**Attendees**, **Organizers**, and **Administrators**) in a unified real-time ecosystem powered by Jetpack Compose and Google Firebase. Attendees can discover events, apply promo code discounts, and receive instant digital QR tickets; organizers can publish events, upload media posters and promo videos directly from device storage, configure ticket tiers, and scan attendee tickets at the door; and administrators retain full oversight over user accounts, venues, categories, and system activity logs.

---

### b. Why Did We Choose This Topic?
We chose to build the **Event & Ticket Management System** for several key reasons:
1. **Industry Relevance**: Event management touches millions of daily users across entertainment, education, sports, and corporate sectors. Building a mobile-first solution provides immense practical value.
2. **Technical Complexity & Architecture**: This project allowed us to implement industry-standard mobile architecture—specifically the **MVVM (Model-View-ViewModel)** pattern, Unidirectional Data Flow (UDF), Kotlin Coroutines, reactive `StateFlow` and `callbackFlow` snapshot listeners, and manual dependency injection (`AppContainer`).
3. **Comprehensive Role-Based Ecosystem**: Unlike simple single-user apps, this project encompasses multi-role security, real-time database transactions, idempotent checkout processing, and QR code generation, offering a rigorous test of modern Android development best practices.

---

### c. What Were Your Client’s Requirements?
Our simulated stakeholder and system requirements encompassed the following core feature sets:
* **Secure Authentication & RBAC**: Support for user registration, login, password recovery, and strict role-based access control (`Attendee`, `Organizer`, `Admin`) preventing unauthorized privilege escalation.
* **Event Discovery & Search**: A rich home and search feed supporting keyword queries, category filtering, city selection, price sliders, and sorting options (Earliest date, Price low-to-high).
* **Ticketing & Checkout**: Seamless booking flow with quantity controls, service fee calculations, instant promo code percentage/fixed-dollar discounts, and automatic default ticket fallback.
* **Digital Tickets & QR Verification**: Unique cryptographic booking references and generated QR codes (`zxing`) for each ticket, paired with an organizer door check-in scanner.
* **Organizer Media & Event Tools**: The ability for organizers to create/edit events, upload poster images and promo videos (from device storage or URLs), define ticket tiers, and view attendance analytics.
* **Administrative Oversight**: An Admin Portal for managing user roles and suspension status, maintaining category/venue catalogs, and monitoring real-time system activity logs.

---

## 2. Project Name (Application / Project Name)

* **Official Application Name**: **Event & Ticket Management System**
* **Brand / Display Name**: **EventHub & Ticketing**
* **Package Name**: `com.eventexperts.eventandticketmanagementsystem`

---

## 3. System Architecture & Technology Stack

### a. Architecture Pattern: MVVM + UDF
The application strictly follows the **Model-View-ViewModel (MVVM)** architectural pattern combined with Unidirectional Data Flow (UDF):
* **Model**: Data classes (`Event`, `Booking`, `Ticket`, `User`, `PromoCode`, etc.) and Repository layers managing Cloud Firestore and Firebase Authentication.
* **ViewModel**: Manages UI state (`StateFlow`), handles business logic, and survives configuration changes.
* **View**: Declarative Jetpack Compose UI components that observe `StateFlow` and emit user intents back to the ViewModel.

### b. Technology Stack
* **Language**: **Kotlin** (100% Kotlin codebase leveraging null safety, coroutines, and extension functions).
* **UI Toolkit**: **Jetpack Compose** (Material 3 design system, Lazy columns/grids, custom animations).
* **Backend & Database**: **Google Firebase Authentication** (Email/Password, roles, session persistence) & **Cloud Firestore** (Real-time NoSQL cloud database).
* **Concurrency**: **Kotlin Coroutines** & **Flow** (`StateFlow`, `SharedFlow`, `callbackFlow` with robust `.catch` error handling).
* **Dependency Injection**: Manual lightweight dependency injection (`AppContainer`).
* **External Libraries**: `zxing` (QR code generation), `coil-compose` (image loading), `desugar_jdk_libs` (Java 8+ API desugaring).

---

## 4. Core System Modules & Features

### A. Attendee Module
* **Public Landing / Explore Screen**: Immersive welcome page with hero event banners before login.
* **Discover & Search**: Real-time event feed with multi-parameter filtering and sorting.
* **Booking & Checkout**: Seat selection, quantity limits (1–10), promo code discounts, 5% service fee calculation, and atomic booking creation.
* **Digital Tickets & QR Codes**: Instant cryptographic ticket generation with scannable QR codes.
* **Profile & Settings**: Account overview, role indicator, and secure sign-out.

### B. Organizer Module
* **Event Dashboard**: Manage owned events, view booking stats, and track capacities.
* **Event Editor**: Create or edit events, configure venue capacity, pricing, status (`Published` by default), and upload poster images/promo videos directly from device storage.
* **Ticket Tiers**: Create customized ticket types (General Admission, VIP, Student) with inventory limits.
* **Door Check-In Scanner**: Search attendee lists or scan tickets at the venue door.

### C. Administrator Module
* **Admin Portal**: Centralized hub for managing users, categories, venues, and logs.
* **User Management**: Promote users to organizer, suspend/activate accounts, and view user details.
* **Activity Audit Trail**: Real-time logging of all administrative and organizational actions across the system.

---

## 5. Database Design & Schema (Cloud Firestore Collections)

* `users`: Stores user profiles (`uid`, `name`, `username`, `email`, `role`, `status`, `createdAt`).
* `events`: Stores event details (`eventId`, `title`, `description`, `categoryId`, `venueId`, `capacity`, `bookedCount`, `basePrice`, `imageUrls`, `videoUrl`, `status`).
* `categories`: Event category catalog (`id`, `name`, `eventCount`).
* `venues`: Venue catalog (`id`, `name`, `address`, `city`, `capacity`).
* `ticketTypes`: Tiered ticketing inventory (`typeId`, `eventId`, `name`, `price`, `quantityLimit`, `soldCount`).
* `bookings`: Purchase records (`bookingId`, `bookingRef`, `userId`, `eventId`, `quantity`, `subtotal`, `feeAmount`, `discountAmount`, `totalAmount`).
* `tickets`: Individual ticket instances with unique references and QR data (`ticketRef`, `bookingId`, `eventId`, `userId`, `status`).
* `activityLogs`: Audit trail (`logId`, `userId`, `userName`, `role`, `action`, `createdAt`).
* `notifications`: In-app notification center (`notificationId`, `userId`, `title`, `body`, `read`).

---

## 6. Testing & Quality Assurance

* **Unit Testing**: Rigorous unit tests covering data validation, promo code math (% and fixed $), booking fee calculations, and notification counts (46+ unit tests passing successfully).
* **Build Verification**: Compiled with Android Gradle Plugin and verified through multiple clean build cycles with zero compilation errors.

---

## 7. User Interface Screenshots & Visual Walkthrough

### Figure 1: Public Welcome & Landing Page
- *Description*: Immersive welcome screen featuring a hero event poster banner, feature highlights ("Discover Top Events", "Instant Digital QR Tickets"), and Sign In / Register buttons.
  ```text
  [ INSERT SCREENSHOT: Welcome & Landing Screen ]
  ```

### Figure 2: Discover & Search Feed (Home Screen)
- *Description*: Modern dark-theme event cards featuring calendar date badges (e.g., `NOV 2`), category pill tags (e.g., `POOL PARTY`), poster images, and price indicators.
  ```text
  [ INSERT SCREENSHOT: Discover Events / Home Screen ]
  ```

### Figure 3: Event Details & Embedded Video Player
- *Description*: Comprehensive event details page showing the event poster banner, embedded video player with playback controls, category badge, venue details, and booking button with event sharing.
  ```text
  [ INSERT SCREENSHOT: Event Details & Video Player Screen ]
  ```

### Figure 4: Checkout & Booking with Promo Codes
- *Description*: Checkout screen displaying selectable "General Admission" ticket cards with radio buttons, quantity adjusters, attendee contact info, promo code input field, and real-time payment summary breakdown.
  ```text
  [ INSERT SCREENSHOT: Checkout & Booking Screen ]
  ```

### Figure 5: Digital Ticket with QR Code
- *Description*: Generated digital ticket showing cryptographic reference, event details, and scannable QR code.
  ```text
  [ INSERT SCREENSHOT: Digital Ticket & QR Code Screen ]
  ```

### Figure 6: Organizer Event Creator with Media Picker
- *Description*: Organizer event editor showing text inputs for title, description, and buttons to choose poster images and promo videos directly from device storage.
  ```text
  [ INSERT SCREENSHOT: Organizer Event Editor & Media Picker Screen ]
  ```

### Figure 7: Admin Portal & User Management
- *Description*: Administrative dashboard for overseeing user accounts, role changes, account suspension, and real-time activity logs.
  ```text
  [ INSERT SCREENSHOT: Admin Portal Screen ]
  ```

---

## 8. Conclusion & Future Enhancements

The **Event & Ticket Management System** successfully delivers a robust, production-ready, multi-role mobile application that bridges the gap between attendees, event organizers, and administrators.

### Future Roadmap:
* **Offline Persistence**: Enable Firestore offline caching for seamless operation without internet connection.
* **Push Notifications**: Integrate Firebase Cloud Messaging (FCM) for real-time remote push alerts.
* **Payment Gateway Integration**: Integrate Stripe or PayPal SDK for real credit card processing during checkout.
