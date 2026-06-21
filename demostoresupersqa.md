# SQA Portfolio — Demo Store Super

## Project Overview
Manual test cases for an e-commerce web application (Demo Store)

---

## TC-001: Valid User Login
| Field | Details |
|-------|---------|
| **Title** | Login with valid credentials |
| **Module** | Authentication |
| **Precondition** | User must be registered |
| **Steps** | 1. Open demostoresupersqa.com 2. Click Login 3. Enter valid email 4. Enter valid password 5. Click Submit |
| **Expected Result** | User redirected to homepage/dashboard |
| **Status** | Pass ✅ |

---

## TC-002: Invalid Password Login
| Field | Details |
|-------|---------|
| **Title** | Login with incorrect password |
| **Module** | Authentication |
| **Precondition** | User must be registered |
| **Steps** | 1. Open login page 2. Enter valid email 3. Enter wrong password 4. Click Submit |
| **Expected Result** | Error message displayed — "Invalid credentials" |
| **Status** | Pass ✅ |

---

## TC-003: Add Product to Cart
| Field | Details |
|-------|---------|
| **Title** | Add single product to cart |
| **Module** | Shopping Cart |
| **Precondition** | User is logged in |
| **Steps** | 1. Open any product 2. Click "Add to Cart" |
| **Expected Result** | Cart count increases by 1 |
| **Status** | Pass ✅ |

---

## TC-004: Empty Cart Checkout
| Field | Details |
|-------|---------|
| **Title** | Checkout with empty cart |
| **Module** | Checkout |
| **Precondition** | User is logged in, cart is empty |
| **Steps** | 1. Go to cart 2. Click Checkout |
| **Expected Result** | Error shown — "Your cart is empty" |
| **Status** | Pass ✅ |

---

## TC-005: User Registration
| Field | Details |
|-------|---------|
| **Title** | Register new user with valid data |
| **Module** | Registration |
| **Precondition** | User not already registered |
| **Steps** | 1. Open Register page 2. Fill all fields 3. Click Submit |
| **Expected Result** | Account created, user redirected to dashboard |
| **Status** | Pass ✅ |
