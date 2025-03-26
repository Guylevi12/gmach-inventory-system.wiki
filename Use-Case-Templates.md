![Use Case Diagram] (https://github.com/user-attachments/assets/ff5197a4-d3fb-4d07-893c-970250bcb1e2)


# 1. Use Case: Login
Brief Description:
This use case describes the process by which a user logs into the system with appropriate credentials.

Actors:
* Administrative Manager

* Gmach Manager

* Gmach User

Preconditions:
* The user has a valid account.

* The system is online and accessible.

Basic Flow:
1. The user navigates to the login page.

2. The user enters their credentials (email and password).

3. The system validates the credentials.

4. If valid, the user is redirected to their respective dashboard.

Alternate Flows:
* Logging in from a new device → The system may require additional authentication (e.g., security question, OTP).

Exception Flows:
* Invalid credentials entered → The system displays an error message.

* Account locked due to multiple failed attempts → The system prompts the user to reset their password.

Post Conditions:
* The user is successfully logged into the system with the correct role-based access.

# 2. Use Case: Gmach Manager Management
Brief Description:
This use case allows the administrative manager to add, remove, and manage Gmach managers.

Actors:
* Administrative Manager

Preconditions:
* The administrative manager is logged into the system.

Basic Flow:
1. The manager navigates to the "Manage Gmach Managers" page.

2. The manager views the list of existing Gmach managers.

3. The manager adds a new manager by entering details.

4. The manager edits or removes an existing manager.

5. The system updates the database accordingly.

Alternate Flows:
* Attempt to add a duplicate user → The system notifies that the manager already exists.

Exception Flows:
* Database error occurs → The system notifies the user and suggests trying again later.

Post Conditions:
* The list of Gmach managers is updated successfully.

# 3. Use Case: Product Management
Brief Description:
This use case allows Gmach managers to manage the inventory of products available for lending.

Actors:
* Gmach Manager

Preconditions:
* The manager is logged in.

Basic Flow:
1. The manager navigates to the "Manage Products" section.

2. The manager adds, edits, or removes a product.

3. The system updates the product list in the database.

4. The system confirms the change.

Alternate Flows:
* Manager uploads an incorrect product image → The system prompts for a valid image format.

Exception Flows:
* Database connection issue → The system notifies the user.

Post Conditions:
* The product inventory is successfully updated.

# 4. Use Case: Product Scanning
Brief Description:
This use case describes how a manager can scan barcodes to retrieve product details.

Actors:
* Gmach Manager

Preconditions:
* The barcode scanning system is functional.

Basic Flow:
1. The manager scans a barcode using a mobile device.

2. The system retrieves and displays product details.

Alternate Flows:
* Barcode is smudged or unreadable → The system asks for manual input.

Exception Flows:
* Scanner malfunction → The system notifies the user and suggests troubleshooting steps.

Post Conditions:
* The product details are successfully retrieved.

# 5. Use Case: Order History
Brief Description:
This use case allows Gmach managers to view past lending transactions.

Actors:
* Gmach Manager

Preconditions:
* The manager is logged in.

Basic Flow:
1. The manager navigates to the "Order History" section.

2. The system retrieves and displays past orders.

Alternate Flows:
* Filtering by date or user → The system allows searching based on filters.

Exception Flows:
* No order history available → The system displays an empty list message.

Post Conditions:
* The manager can review past orders.

# 6. Use Case: Order Approval
Brief Description:
This use case describes how a manager approves or rejects lending requests.

Actors:
* Gmach Manager

Preconditions:
* The order request is pending approval.

Basic Flow:
1. The manager accesses the list of pending orders.

2. The manager reviews an order and either approves or rejects it.

3. If approved, the system updates the order status and sends a confirmation email.

Alternate Flows:
* Manager defers decision → The system allows saving as "Pending".

Exception Flows:
* Order is already processed → The system prevents duplicate approvals.

Post Conditions:
* The order is successfully processed.

# 7. Use Case: Lending Products
Brief Description:
This use case describes how a Gmach manager lends products to users.

Actors:
* Gmach Manager

Preconditions:
* The requested product is available for lending.

Basic Flow:
1. The manager selects a product from inventory.

2. The manager records the borrower's details.

3. The system updates the inventory to mark the item as lent.

Alternate Flows:
* Manager assigns a return date → The system records the due date.

Exception Flows:
* Product is unavailable → The system notifies the manager.

Post Conditions:
* The product is marked as borrowed.

# 8. Use Case: Viewing Product Catalog
Brief Description:
This use case describes how Gmach users can browse available products.

Actors:
* Gmach User

Preconditions:
* The user is logged into the system.

Basic Flow:
1. The user accesses the catalog page.

2. The system displays available products.

Alternate Flows:
* User filters by category → The system refines search results.

Exception Flows:
* No products available → The system displays an empty catalog message.

Post Conditions:
* The user successfully browses available products.