# System Requirements

## Functional Requirements

### Authentication and Authorization
- המערכת תאפשר התחברות ומתן הרשאות מתאימות
- System shall provide login functionality and appropriate permissions management
- Two-level management system (Administrative and Gmach managers)

### Multilingual Support
- המערכת תתמוך בשפות עברית, אנגלית וערבית
- System shall support Hebrew, English, and Arabic languages
- Interface elements and content must support RTL and LTR layouts

### Booking Management
- המערכת תאפשר למנהלים לתעד ולהציג הזמנות שבוצעו
- System shall allow managers to record and display completed bookings
- Booking history must be maintained and searchable

### Inventory Management
- המערכת תוודא זמינות מוצרים ותמנע התנגשויות
- System shall verify product availability and prevent scheduling conflicts
- Real-time inventory tracking and conflict prevention

### Maintenance Tracking
- המערכת תאפשר לסמן מוצרים פגומים ולהוציאם זמנית מהמלאי עד לתיקון
- System shall allow marking damaged items and temporary removal from inventory
- Maintenance status tracking and reporting

## Non-Functional Requirements

### Performance
- המערכת תתמוך בתפעול של עד ל 100 הזמנות אקטיביות
- System shall support up to 100 active bookings simultaneously
- סריקת הברקוד והוספת מוצרים לרשימת ייקח לא יותר מ-2 שניות
- Barcode scanning and item addition shall take no more than 2 seconds

### Design
- האתר יהיה מעוצב לפי דרישות העמותה
- Website design shall comply with organization requirements
- Consistent branding and user interface

### Communication
- המערכת תאפשר שליחת אישור הזמנה ללקוחות לפי מספר פאלפון
- System shall support sending booking confirmations via phone number
- SMS integration for notifications

### Maintainability
- המערכת תאפשר תחזוקה קלה ועדכון פרטי מוצרים ללא השבתת המערכת
- System shall allow easy maintenance and product updates without system downtime
- Zero-downtime updates for routine maintenance