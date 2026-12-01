# 🚀 SmartQueue

**Advanced Multi-Sector Queue Management & Intelligent Counter Allocation System**

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://html.spec.whatwg.org)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://www.w3.org/Style/CSS/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

---

## 📌 Overview

**SmartQueue** is a next-generation queue management and counter allocation ecosystem designed to eliminate physical waiting lines, streamline customer throughput, and optimize staff workflows across public and commercial institutions.

The system features a **dual-platform architecture**:
1. **Cross-Platform Mobile App (Flutter & Firebase)**: Empowers visitors with real-time digital queue passes, QR codes, turn count-down notifications, and an AI-driven virtual assistant.
2. **Interactive Web Kiosk & Live TV Display (HTML5/CSS3/JavaScript)**: Provides self-service ticket generation, public digital signage boards with synthetic audio chimes and voice announcements, and a dedicated staff administration console.

---

## 📸 Visual Showcase

<div align="center">
  <img src="assets/images/hero_banner.jpg" alt="SmartQueue Banner" width="100%" style="border-radius: 12px; margin-bottom: 12px;" />
</div>

---

## ✨ Key Features

### 🏢 1. Multi-Sector Counter Routing
Automatic routing of visitor requests to specialized desks with sector-specific token prefixes and custom service handling:
* **Hospital & Healthcare (`H`)** ➔ Medical & Clinical Care Desks
* **Citizen Service Center (`S`)** ➔ E-Governance & Documentation Desks
* **General Store & Supermarket (`G`)** ➔ Retail & Bulk Provisions Checkout
* **Bank & Financial Services (`B`)** ➔ Banking, KYC & Teller Desks

### 🎫 2. Instant Digital Token & QR Passes
* Generates instant tokens with customizable visitor requirements and notes.
* Real-time wait time calculation based on average sector service duration.
* Dynamic status tracking: **Waiting** ➔ **Serving** ➔ **Completed**.
* QR code generation for quick scanning at physical verification desks.

### 📢 3. Live TV Display Board with Audio & Speech Synthesis
* Full-screen responsive public digital signage displaying currently active tokens by desk.
* Integrated Web Audio API synthetic chime ("ding-dong").
* Automated voice announcer using the Web Speech Synthesis API (`"Token H01, please proceed to Counter 1"`).
* Cross-tab reactive synchronization using `BroadcastChannel`.

### 🤖 4. Context-Aware AI Queue Assistant
* Real-time query resolution regarding current queue position, estimated wait time, and readiness alerts (*"Get ready! After 2 members it's your turn!"*).
* Knowledge base answering questions on required documents, department locations, and service guidelines across all supported sectors.

### 📊 5. Staff & Admin Command Console
* Real-time Key Performance Indicators (KPIs): Waiting Count, Serving Count, Completed Count.
* One-click desk management: Call Next, Start Serving, Mark Completed, or Cancel.
* Persistent state synchronization via Cloud Firestore (Mobile) and Reactive Local Storage with cross-window broadcast (Web).

### 🌓 6. Modern Glassmorphism UI & Theme Engine
* Fully responsive interface built with modern CSS custom properties and JetBrains Mono / Outfit typography.
* Dynamic one-click Dark / Light mode switching with local persistence.

---

## 🏢 Multi-Sector Catalog & Counter Mapping

| Sector | Prefix | Assigned Counter | Example Services | Avg. Time |
| :--- | :---: | :--- | :--- | :---: |
| **Hospital & Healthcare** | `H` | **Counter 1** (Medical & Clinical Care) | Oncology, Cardiology, Neurology, Orthopedics, General Medicine, Pediatrics, Dental | 4–8 mins |
| **Citizen Service Center** | `S` | **Counter 2** (Citizen E-Governance Desk) | Aadhaar Enrollment/Updates, PAN Application, Passport/Visa, Voter ID & DL, Income/Caste Certificates | 4–6 mins |
| **General Store & Supermarket** | `G` | **Counter 3** (Retail & Provisions Checkout) | Grains & Flours (Maida, Sugar, Rice, Wheat), Personal Care & Soaps, Snacks & Beverages, Dairy & Bakery | 2–4 mins |
| **Bank & Financial Services** | `B` | **Counter 4** (Banking & Teller Desk) | Account Opening, Phone Linking, PAN/Aadhaar KYC, Cash Deposit/Withdrawal, Loans & Fixed Deposits | 3–7 mins |

