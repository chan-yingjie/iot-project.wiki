# Overview
This work addresses the problem of low medication compliance in the elderly through the design and establishment of an IoT-enabled intelligent medication-dispensing system. The system incorporates an ESP32 controller board, infrared sensor module, Wi-Fi module, Firebase cloud database system, and front-end system programmed using the v0.dev platform. 
# Technology Stack and Selection Rationale
* Microcontroller Platform: ESP32 + Arduino C++
Used for device-side control; integrates Wi-Fi, supports Firebase, and has a mature development ecosystem.

* Communication Protocol: Wi-Fi + HTTPS
Enables secure and remote communication; easy to deploy and widely supported.

* Cloud Database: Firebase Firestore
Provides real-time synchronization and a clear data structure; integrates well with both frontend and backend.

* Frontend Framework: React + v0.dev
Supports drag-and-drop visual design; highly responsive and improves development efficiency.

* Data Visualization Library: Chart.js
Offers rich chart types with smooth animation; easy to integrate into frontend applications.

* UI Design Framework: Tailwind CSS + shadcn/ui
Modular and aesthetic; enables fast, mobile-friendly UI development.

* Date/Time Utility Library: Day.js
Lightweight and compatible; ideal for handling date formatting and time logic.

