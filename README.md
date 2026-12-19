
<div align="center">

# 🇮🇳 BharatSafar

### Explore India. Discover Stories. Travel Beyond Boundaries.

A Full-Stack Travel Explorer & Booking Platform built to make discovering and booking India's most beautiful destinations simple, seamless, and enjoyable.

<br/>

<img src="https://img.shields.io/badge/Project-BharatSafar-orange?style=for-the-badge" />
<img src="https://img.shields.io/badge/Frontend-Vanilla%20JS-yellow?style=for-the-badge" />
<img src="https://img.shields.io/badge/Backend-Node.js-green?style=for-the-badge" />
<img src="https://img.shields.io/badge/Database-MongoDB-darkgreen?style=for-the-badge" />

<br/><br/>

<a href="https://bharatsafar.netlify.app/">
  <img src="https://img.shields.io/badge/🌐_Live_Demo-Visit_Website-blue?style=for-the-badge" />
</a>

</div>

---

## 🌍 About BharatSafar

**BharatSafar** is a modern, feature-rich, full-stack travel exploration and booking platform designed to showcase India's incredible destinations.

The platform provides an end-to-end travel experience, allowing users to explore destinations, compare packages, make bookings, complete online payments, manage wishlists, submit reviews, and track booking updates.

It also includes a comprehensive admin dashboard for managing destinations, bookings, customer queries, and platform analytics.

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🔐 Authentication & Security
- User registration and login
- JWT-based authentication
- Bcrypt password hashing
- Password reset functionality
- Protected routes and role-based access
- Remember Me functionality

</td>
<td width="50%">

### 🏞️ Destination Explorer
- Dynamic destination search
- Category-based filtering
- Price range slider
- Price and rating sorting
- Responsive destination cards
- Offline mock-data fallback

</td>
</tr>

<tr>
<td width="50%">

### 🎫 Smart Booking System
- Interactive booking forms
- Client and server-side validation
- Adult and child pricing
- Basic, Premium and Luxury packages
- Custom booking date restrictions
- PDF ticket and invoice generation

</td>
<td width="50%">

### 💳 Payment Integration
- Razorpay payment gateway
- Secure order creation
- HMAC-SHA256 payment verification
- Demo payment simulation
- Callback booking option
- Transaction status management

</td>
</tr>

<tr>
<td width="50%">

### ❤️ Wishlist Management
- Save favourite destinations
- MongoDB-based wishlist sync
- Wishlist dashboard
- Quick booking from wishlist
- Animated wishlist notifications

</td>
<td width="50%">

### 🔔 Dashboard & Notifications
- Personal booking history
- Live notification polling
- Booking confirmation alerts
- Transaction status tracking
- Invoice downloads
- Toast notifications

</td>
</tr>

<tr>
<td width="50%">

### ⭐ Reviews & Ratings
- 1–5 star rating system
- Customer feedback
- Dynamic average ratings
- Destination-wise reviews

</td>
<td width="50%">

### 🛠️ Admin Dashboard
- Booking and revenue analytics
- Active user statistics
- Booking status management
- Destination CRUD operations
- Customer contact management
- Callback payment management

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Responsive UI, animations and dark mode |
| JavaScript (ES6+) | Application logic and API integration |
| jsPDF | PDF ticket and invoice generation |
| Font Awesome 6 | Icons and visual elements |

### Backend
| Technology | Purpose |
|---|---|
| Node.js | Server-side runtime |
| Express.js | REST API development |
| MongoDB | NoSQL database |
| Mongoose | Database modeling |
| JWT | Authentication |
| Bcrypt.js | Password hashing |
| Razorpay SDK | Payment gateway integration |
| Nodemailer | Email notifications |

---

## 🏗️ Application Architecture

```text
              ┌─────────────────────┐
              │     FRONTEND        │
              │   HTML / CSS / JS   │
              └──────────┬──────────┘
                         │
                         │ REST API
                         ▼
              ┌─────────────────────┐
              │    EXPRESS SERVER   │
              │       NODE.JS       │
              └──────────┬──────────┘
                         │
             ┌───────────┼────────────┐
             │           │            │
             ▼           ▼            ▼
       ┌──────────┐ ┌──────────┐ ┌──────────┐
       │ MongoDB  │ │ Razorpay │ │Nodemailer│
       │ Database │ │ Payments │ │  Emails  │
       └──────────┘ └──────────┘ └──────────┘
```

