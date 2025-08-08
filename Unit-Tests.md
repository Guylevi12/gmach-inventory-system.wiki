# Unit Tests

## 🧪 Testing Strategy Overview
The Gmach Management System employs comprehensive unit testing to ensure reliability, security, and functionality across all system components. Our testing strategy covers product management, order processing, inventory control, user authentication, and data management with a focus on critical user journeys, data integrity, and role-based access control.

---

## 📋 Test Coverage Areas
- **Product Management & Inventory** (Tests UT001–UT005)
- **Order Processing & Management** (Tests UT006–UT012)
- **User Authentication & System Validation** (Tests UT013–UT015)
- **Data Management & Export** (Tests UT016–UT017)

---

## 🛒 Product Management & Inventory Tests

### UT001: Admin Adds New Product Successfully
**Component:** Product Management System  
**User Role:** Administrator  
**Pre-Condition:** Admin is logged in with product management privileges  

**Test Steps:**
1. Navigate to inventory management section
2. Click "Add New Product" button
3. Select product from dropdown: "Office Chair"
4. Enter quantity: 5
5. Upload product image: chair.jpg
6. Click "Save Product"

**Test Data (Inputs):**
- Product Name: "Office Chair"
- Quantity: 5
- Image: chair.jpg

**Expected Results:**
- Product saved successfully to database
- Confirmation message: "Product added successfully"
- Product appears in inventory list with quantity 5
- Activity logged in audit trail

### UT002: Product Creation with Invalid Data
**Component:** Product Validation System  
**User Role:** Administrator  
**Pre-Condition:** Admin logged in to product management  

**Test Steps:**
1. Navigate to "Add New Product" form
2. Leave product dropdown unselected
3. Enter negative quantity: -2
4. Attempt to save product

**Test Data (Inputs):**
- Product: (No selection)
- Quantity: -2

**Expected Results:**
- Form validation prevents submission
- Error messages displayed:
  - "Please select a product from the list"
  - "Quantity must be positive number"
- User remains in product creation form

### UT003: Admin Edits Existing Product
**Component:** Product Update System  
**User Role:** Administrator  
**Pre-Condition:** Product "Table" exists with quantity 3  

**Test Steps:**
1. Navigate to inventory list
2. Click "Edit" next to "Table"
3. Change quantity from 3 to 8
4. Click "Save Changes"

**Test Data (Inputs):**
- Product: "Table"
- Current Quantity: 3
- New Quantity: 8

**Expected Results:**
- Product quantity updated to 8 in database
- Success message: "Product updated successfully"
- Inventory list reflects new quantity

### UT004: Product Search with Various Results
**Component:** Product Search System  
**User Role:** Any authenticated user  
**Pre-Condition:** Inventory contains: "Office Chair", "Plastic Chair", "Table"  

**Test Steps:**
1. Enter "chair" in search box
2. Click search button
3. Enter "computer" (not in inventory)
4. Execute search

**Test Data (Inputs):**
- Search Term 1: "chair"
- Search Term 2: "computer"

**Expected Results:**
- First search: Displays "Office Chair", "Plastic Chair"
- Second search: "No products found for 'computer'"
- Search functionality handles both scenarios properly

### UT005: Product Deletion and Restoration
**Component:** Product Lifecycle Management  
**User Role:** Administrator  
**Pre-Condition:** Product "Cabinet" exists in active inventory  

**Test Steps:**
1. Click "Delete" next to "Cabinet"
2. Confirm deletion in popup
3. Navigate to "Deleted Products" section
4. Click "Restore" next to "Cabinet"

**Test Data (Inputs):**
- Product: "Cabinet"
- Action: Delete → Restore

**Expected Results:**
- Product moved to deleted items archive
- Product restored to active inventory
- All product data remains intact

---

## 📦 Order Processing & Management Tests

### UT006: Customer Creates New Order Successfully
**Component:** Order Creation System  
**User Role:** Customer/Administrator  
**Pre-Condition:** Inventory available: Chair (10), Table (5)  

**Test Steps:**
1. Navigate to "New Order" section
2. Fill customer name: "Yossi Cohen"
3. Enter phone: "052-1234567"
4. Select products: Chair (2), Table (1)
5. Submit order

**Test Data (Inputs):**
- Customer: "Yossi Cohen"
- Phone: "052-1234567"
- Products: Chair (2), Table (1)

**Expected Results:**
- Order created with unique ID #1001
- Order status: "Pending Approval"
- Order appears in management dashboard
- Customer receives order confirmation

### UT007: Order Creation with Missing Data
**Component:** Order Validation System  
**User Role:** Customer/Administrator  
**Pre-Condition:** Order creation form accessible  

**Test Steps:**
1. Navigate to order creation
2. Leave customer name empty
3. Enter invalid phone: "123"
4. Select no products
5. Attempt submission

**Test Data (Inputs):**
- Customer Name: (empty)
- Phone: "123"
- Products: (none selected)

**Expected Results:**
- Validation errors displayed:
  - "Customer name is required"
  - "Phone number invalid (10 digits required)"
  - "Please select at least one product"
- Order not created

### UT008: Order Quantity Exceeds Inventory
**Component:** Inventory Validation  
**User Role:** Customer/Administrator  
**Pre-Condition:** Chair inventory: 3 units available  

**Test Steps:**
1. Create new order with valid customer data
2. Select Chair with quantity: 5
3. Attempt to submit order

**Test Data (Inputs):**
- Customer: "Danny Levi"
- Phone: "054-9876543"
- Chair Requested: 5
- Chair Available: 3

**Expected Results:**
- Error message: "Requested quantity (5) exceeds available inventory (3)"
- Suggestion to adjust quantity
- Order not created

