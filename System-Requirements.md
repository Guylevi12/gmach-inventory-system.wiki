# System Requirements – Gmach Inventory System

## ✅ Functional Requirements

### 🔐 Authentication and Authorization
- The system shall provide login functionality using a username and password.
- Upon login, users will be redirected to role-based dashboards.
- The system will support **three user roles**:
  - **Administrative Manager** – full access: inventory management, user management, bookings, and reporting.
  - **Gmach Manager** – limited access: view and approve bookings, mark returned or damaged items.
  - **Gmach User** – basic access: login, view catalog, and request item bookings.

> ⚠️ This replaces the former “two-level management system” definition to reflect the actual use case diagram.

---

### 🌐 Multilingual Support
- The system shall support Hebrew (RTL), English, and Arabic (LTR).
- All interface elements and messages shall be fully localized per the selected language.

---

### 📅 Booking Management
- Managers shall be able to create, approve, and manage bookings for upcoming events.
- Each booking shall include the event date, item list, and the user’s contact number.
- A confirmation message shall be sent via SMS upon booking approval.
- Booking history shall be searchable by date and user.

---

### 📦 Inventory Management
- The system shall track item availability in real-time and prevent booking conflicts.
- Each product shall have a unique ID or scannable barcode.
- Only administrative managers can add, edit, or remove products from the inventory.

---

### 🛠️ Maintenance Tracking
- Damaged items can be flagged and temporarily removed from availability.
- Maintenance status and history shall be tracked and included in reports.

---

## ⚙️ Non-Functional Requirements

### 🚀 Performance
- The system shall support up to 100 active bookings at any given time.
- Barcode scanning and item addition shall be completed in under 2 seconds.

---

### 🎨 Design
- The system interface shall follow the branding and visual guidelines of the organization.
- The website shall be fully responsive and function properly on desktops and mobile devices.

---

### 📲 Communication
- The system shall send SMS confirmations to users upon booking approval.
- An external SMS gateway shall be used to deliver messages reliably.

---

### 🧰 Maintainability
- The system shall support **zero-downtime** updates for routine maintenance.
- Admins shall be able to update product details and content without interrupting active users.

