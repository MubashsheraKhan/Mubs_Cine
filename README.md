# 🎬 MubsCine – Advanced Movie Ticket Booking System

**MubsCine** is a responsive, browser-based movie ticket booking application designed to simulate an online cinema reservation platform. It allows users to explore movies, select showtimes, choose seats, apply promotional discounts, complete simulated payments, and manage their bookings.

The project demonstrates frontend web development concepts through an interactive interface with user authentication, dynamic seat selection, booking management, and ticket generation.

---

## 📌 Project Overview

| Detail | Description |
|---|---|
| Project Name | MubsCine |
| Project Type | Movie Ticket Booking System |
| Developer | Mubashshera Khan |
| Frontend | HTML5, CSS3, JavaScript |
| Styling | Custom CSS |
| Data Storage | Browser LocalStorage |
| Authentication | Client-side demo authentication |
| Payment | Simulated payment system |
| Application Type | Single-page web application |

## ✨ Key Features

### 1. Welcome Screen and Splash Animation
- Interactive welcome screen.
- Animated application logo.
- Enter and Skip options.
- Optional background audio toggle.
- Smooth transition to the main application.

### 2. Movie Browsing
- Displays a collection of movies with posters.
- Shows movie genres, ratings, runtime, and ticket prices.
- Provides movie details.
- Includes a search feature for finding movies.
- Provides genre-based filtering.

### 3. User Authentication
- User login and signup functionality.
- Email and password-based authentication.
- Password hashing using SHA-256.
- Session management using LocalStorage.
- Logout functionality.
- Demo account for testing.

**Demo Credentials:**

- Email: `demo@MubsCine.test`
- Password: `demodemo`

### 4. Showtime Selection
- Displays available showtimes for selected movies.
- Allows users to select their preferred showtime.
- Updates the seat selection interface according to the selected movie and showtime.

### 5. Interactive Seat Selection
- Dynamic seat layout with 64 seats.
- Individual seat selection and deselection.
- Visual identification of available, selected, and booked seats.
- VIP and Regular seat categories.
- Prevents users from selecting already-booked seats.
- Automatically calculates ticket prices.

### 6. Seat Categories and Pricing
Two seat categories are available:

- **Regular:** Standard ticket pricing.
- **VIP:** Additional ₹60 for eligible VIP seats.

### 7. Promotional Discount System

The application supports promotional codes to provide discounts.

| Promo Code | Discount |
|---|---:|
| PROMO10 | 10% OFF |
| VIP50 | 50% OFF |

Users can apply a promotional code before checkout, and the total ticket price is recalculated automatically.

### 8. Simulated Payment System
- Checkout functionality.
- Booking summary before payment.
- Simulated Card Payment.
- Simulated UPI Payment.
- Booking confirmation with a unique booking ID.

**Note:** Payments are simulated for demonstration purposes. No actual financial transactions are processed.

### 9. Booking Management
- Displays user-specific booking history.
- Shows movie names, showtimes, seats, and ticket prices.
- Allows users to view and print tickets.
- Provides booking cancellation functionality.
- Updates seat availability after cancellation.

### 10. Ticket Generation and Printing
- Generates a digital ticket after successful simulated payment.
- Displays booking ID, movie name, showtime, selected seats, category, and total amount.
- Supports opening and printing tickets.

### 11. Data Export
Users can export their booking information in two formats:

- JSON
- CSV

The application also provides an option to clear demo data stored in the browser.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling, layouts, and animations |
| JavaScript (ES6+) | Application logic and interactivity |
| LocalStorage | Client-side data persistence |
| Web Crypto API | SHA-256 password hashing |
| Google Fonts | Inter typography |
| Unsplash / External Image Sources | Movie poster images |

---

## 📂 Project Structure

The project uses a single-file architecture.

```text
MubsCine/
│
├── index.html       # Complete application
│
└── README.md        # Project documentation
```

The `index.html` file contains:

- HTML markup
- Internal CSS styles
- JavaScript functionality
- Application data
- Event listeners
- Authentication logic
- Booking and payment simulation

---

## 🚀 Getting Started

### Prerequisites

You only need:

- A modern web browser (Google Chrome, Microsoft Edge, Firefox, etc.).
- A code editor such as Visual Studio Code.

### Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/MubsCine.git
```

**Step 2: Navigate to the project directory**

```bash
cd MubsCine
```

**Step 3: Open the application**

Open `index.html` directly in your browser.

Alternatively, use the Live Server extension in Visual Studio Code.

**Step 4: Explore the application**

- Enter the application through the welcome screen.
- Browse available movies.
- Register or log in.
- Select a movie and showtime.
- Choose your preferred seats.
- Apply a promotional code.
- Proceed to checkout.
- Complete the simulated payment.
- View or print your ticket.

---

## 💾 Data Storage

MubsCine uses the browser's LocalStorage to store application data.

The following storage keys are used:

| Storage Key | Description |
|---|---|
| `cx_users` | Registered user information |
| `cx_session` | Current logged-in session |
| `cx_bookings` | Movie booking records |

Data remains available in the same browser until it is manually cleared or the browser's site data is removed.

**Important:** LocalStorage is browser-specific. Data is not synchronized across devices or users.

---

## 🔐 Security and Limitations

This project is a frontend demonstration and is not ready for production deployment.

Current limitations include:

- Authentication is handled entirely on the client side.
- Password hashing using SHA-256 does not provide production-grade password security.
- User records and booking data are accessible through browser storage.
- There is no centralized database or backend API.
- Payment processing is simulated.
- Showtime generation is currently dynamic and not connected to a real cinema schedule.
- Seat availability is not synchronized across different users or devices.
- Movie information and poster images use predefined external sources.

### Future Improvements

The following features can be introduced in future versions:

- Firebase Authentication for secure user authentication.
- Cloud Firestore for centralized booking and user management.
- Real-time seat availability updates.
- Backend-based booking validation.
- Payment gateway integration.
- Movie administration dashboard.
- Cinema and theatre management.
- Email and SMS booking confirmations.
- QR-code-based digital tickets.
- Movie reviews and ratings.
- Improved mobile responsiveness.

---

## 🎯 Learning Objectives

This project demonstrates practical implementation of:

1. Frontend web application development.
2. DOM manipulation using JavaScript.
3. Event handling and dynamic UI updates.
4. Client-side authentication concepts.
5. Browser LocalStorage and session management.
6. Interactive seat selection algorithms.
7. Dynamic price calculation and discount logic.
8. Data export using JSON and CSV.
9. Modal-based interfaces.
10. Responsive web design and CSS animations.

---

## 👩‍💻 Developer

**Mubashshera Khan**

B.Tech – Data Science

Developed as a frontend web development project to demonstrate interactive application development using HTML, CSS, and JavaScript.

---

## 📄 License

This project is intended for educational and demonstration purposes. You may modify and extend it for learning and personal projects.

---

**MubsCine – Your Movie. Your Seats. Your Experience.** 🎬