### UT009: Admin Approves Pending Order
**Component:** Order Approval System  
**User Role:** Administrator  
**Pre-Condition:** Order #1001 status "Pending", sufficient inventory  

**Test Steps:**
1. Navigate to "Pending Orders"
2. Locate order #1001
3. Click "Approve" button
4. Confirm approval

**Test Data (Inputs):**
- Order: #1001
- Products: Chair (2), Table (1)
- Inventory: Chair (10), Table (5)

**Expected Results:**
- Order status changed to "Approved"
- Inventory updated: Chair (8), Table (4)
- Customer notification sent
- Approval timestamp recorded

### UT010: Order Operations Error Handling
**Component:** Order Error Management  
**User Role:** Administrator  
**Pre-Condition:** Various order scenarios  

**Test Steps:**
1. Access non-existent order URL: `/approve?id=9999`
2. Attempt to approve order requiring Chair (5) with only 2 available

**Test Data (Inputs):**
- Non-existent Order: #9999
- Required: Chair (5)
- Available: Chair (2)

**Expected Results:**
- Error: "Order #9999 not found"
- Error: "Cannot approve - insufficient inventory"
- Appropriate error handling without system crash

### UT011: Order Modification and Notes
**Component:** Order Update System  
**User Role:** Administrator  
**Pre-Condition:** Order #1005 pending with Chair (2)  

**Test Steps:**
1. Open order #1005 details
2. Change Chair quantity from 2 to 3
3. Save changes
4. Add note: "Customer requested return period"
5. Save note

**Test Data (Inputs):**
- Order: #1005
- Quantity Change: Chair 2→3
- Note: "Customer requested return period"

**Expected Results:**
- Order updated successfully
- Change logged in order history
- Note saved with timestamp
- Note visible in order details

### UT012: Order Status Management
**Component:** Order Lifecycle System  
**User Role:** Administrator  
**Pre-Condition:** Order #1003 already approved  

**Test Steps:**
1. Navigate to orders list
2. Locate order #1003 (approved status)
3. Verify approve button behavior

**Test Data (Inputs):**
- Order: #1003
- Current Status: "Approved"
- Approval Date: Previous date

**Expected Results:**
- Approve button disabled or hidden
- Info message: "Order already approved on [date]"
- No duplicate approvals possible

---

## 👤 User Authentication & System Validation Tests

### UT013: User Registration and Login Flow
**Component:** Authentication System  
**User Role:** Unregistered/Registered User  
**Pre-Condition:** Registration system active  

**Test Steps:**
1. Navigate to registration page
2. Fill valid data: "Moshe Levi", newuser@gmail.com, SecurePass123!
3. Submit registration
4. Login with registered credentials
5. Attempt login with wrong password

**Test Data (Inputs):**
- Name: "Moshe Levi"
- Email: newuser@gmail.com
- Password: SecurePass123!
- Wrong Password: InvalidPass

**Expected Results:**
- Account created successfully
- Verification email sent
- Successful login to dashboard
- Failed login shows error message

### UT014: Input Validation Across System
**Component:** System-Wide Validation  
**User Role:** Any system user  
**Pre-Condition:** All forms accessible  

**Test Steps:**
1. Test email validation: "invalid-email"
2. Test phone validation: "abc123"
3. Test special characters: "@@##$$"
4. Test required field validation

**Test Data (Inputs):**
- Invalid Email: "invalid-email"
- Invalid Phone: "abc123"
- Special Characters: "@@##$$"
- Empty Required Fields

**Expected Results:**
- Appropriate validation messages for each scenario
- Form submission prevented for invalid data
- Clear format examples provided
- System remains stable under all inputs

### UT015: Role-Based Access Control
**Component:** Security & Authorization  
**User Role:** Admin/Regular User  
**Pre-Condition:** Different user roles configured  

**Test Steps:**
1. Login as admin user
2. Access product management functions
3. Login as regular user
4. Attempt to access admin functions

**Test Data (Inputs):**
- Admin Account: admin@gmach.com
- Regular Account: user@gmach.com
- Restricted Function: Product Management

**Expected Results:**
- Admin: Full access to all functions
- Regular User: Access denied to admin functions
- Clear permission error messages
- Security boundaries maintained

---

## 📊 Data Management & Export Tests

### UT016: Admin Creates New User Account
**Component:** User Management System  
**User Role:** Administrator  
**Pre-Condition:** Admin is logged in with user creation privileges  

**Test Steps:**
1. Navigate to user management section
2. Click "Add New User" button
3. Fill in required user fields (name, email, role)
4. Select user role: "Staff Member"
5. Click "Create User" button
6. Verify confirmation message displayed

**Test Data (Inputs):**
- Name: "Sarah Johnson"
- Email: sarah.johnson@gmach.com
- Role: Staff Member
- Password: Auto-generated secure password

**Expected Results:**
- User account created successfully
- Confirmation email sent to new user
- User appears in user management list
- Appropriate role permissions assigned
- Activity logged in audit trail

### UT017: Admin Exports Data to Excel
**Component:** Data Export System  
**User Role:** Administrator  
**Pre-Condition:** Admin is logged in, products and orders exist in system  

**Test Steps:**
1. Navigate to inventory management
2. Select data for export (products/orders)
3. Click "Export to Excel" button
4. Choose export format (.xlsx)
5. Download and verify file contents

**Test Data (Inputs):**
- Export Selection: All products and recent orders
- Format: .xlsx
- Include Fields: Product Name, Quantity, Customer Name, Order Status, Date

**Expected Results:**
- Excel file downloads successfully
- Correct data exported with proper formatting
- Product quantities and order details formatted correctly
- No sensitive data (passwords) included in export
- File structure matches system data schema