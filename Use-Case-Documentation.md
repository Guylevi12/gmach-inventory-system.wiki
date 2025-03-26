# Use Case Documentation

![Use Case Diagram] (
![Screenshot 2025-03-26 190203](https://github.com/user-attachments/assets/ff5197a4-d3fb-4d07-893c-970250bcb1e2)
)

## System Actors
1. **Administrative Manager **
   - Primary system administrator
   - Has full system access and management capabilities

2. **Gmach Manager **
   - Handles day-to-day operations
   - Manages inventory and bookings

3. **Gmach User **
   - Borrows items from the Gmach
   - Views available items and makes reservations

4. **Database (DB)**
   - System database storing all information

## Use Cases

### Administrative Manager Use Cases
1. **Gmach Manager Management **
   - Add/remove Gmach managers
   - Manage manager permissions
   - View manager activities

2. **Product Management **
   - Add new products to inventory
   - Update product information
   - Manage product categories

3. **Login (התחברות)**
   - Secure system access
   - Role-based authentication

4. **Product Scanning **
   - Scan product barcodes
   - Update inventory via scanning

5. **History View **
   - View system history
   - Access audit logs

### Gmach Manager Use Cases
1. **Login **
   - Manager-level system access
   - Restricted permissions

2. **Order Verification **
   - Verify order details
   - Check availability
   - Extends to SMS verification 

3. **Product Lending **
   - Process item lending
   - Track item status
   - Manage returns

4. **Catalog Display **
   - View available items
   - Check item status
   - View lending history

### Gmach User Use Cases
1. **Login **
   - Basic user access
   - View personal lending history

2. **Product Lending **
   - Request items
   - View available items

3. **Catalog Display **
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