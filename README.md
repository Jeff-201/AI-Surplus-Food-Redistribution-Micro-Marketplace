# AI-Surplus-Food-Redistribution-Micro-Marketplace
# 🌍 AI-Powered Surplus Food Redistribution Micro-Marketplace

A smart, scalable platform that connects food donors, micro-market sellers, and recipients to reduce waste and promote food equity. Built with AI, mobile payments, and real-time alerts, this system empowers communities to redistribute surplus food efficiently and ethically.

---

## 🚀 Project Vision

Millions of tons of food go to waste every year while communities face hunger. This project leverages AI and mobile technology to create a decentralized micro-marketplace where surplus food can be donated, sold, or redistributed—ensuring nothing edible goes to waste.

---

## 🧩 Key Features

- 🛒 **Micro-Market Listings**: Sellers can list surplus food items with price, quantity, and expiry details.
- 🔐 **Secure Authentication**: Role-based access using JWT or OAuth (Google/Facebook).
- 💳 **M-Pesa Payment Integration**: Real-time mobile money payments via Safaricom Daraja API.
- 📊 **Admin Dashboard**: Analytics on donations, transactions, and CSR impact reporting.
- 📣 **AI Alerts**: Predictive expiry alerts and smart matching between donors and recipients.
- ✉️ **Email/SMS Notifications**: Automated alerts for expiring items and matched needs.
- 🐳 **Dockerized Deployment**: Scalable setup with Docker, Nginx, and Gunicorn.

---

## 🛠️ Tech Stack

| Layer         | Technology                          |
|--------------|--------------------------------------|
| Backend       | Flask (Python)                      |
| Frontend      | HTML, CSS, JavaScript               |
| Database      | MySQL                               |
| AI Logic      | Custom ML models (expiry prediction, matching) |
| Auth          | JWT / OAuth via Flask-JWT-Extended or Flask-Dance |
| Payments      | M-Pesa Daraja API                   |
| Alerts        | SMTP (Email), Twilio (SMS)          |
| Deployment    | Docker, Nginx, Gunicorn             |

---

## 📦 Installation

```bash
git clone https://github.com/yourusername/ai-food-marketplace.git
cd ai-food-marketplace
pip install -r requirements.txt
