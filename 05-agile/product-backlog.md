# Product Backlog — SauceDemo & Restful-Booker

The user stories describe the expected behaviour of the systems under test. They are the **test basis**: every test case in `02-test-cases/` traces back to an acceptance criterion (AC) below.

Story points are QA effort estimates (test design + execution), on a Fibonacci scale.

| ID | Epic | User story | Priority | SP | Sprint |
|---|---|---|---|---|---|
| US-01 | Authentication | As a shopper, I want to log in with my username and password so that I can access the store. | Highest | 2 | 1 |
| US-02 | Authentication | As a shopper, I want clear error messages when login fails so that I know what to fix. | High | 3 | 1 |
| US-03 | Catalogue | As a shopper, I want to see all products and sort them so that I can find what I want quickly. | High | 3 | 1 |
| US-04 | Catalogue | As a shopper, I want to open a product's detail page so that I can read more before buying. | Medium | 2 | 1 |
| US-05 | Cart | As a shopper, I want to add and remove products in my cart so that I control what I buy. | Highest | 3 | 1 |
| US-06 | Checkout | As a shopper, I want to enter my shipping information so that my order can be delivered. | Highest | 3 | 1 |
| US-07 | Checkout | As a shopper, I want to review my order with correct prices, tax and total before paying. | Highest | 3 | 1 |
| US-08 | Checkout | As a shopper, I want a confirmation after I finish my order so that I know it succeeded. | High | 1 | 1 |
| US-09 | Navigation | As a shopper, I want a menu to navigate, reset the app state and log out. | Medium | 2 | 1 |
| US-10 | API — Auth | As an API client, I want to obtain an auth token so that I can change bookings securely. | Highest | 2 | 1 |
| US-11 | API — Booking | As an API client, I want to create, read, update and delete bookings. | Highest | 5 | 1 |
| US-12 | API — Booking | As an API client, I want clear error responses for invalid or unauthorised requests. | High | 3 | 1 |
| US-13 | Release | As the QA team, I want the regression suite run on every release-candidate build so that existing features are not broken. | Highest | 5 | 2 |

---

## Acceptance criteria

### US-01 — Successful login
- **AC1** Valid username + password (`standard_user` / `secret_sauce`) opens the Products page.
- **AC2** The password field masks the input.
- **AC3** Pressing **Enter** in the password field submits the form.

### US-02 — Login errors
- **AC1** Empty username → "Epic sadface: Username is required".
- **AC2** Username filled, empty password → "Epic sadface: Password is required".
- **AC3** Wrong credentials → "Epic sadface: Username and password do not match any user in this service".
- **AC4** `locked_out_user` → "Epic sadface: Sorry, this user has been locked out."
- **AC5** The error message can be closed with the ✕ button.
- **AC6** Opening `/inventory.html` directly without logging in is blocked and shows an error.

### US-03 — Product listing & sorting
- **AC1** The Products page shows 6 products, each with an image, name, description, price and an "Add to cart" button.
- **AC2** Each product shows its own correct image.
- **AC3** Sort "Name (A to Z)" is the default and orders products alphabetically.
- **AC4** Sort "Name (Z to A)" orders products reverse-alphabetically.
- **AC5** Sort "Price (low to high)" and "Price (high to low)" order products by price.

### US-04 — Product detail
- **AC1** Clicking a product name or image opens its detail page with the same name, description and price.
- **AC2** Products can be added to / removed from the cart on the detail page.
- **AC3** "Back to products" returns to the Products page.

### US-05 — Cart
- **AC1** "Add to cart" adds the item, changes the button to "Remove" and increments the cart badge.
- **AC2** "Remove" removes the item and decrements the badge; the badge disappears at 0.
- **AC3** The cart page lists every added item with quantity, name, description and price.
- **AC4** "Continue Shopping" returns to Products with the cart unchanged.
- **AC5** Cart contents persist after logout and login again.

### US-06 — Checkout: your information
- **AC1** First Name, Last Name and Zip/Postal Code are required; each missing field shows its own error.
- **AC2** With all fields valid, "Continue" opens Checkout: Overview.
- **AC3** "Cancel" returns to the cart.

### US-07 — Checkout: overview
- **AC1** The overview lists the same items as the cart.
- **AC2** Item total = sum of item prices.
- **AC3** Tax = 8% of item total (rounded to 2 decimals).
- **AC4** Total = item total + tax.
- **AC5** "Cancel" returns to Products.

### US-08 — Order completion
- **AC1** "Finish" shows "Thank you for your order!".
- **AC2** After completion the cart is empty (no badge).
- **AC3** "Back Home" returns to Products.

### US-09 — Navigation
- **AC1** Menu → "All Items" opens Products.
- **AC2** Menu → "About" opens the Sauce Labs website.
- **AC3** Menu → "Logout" returns to the login page; Back button does not re-open the store.
- **AC4** Menu → "Reset App State" empties the cart and resets all buttons to "Add to cart".

### US-10 — API auth
- **AC1** `POST /auth` with valid credentials returns 200 and a token.
- **AC2** Invalid credentials return no token and a "Bad credentials" reason.

### US-11 — API booking CRUD
- **AC1** `POST /booking` with a valid body returns 200, a numeric `bookingid` and the saved booking.
- **AC2** `GET /booking/:id` returns the booking with the saved values and the documented schema.
- **AC3** `GET /booking?firstname=&lastname=` returns the matching booking ID.
- **AC4** `PUT /booking/:id` with a token replaces all fields.
- **AC5** `PATCH /booking/:id` with a token changes only the given fields.
- **AC6** `DELETE /booking/:id` with a token deletes the booking (documented status: 201 Created); a later `GET` returns 404.

### US-12 — API error handling
- **AC1** `PUT`/`PATCH`/`DELETE` without a token return 403 Forbidden.
- **AC2** `GET` on a non-existent ID returns 404.
- **AC3** `POST /booking` with a missing required field is rejected with a client error (4xx).

### US-13 — Regression
- **AC1** All test cases flagged `Regression = Y` are executed on Build 1.1 (`problem_user`) and Build 1.2 (`error_user`).
- **AC2** Every new failure compared with the baseline (Build 1.0) is logged as a bug in Jira and labelled `regression`.
- **AC3** A regression comparison table is included in the Test Summary Report.
