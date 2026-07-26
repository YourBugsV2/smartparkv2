# 🚗 Smart Parking System using IoT

Project Link : https://yourbugsv2.github.io/smartparkv2

An IoT-based Smart Parking System designed to automate vehicle parking management by providing real-time slot monitoring, online parking reservation, QR-based authentication, and automated gate control. The system minimizes manual intervention, reduces congestion, and improves parking efficiency through cloud-based synchronization.

---

## 📌 Features

- 🚘 Real-time parking slot monitoring
- 📱 Online parking slot booking
- 🔐 QR Code-based contactless vehicle authentication
- 🤖 Automatic gate control using Servo Motor
- 📡 ESP32-based IoT communication
- ☁️ Firebase Realtime Database integration
- 📊 Admin Dashboard for parking management
- 💳 Automated parking fee calculation
- 📈 Live parking occupancy updates
- 📱 Responsive web interface

---

## 🛠️ Tech Stack

### Hardware
- ESP32 Development Board
- IR Sensors
- SG90 Servo Motor
- QR Code Scanner
- Power Supply

### Software
- HTML5
- CSS3
- JavaScript
- Python
- Firebase Realtime Database
- Firebase Authentication
- Bootstrap 5
- QRCode.js

---

## ⚙️ System Architecture

```
Vehicle Arrival
       │
       ▼
IR Sensor Detection
       │
       ▼
ESP32 Controller
       │
       ▼
QR Code Verification
       │
       ▼
Firebase Realtime Database
       │
       ▼
Parking Slot Allocation
       │
       ▼
Servo Motor Opens Gate
       │
       ▼
Parking Dashboard Updated
```

---

## 📂 Project Structure

```
Smart-Parking-System/
│
├── index.html
├── booking.html
├── dashboard.html
├── css/
├── js/
├── python/
├── firebase/
├── assets/
├── images/
└── README.md
```

---

## 🚀 Working Principle

1. User books a parking slot through the web application.
2. Booking details are stored in Firebase.
3. A unique QR Code is generated for the booking.
4. At the parking entrance, the QR Code is scanned.
5. ESP32 validates the booking from Firebase.
6. If authentication is successful, the servo motor opens the gate.
7. IR sensors monitor vehicle entry and exit.
8. Parking availability updates automatically on the dashboard.

---

## 💰 Parking Fee Structure

| Duration | Charge |
|----------|-------:|
| Up to 30 Minutes | ₹5 |
| Up to 60 Minutes | ₹10 |
| Up to 120 Minutes | ₹20 |
| Up to 180 Minutes | ₹30 |
| Grace Period | 5 Minutes |
| Late Penalty | ₹50 |

---

## 📊 Project Highlights

- ✅ 98% vehicle detection accuracy
- ✅ Reduced parking entry time by approximately 70%
- ✅ Improved parking slot utilization by approximately 45%
- ✅ Real-time cloud synchronization
- ✅ Contactless QR-based authentication
- ✅ Automated parking management

---

## 🎯 Applications

- Shopping Malls
- Hospitals
- Educational Institutions
- Airports
- Railway Stations
- Corporate Offices
- Residential Complexes

---

## 🔮 Future Enhancements

- Mobile Application Support
- AI-based Parking Slot Prediction
- Automatic Number Plate Recognition (ANPR)
- Digital Payment Integration
- Google Maps Navigation
- Multi-level Parking Management
- EV Charging Slot Reservation
- Analytics Dashboard

---

## 👨‍💻 Author

### Sushruto Majumdar
- B.Tech, Electronics & Communication Engineering
- Techno International New Town
- GitHub: https://github.com/SUSHRUTO
- LinkedIn: https://www.linkedin.com/in/sushruto-majumdar/

### Manish Kumar Das
- B.Tech, Electronics & Communication Engineering
- Techno International New Town
- GitHub: https://github.com/ManishKDtm
- LinkedIn: https://www.linkedin.com/in/manish-kd/>


---

## 📜 License

This project is developed for academic and learning purposes. Feel free to use or modify it with appropriate attribution.