---

## 📂 Project Structure

```text
DECODE-LAB/
│
├── FRONTED/
│   ├── images/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── travel-explorer/
│   ├── config/
│   │   └── db.js
│   │
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── bookingController.js
│   │   ├── destinationController.js
│   │   ├── reviewController.js
│   │   ├── paymentController.js
│   │   └── notificationController.js
│   │
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── data/
│   ├── .env
│   ├── package.json
│   └── server.js
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Sushantt8340/HACKTHON.git
```

### 2. Navigate to Backend

```bash
cd travel-explorer
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
PORT=5000

MONGO_URI=mongodb://127.0.0.1:27017/travel-explorer

JWT_SECRET=your_secure_jwt_secret

# Razorpay Configuration
RAZORPAY_KEY_ID=your_key_id
RAZORPAY_KEY_SECRET=your_key_secret

# Email Configuration
SMTP_HOST=smtp.yourmail.com
SMTP_PORT=587
SMTP_USER=your_email
SMTP_PASS=your_password
```

### 5. Start Backend Server

Development:

```bash
npm run dev
```

Production:

```bash
npm start
```

### 6. Configure Frontend

Update the API URL inside `FRONTED/script.js`.

```javascript
const API_BASE = 'http://localhost:5000/api';
```

Open `FRONTED/index.html` using VS Code Live Server.

---

## 📡 API Endpoints

| Module | Method | Endpoint | Description |
|---|---|---|---|
| Auth | POST | `/api/auth/register` | Register user |
| Auth | POST | `/api/auth/login` | User login |
| Auth | POST | `/api/auth/reset-password` | Reset password |
| Auth | GET | `/api/auth/me` | Get user profile |
| Destinations | GET | `/api/destinations` | Get destinations |
| Destinations | GET | `/api/destinations/:id` | Get destination |
| Bookings | POST | `/api/bookings` | Create booking |
| Bookings | GET | `/api/bookings` | Get bookings |
| Reviews | GET | `/api/reviews/:destId` | Get reviews |
| Reviews | POST | `/api/reviews` | Submit review |
| Notifications | GET | `/api/notifications` | Get notifications |
| Admin | GET | `/api/admin/stats` | Get analytics |
| Admin | GET | `/api/admin/contacts` | Get contact queries |
| Admin | POST | `/api/admin/destinations` | Add destination |
| Admin | DELETE | `/api/admin/destinations/:id` | Delete destination |

---

## 🔒 Security Highlights

- Passwords are hashed using Bcrypt.js.
- JWT authentication protects private API routes.
- Role-based middleware restricts admin operations.
- Payment signatures are verified using HMAC-SHA256.
- Backend validation helps prevent invalid requests.
- Sensitive credentials are maintained through environment variables.

---

## 🚀 Future Improvements

- [ ] AI-powered destination recommendations
- [ ] Weather-based travel suggestions
- [ ] Google Maps integration
- [ ] Advanced analytics and reporting
- [ ] Multi-language support
- [ ] Mobile-first PWA experience

---

## 👨‍💻 Developer

**Sushant Kumar**

Full Stack Developer | B.Tech Computer Science & Engineering

| Platform | Profile |
|---|---|
| GitHub | [Sushantt8340](https://github.com/Sushantt8340) |
| LinkedIn | [Connect with me](https://linkedin.com/in/sushant777) |
| LeetCode | [Sushant_Kushwaha](https://leetcode.com/u/Sushant_Kushwaha/) |
| Live Project | [BharatSafar](https://bharatsafar.netlify.app/) |

---

<div align="center">

### 🇮🇳 Explore Incredible India with BharatSafar!

**Built with ❤️ using JavaScript, Node.js & MongoDB.**

⭐ If you find this project interesting, consider giving it a star!

</div>
