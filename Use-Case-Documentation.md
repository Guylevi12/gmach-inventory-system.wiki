# Use Case Documentation

![Use Case Diagram] (./https://github.com/user-attachments/assets/03b3f0a1-f20e-4778-a991-cf99d324279f)

## System Actors
1. **Administrative Manager (מנהל אדמיניסטרטיבי)**
   - Primary system administrator
   - Has full system access and management capabilities

2. **Gmach Manager (מנהל גמ"ח)**
   - Handles day-to-day operations
   - Manages inventory and bookings

3. **Gmach User (משתמש גמ"ח)**
   - Borrows items from the Gmach
   - Views available items and makes reservations

4. **Database (DB)**
   - System database storing all information

## Use Cases

### Administrative Manager Use Cases
1. **Gmach Manager Management (ניהול מנהלי גמ"ח)**
   - Add/remove Gmach managers
   - Manage manager permissions
   - View manager activities

2. **Product Management (ניהול מוצרים)**
   - Add new products to inventory
   - Update product information
   - Manage product categories

3. **Login (התחברות)**
   - Secure system access
   - Role-based authentication

4. **Product Scanning (סריקת מוצרים)**
   - Scan product barcodes
   - Update inventory via scanning

5. **History View (היסטוריה המחנה)**
   - View system history
   - Access audit logs

### Gmach Manager Use Cases
1. **Login (התחברות)**
   - Manager-level system access
   - Restricted permissions

2. **Order Verification (אימות הזמנה)**
   - Verify order details
   - Check availability
   - Extends to SMS verification (אישור הזמנה במייל)

3. **Product Lending (השאלת מוצרים)**
   - Process item lending
   - Track item status
   - Manage returns

4. **Catalog Display (צפיה בקטלוג)**
   - View available items
   - Check item status
   - View lending history

### Gmach User Use Cases
1. **Login (התחברות)**
   - Basic user access
   - View personal lending history

2. **Product Lending (השאלת מוצרים)**
   - Request items
   - View available items

3. **Catalog Display (צפיה בקטלוג)**
   - Browse available items
   - View item details

## Use Case Relationships
- **Extension Relationships**
  - Order verification extends to SMS verification
  - Product management includes scanning capabilities

- **Inclusion Relationships**
  - All use cases include login authentication
  - Product lending includes availability checking

## Security Considerations
- Role-based access control for different user types
- Secure authentication for all users
- Audit logging of all actions
- Data privacy protection

## Business Rules
1. **Product Lending**
   - Check for scheduling conflicts
   - Verify item availability
   - Track lending duration

2. **User Management**
   - Different permission levels
   - Activity monitoring
   - Access restrictions

3. **Inventory Management**
   - Real-time availability tracking
   - Maintenance status tracking
   - Automatic notifications