---

## 🛠️ Tech Stack & Architecture

### Mobile Application (Flutter)
* **Framework**: [Flutter](https://flutter.dev) (Dart SDK `>=3.0.0 <4.0.0`)
* **Authentication**: [Firebase Authentication](https://firebase.google.com/products/auth) & Google Sign-In
* **Database**: [Cloud Firestore](https://firebase.google.com/products/firestore) & [Firebase Realtime Database](https://firebase.google.com/products/realtime-database)
* **Hardware Integration**: [mobile_scanner](https://pub.dev/packages/mobile_scanner) for QR code recognition
* **Architecture**: Model-View-Service with streams and reactive state management

### Web Application & Digital Signage
* **Markup & Structure**: HTML5 with semantic accessible elements
* **Styling**: Modern CSS3, CSS Grid, Flexbox, Glassmorphism, CSS Custom Properties (Variables)
* **Scripting**: Vanilla ES6+ JavaScript (Object-Oriented, Event-Driven)
* **Audio & Speech**: Web Audio API (Chime generation) + Web Speech Synthesis API
* **State & Sync**: `BroadcastChannel` API for instantaneous cross-tab and cross-window coordination
* **Built-in Server**: Lightweight PowerShell HTTP server (`serve.ps1`)

---

## 📂 Project Structure

```plaintext
SmartQueue_Master_Full_Code/
├── .dart_tool/                  # Flutter environment metadata
├── android/                     # Android native project files
│   └── app/src/main/            # Native Android manifest and configurations
├── assets/
│   └── images/                  # Mockups, banners, and graphical assets
│       ├── hero_banner.jpg
│       └── mobile_mockup.jpg
├── css/
│   └── styles.css               # Core styling, responsive layouts & themes
├── js/
│   ├── ai-assistant.js          # Web AI assistant engine & NLP query processor
│   ├── app.js                   # UI controllers, kiosk bindings & event listeners
│   ├── catalog.js               # Multi-sector catalog and counter configuration
│   └── store.js                 # Reactive state store, broadcast channel & audio synthesizer
├── lib/                         # Flutter mobile application codebase
│   ├── main.dart                # Mobile app entry point and navigation routing
│   ├── models/
│   │   └── service_catalog.dart # Sector, service item, and counter data models
│   ├── screens/
│   │   ├── gmail_login_screen.dart        # Dual-role authentication screen
│   │   ├── admin/
│   │   │   └── admin_dashboard_screen.dart# Staff live queue management console
│   │   └── user/
│   │       ├── registration_screen.dart   # Service selection & token creation
│   │       ├── user_home_screen.dart      # Sector discovery dashboard
│   │       └── waiting_status_screen.dart # Real-time digital pass & AI chat
│   ├── services/
│   │   └── ai_chatbot_service.dart        # Mobile AI assistant implementation
│   └── theme/
│       └── app_theme.dart                 # Colors, typography, and widget themes
├── web/                         # Mirrored web assets for web deployment
├── index.html                   # Interactive Web Kiosk, TV Board & Staff Console
├── pubspec.yaml                 # Flutter dependencies and project metadata
├── pubspec.lock                 # Pinned Flutter dependency versions
├── serve.ps1                    # PowerShell local HTTP server utility
└── README.md                    # Project documentation
```

---

## 🚀 Getting Started

### 1. Prerequisites
* **For Web App**: Any modern web browser (Google Chrome, Microsoft Edge, Firefox, Safari).
* **For Mobile App**:
  * [Flutter SDK](https://docs.flutter.dev/get-started/install) (`>= 3.0.0`)
  * [Android Studio](https://developer.android.com/studio) or VS Code with Flutter extension
  * Android Device or Emulator running Android 7.0 (API level 24) or higher

---

### 2. Running the Web Application (Kiosk & TV Display)

You can launch the web portal using the included PowerShell server script or any standard static server:

#### Option A: Using the Included PowerShell Server (Windows)
```powershell
# Open PowerShell in the project directory
.\serve.ps1 -Port 8080
```
Open your browser and navigate to:
```
http://localhost:8080
```

#### Option B: Using Python
```bash
python -m http.server 8080
```

#### Option C: Using Node.js `npx`
```bash
npx serve . -p 8080
```

---

### 3. Running the Flutter Mobile App

#### Step 1: Install Dependencies
```bash
flutter pub get
```

#### Step 2: Configure Firebase
1. Create a project in the [Firebase Console](https://console.firebase.google.com).
2. Enable **Authentication** (Email/Password & Google Sign-In) and **Cloud Firestore**.
3. Register your Android app package name (defined in `android/app/build.gradle`).
4. Download the `google-services.json` file and place it in `android/app/`.

#### Step 3: Launch on an Emulator or Connected Device
```bash
flutter run
```

---

## 🧭 User Workflows

```mermaid
flowchart TD
    A[Visitor Arrives] --> B{Choose Platform}
    B -->|Mobile App| C[Login / Register]
    B -->|Self-Service Kiosk| D[Web Kiosk Terminal]
    
    C --> E[Select Sector & Service]
    D --> E
    
    E --> F[Generate Digital Token Pass]
    F --> G[Assigned to Specific Counter]
    
    G --> H[Live Status Tracking & AI Assistant]
    H --> I[Public TV Board Notification + Voice Chime]
    
    I --> J[Proceed to Desk for Service]
    J --> K[Staff Marks Token Completed]
```

1. **Customer / Visitor**:
   * Browses available sectors (Hospital, Citizen Center, Supermarket, Bank).
   * Selects required service and provides notes or symptoms.
   * Receives an instant digital token pass with live position countdown and estimated wait time.
   * Interacts with the AI Assistant for preparation advice and document checks.

2. **Public TV Display**:
   * Displays the current token being served at each counter.
   * Triggers an audible chime and voice callout when a counter advances to the next token.

3. **Staff / Counter Administrator**:
   * Logs into the Staff Console / Admin Dashboard.
   * Views real-time queue metrics (Waiting, Serving, Completed).
   * Calls the next citizen in line, marks service as completed, or clears queues.

---

## 🤖 AI Assistant Capabilities

The integrated AI assistant answers customer inquiries in real time:

* **Queue Status & Turn Forecasts**:
  * *"When is my turn?"*
  * *"How many people are ahead of me?"*
  * *"What is my estimated wait time?"*
* **Sector-Specific Guidance**:
  * **Hospital**: Guidance on oncologists, cardiologists, required past biopsy reports, ECG tests, and medical records.
  * **Citizen Services**: Required identity proofs for Aadhaar updates, PAN Form 49A, Passport Tatkaal procedures, and revenue certificates.
  * **Supermarket**: Real-time counter location for raw grains, flour, sugar, soaps, detergents, dairy, and express checkout.
  * **Banking**: Checklist for opening savings accounts, linking phone numbers to bank accounts, KYC biometric updates, and cash teller services.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/NewFeature`).
3. Commit your changes (`git commit -m 'Add NewFeature'`).
4. Push to the branch (`git push origin feature/NewFeature`).
5. Open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<div align="center">
  <sub>Built with ❤️ for frictionless public service and smart enterprise operations.</sub>
</div>
