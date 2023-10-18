# Project Title: Organic Food eCommerce Website Use Case Diagram Details
**Actors:**
* Customer
* Organic Farmer
* Organic Food Supplier
* Admin

### 1. Title: User Registration
**Actor**: Customer

**Scenario**:
* Customer clicks on the "Sign Up" button.
* Customer provides required registration information.
* Customer creates an account.

**Precondition**: The customer is not logged in.

**Post condition**: Customer becomes a registered user and can log in.

### 2. Title: User Login
**Actor**: Customer

**Scenario**:
* Customer clicks on the "Log In" button.
* Customer provides login credentials.

**Precondition**: The customer is not logged in.

**Post condition**: Customer becomes a logged-in user.

### 3. Title: Search for Products
**Actor**: Customer

**Scenario**:
* Customer uses the search bar to look for specific organic products.

**Precondition**: The website is accessible.

**Post condition**: Customer sees search results.


### 4. Title: Add Product to Cart
**Actor**: Customer

**Scenario**:
* Customer selects a product.
* Customer adds the product to the shopping cart.

**Precondition**: Customer is logged in and has selected a product.

**Post condition**: Product is added to the shopping cart.

### 5. Title: Checkout
**Actor**: Customer

**Scenario**:
* Customer goes to the shopping cart.
* Customer reviews and modifies the cart.
* Customer proceeds to checkout.

**Precondition**: Customer has added products to the cart.

**Post condition**: Order is placed, and the customer receives an order confirmation.


### 6. Browse Products
**Actor**: Customer

**Scenario**: 
* Customer opens the website. 
* Customer browses the categories and products.

**Precondition**: The website is accessible.
**Post condition**: Customer views the available products.

### 7. Manage Inventory
**Actor**: Organic Farmer

**Scenario**:
* Organic Farmer logs in to the system.
* Farmer updates their available inventory.

**Precondition**: Farmer is authenticated.

**Post condition**: Inventory is updated.

### 8. Supply Products
**Actor**: Organic Farmer

**Scenario**:
* Farmer indicates the availability of certain products.
* The system notifies the customer of the availability.

**Precondition**: Farmer has updated their inventory.

**Post condition**: Customers are informed of product availability.

### 9. Admin Manages Products
**Actor**: Admin

**Scenario**:
* Admin logs in to the admin panel.
* Admin adds a new product.
* Admin removes an existing product.

**Precondition**: Admin is authenticated in the admin panel.

**Post condition**: Product is added or removed from the website

### 10. Admin Maintains Website
**Actor**: Admin

**Scenario**:
* Admin logs in to the admin panel.
* Admin performs maintenance tasks on the website.

**Precondition**: Admin is authenticated in the admin panel.

**Post condition**: Website maintenance tasks are completed.


### 11. Deliver Product
**Actor**: Delivery Man

**Scenario**:
* Delivery man logs in to the website.
* Delivery man views pending orders.
* Delivery man accepts an order.
* Delivery man delivers the order to the customer.
* After delivering the order, the delivery man updates his current location or status.

**Precondition**: Delivery man is authenticated to access the delivery system.

**Post condition**: The order is successfully delivered, and the delivery man updates his location or status