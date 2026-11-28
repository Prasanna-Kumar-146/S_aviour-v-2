# S_aviour-v-2
test model 2
🩸 Saviour - Blood Donation & Management Platform

❤️ About the Project

Saviour is a modern, healthcare-grade Blood Donation & Emergency Management platform designed to connect verified blood donors and patients in urgent need quickly, safely, and privately. Built with a calm medical interface and clean-state architecture, Saviour enforces clinical eligibility rules, protects personal user records, provides public impact visibility, and streamlines emergency coordination through automated SMS and WhatsApp alerts.

✨ Features

🩸 Donor Registration: Guided 3-step onboarding with age validation (18–65), automatic age calculation from date of birth, gender-based recovery rules, and clinical eligibility screening.

🏥 Receiver Registration: Dedicated registration for patients, families, and hospital attendants (plus a Both dual-role option).

🧬 Blood Matching: Privacy-scoped ABO/Rh cross-compatibility matching filtered strictly by blood group, location, and clinical availability.

🚨 Emergency Requests: 3-step request wizard with automatic urgency escalation (Low → Medium → High → Priority) as days count down.

📱 SMS Notifications: Automated mobile SMS alerts for Registration Success, Emergency Blood Request Nearby, New Blood Match Found, Request Accepted, and Donation Confirmation.

💬 WhatsApp Integration: 1-tap WhatsApp messages pre-filled with verified IDs, blood group details, and Google Maps hospital links.

👤 Personal Dashboards: Individual member dashboards showing My Profile, My Blood Group, My Donation History, My Requests, Matches Found, Donations Completed, and Lives Helped.

🛡️ Admin Analytics: PIN-protected Developer/Admin Vault with full user CRUD, blood group distribution, downloadable reports, CSV/JSON exports, and database reset controls.

🚀 Installation

Download or Clone the Project:

git clone https://github.com/your-org/saviour-blood-platform.git
cd saviour-blood-platform


Run the Application:

Double-click index.html to open directly in any modern web browser, or serve locally:

npx serve .


Developer / Admin Access:

Select Developer / Admin Restricted Access (or 🔒 Admin) and enter passcode: SAVIOUR-ADMIN.

📂 Project Structure

saviour-blood-platform/
├── index.html                  # Complete application entry & UI shell
├── README.md                   # Platform documentation
├── components/                 # Navbar, toast notifications & modals
├── pages/                      # Auth Gate, User Portal & Admin Vault views
├── services/                   # Storage, SMS gateway & analytics services
├── utils/                      # Input sanitization & validation helpers
├── data/                       # ABO/Rh compatibility matrix & initial clean state
└── assets/                     # Healthcare color tokens & visual styling


🔒 Security Features

Private Data Management: Complete user records, personal contact details, and CSV/JSON exports are accessible only to the Developer/Admin Vault.

Privacy-Scoped User Visibility: Regular members only see compatible emergency requests and eligible matching donors for their own active requests.

Duplicate & Input Protection: Blocks duplicate registrations by mobile number or email, validates 10-digit mobile numbers ([6-9]\d{9}), and sanitizes inputs.

Clean-State Launch: Zero preloaded demo or sample records; only real registered users appear after deployment.

📊 Dashboard Features

Public Impact Dashboard: Displays real-time totals for Registered Users 👥, Total Donors ❤️, Total Receivers 🏥, Blood Requests 🩸, Successful Donations ✅, and Lives Saved 🏆.

Individual User Dashboard: Displays each user's private profile, blood group, requests, matches found, donations completed, lives helped, and personal SMS/WhatsApp alerts.

Developer / Admin Panel: Provides full records management, blood group distribution, downloadable reports, and CSV/JSON exports.

🛠 Technologies Used

Frontend: HTML5, Responsive Mobile-First Layout

Styling: Tailwind CSS (#DC2626 Primary, #FEE2E2 Secondary, #2563EB Accent, #16A34A Success, #F8FAFC Background, #FFFFFF Cards, #334155 Text)

Typography: Google Fonts (Plus Jakarta Sans & Cinzel Decorative)

Logic & Integrations: Vanilla JavaScript (ES6+), Web Storage API, Blob File Export, and WhatsApp Deep Links (wa.me)

🎯 Future Enhancements

Cloud Database Sync: Real-time multi-device persistence via Firebase or PostgreSQL.

Live Telecom SMS & OTP API: Carrier-grade SMS and OTP verification via Twilio or MSG91.

Live GPS Distance Calculation: Real-time kilometer proximity and turn-by-turn hospital routing.

Blood Bank Inventory: Live whole blood, platelet, and plasma stock tracking.

👨‍💻 Developer

Platform: Saviour — Blood Donation & Emergency Management Platform

Release: v2.0 Production Clean-State Edition
