# Online Book Store: Requirement Analysis

A QA internship assignment that analyzes the requirements of an **Online Book Store** system and turns business needs into structured, testable documentation: functional and non-functional requirements, user stories, Gherkin acceptance criteria, a traceability matrix and a sprint plan.

> **Main deliverable:** [`Requirement_Analysis_Online_Book_Store.docx`](./Requirement_Analysis_Online_Book_Store.docx)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Learning Objectives](#learning-objectives)
3. [Repository Contents](#repository-contents)
4. [Scope](#scope)
5. [User Roles](#user-roles)
6. [Key Workflows](#key-workflows)
7. [Functional Requirements](#functional-requirements)
8. [Non-Functional Requirements](#non-functional-requirements)
9. [User Stories](#user-stories)
10. [Acceptance Criteria (Gherkin)](#acceptance-criteria-gherkin)
11. [Requirement Traceability Matrix](#requirement-traceability-matrix)
12. [Sprint Planning](#sprint-planning)
13. [Assumptions and Constraints](#assumptions-and-constraints)
14. [Tools and Techniques](#tools-and-techniques)
15. [How to Use This Repository](#how-to-use-this-repository)
16. [Author](#author)

---

## Project Overview

The goal of the Online Book Store is to give readers a simple, secure and fast way to find and buy books online at any time. This assignment does not build the system. It documents **what the system must do** and **how well it must do it**, so that developers, testers and stakeholders share one clear, testable understanding.

The document covers six areas:

| # | Task | Where to find it |
|---|------|------------------|
| 1 | Refine and document user expectations for online book shopping | Sections 1 and 2 |
| 2 | Define functional requirements | Section 3 |
| 3 | Identify non-functional requirements (performance, usability, security) | Section 4 |
| 4 | Write user stories | Section 5 |
| 5 | Define acceptance criteria in Gherkin syntax | Section 6 |
| 6 | Organize everything into one structured document (plus traceability and sprint plan) | Sections 7 to 9 |

## Learning Objectives

- Understand requirement analysis for an e-commerce platform
- Identify functional and non-functional requirements
- Write user stories in the *As a… I want… so that…* format
- Write acceptance criteria in *Given… When… Then…* (Gherkin) syntax
- Translate business requirements into testable scenarios
- Produce clear, professional and well-organized documentation

## Repository Contents

```
.
├── Requirement_Analysis_Online_Book_Store.docx   # Full assignment document (Word)
└── README.md                                     # This file
```

## Scope

**In scope.** The system allows users to:

- Browse books
- Search books
- View book details
- Add books to the cart
- Purchase books online
- Manage user accounts

**Out of scope for this release:** e-books and audio books, discount coupons, user-written book reviews, multi-language support and international shipping.

## User Roles

| Role | Description |
|------|-------------|
| **Guest (Visitor)** | Not logged in. Can browse, search and view book details, and can register. |
| **Registered Customer** | Logged in. Can manage the cart, place orders, pay online and manage the account. |
| **Administrator** | Store staff who manage book listings, stock and orders. |
| **Payment Gateway** | External service that securely processes online card payments. |

## Key Workflows

- **Account:** register, verify email, log in, update profile, reset password, log out.
- **Discovery:** open the homepage, browse categories or search by title, author or category, open a book to view its details.
- **Purchase:** add a book to the cart, review and edit the cart, check out, enter a shipping address, select a payment method, pay, receive confirmation.
- **Post-purchase:** receive a confirmation email, view order history, track order status.

---

## Functional Requirements

13 functional requirements describe what the system must do.

| ID | Requirement | Description | Priority |
|----|-------------|-------------|----------|
| FR-01 | User Registration | Create an account with name, unique email, password and phone number; email is verified. | High |
| FR-02 | User Login and Authentication | Log in with email and password; invalid credentials are rejected with a clear message; logout available. | High |
| FR-03 | Browse Book Catalog | Paginated catalog with cover, title, author and price, organized by category. | High |
| FR-04 | Search Books | Search by title, author or category; clear message when nothing matches. | High |
| FR-05 | View Book Details | Full description, author, ISBN, category, price, stock availability and ratings. | High |
| FR-06 | Add Books to Cart | Add an available book with a chosen quantity; cart total updates automatically. | High |
| FR-07 | Manage Shopping Cart | View the cart, change quantities, remove items; cart persists for logged-in users. | High |
| FR-08 | Checkout | Enter or select a shipping address, choose delivery and review the order summary. | High |
| FR-09 | Payment Processing | Card payment and Cash on Delivery; success or failure is confirmed. | High |
| FR-10 | Order Confirmation | Confirmation page with an order number and a confirmation email. | High |
| FR-11 | Manage User Account | Edit profile, change password and manage saved addresses. | Medium |
| FR-12 | Order History and Tracking | View past orders and their status (Processing, Shipped, Delivered, Cancelled). | Medium |
| FR-13 | Password Recovery | Request a reset link by email and set a new password. | Medium |

## Non-Functional Requirements

8 non-functional requirements describe system quality. Each one is measurable and testable.

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-01 | Performance | Catalog, search and book detail pages load within 3 seconds under normal load; search results appear within 2 seconds. |
| NFR-02 | Security | Passwords are stored hashed, all traffic uses HTTPS, and payment handling follows PCI-DSS (no card data stored in plain text). |
| NFR-03 | Security (Session) | Sessions expire after 15 minutes of inactivity; the account is temporarily locked after 5 failed login attempts. |
| NFR-04 | Availability | At least 99.5% availability, excluding planned maintenance. |
| NFR-05 | Usability | A new user can find a book and complete a purchase within 5 steps without help; error messages are clear and in plain language. |
| NFR-06 | Accessibility and Compatibility | Responsive on mobile, tablet and desktop; works on the latest Chrome, Firefox, Edge and Safari; follows WCAG 2.1 Level AA. |
| NFR-07 | Scalability | Supports at least 1,000 concurrent users and a catalog of 100,000 books without noticeable degradation. |
| NFR-08 | Reliability | No order or payment data is lost; a failed payment never creates a confirmed order. |

## User Stories

14 user stories follow the format **As a** [user], **I want** [goal], **so that** [benefit].

| ID | User Story | Requirement |
|----|------------|-------------|
| US-01 | As a new visitor, I want to register an account so that I can place orders and track them. | FR-01 |
| US-02 | As a registered customer, I want to log in with my email and password so that I can access my account securely. | FR-02 |
| US-03 | As a customer, I want to browse books by category so that I can discover books that interest me. | FR-03 |
| US-04 | As a customer, I want to search books by title, author or category so that I can quickly find the book I need. | FR-04 |
| US-05 | As a customer, I want to view complete book details so that I can decide whether to buy the book. | FR-05 |
| US-06 | As a customer, I want to add books to my cart so that I can buy several books in one order. | FR-06 |
| US-07 | As a customer, I want to remove or change the quantity of items in my cart so that I only pay for what I really want. | FR-07 |
| US-08 | As a customer, I want to enter my shipping address and review my order so that my books are delivered to the right place. | FR-08 |
| US-09 | As a customer, I want to pay online using my card or choose Cash on Delivery so that I can pay in the way most convenient for me. | FR-09 |
| US-10 | As a customer, I want to receive an order confirmation so that I know my purchase was successful. | FR-10 |
| US-11 | As a customer, I want to update my profile and saved addresses so that my information is always correct and checkout is faster. | FR-11 |
| US-12 | As a customer, I want to view my order history and status so that I can track my deliveries. | FR-12 |
| US-13 | As a user who forgot my password, I want to reset it using my email so that I can regain access to my account. | FR-13 |
| US-14 | As a store administrator, I want to add and update book listings and stock so that customers always see accurate information. | FR-03, FR-05 |

## Acceptance Criteria (Gherkin)

12 scenarios use **Given / When / Then** syntax. Each one maps to a user story and can be turned directly into a manual test case. Two examples are shown here; the full set is in the Word document.

**AC-05: Search for a book by title** (US-04 / FR-04)

```gherkin
Scenario: Search for a book by title
  Given the user is on the bookstore homepage
  When the user searches for a book by its title
  And the user presses Enter or clicks the Search icon
  Then the system displays relevant search results
  And each result shows the cover, title, author and price
```

**AC-11: Payment failure** (US-09 / FR-09)

```gherkin
Scenario: Payment failure
  Given the user is on the payment page with items in the cart
  When the user enters card details that are declined
  And the user confirms the payment
  Then the system displays a payment failed message
  And no order is created and the cart items are retained
```

**All scenarios**

| ID | Scenario | Covers |
|----|----------|--------|
| AC-01 | Successful user registration | US-01 / FR-01 |
| AC-02 | Registration with an already registered email | US-01 / FR-01 |
| AC-03 | Successful login | US-02 / FR-02 |
| AC-04 | Login with invalid credentials | US-02 / FR-02 |
| AC-05 | Search for a book by title | US-04 / FR-04 |
| AC-06 | Search with no matching results | US-04 / FR-04 |
| AC-07 | View book details | US-05 / FR-05 |
| AC-08 | Add an available book to the cart | US-06 / FR-06 |
| AC-09 | Remove an item from the cart | US-07 / FR-07 |
| AC-10 | Successful checkout with card payment | US-08, US-09, US-10 / FR-08, FR-09, FR-10 |
| AC-11 | Payment failure | US-09 / FR-09 |
| AC-12 | Password reset | US-13 / FR-13 |

## Requirement Traceability Matrix

The matrix links every functional requirement to its user story and acceptance criteria.

| Requirement | User Story | Acceptance Criteria |
|-------------|------------|---------------------|
| FR-01 | US-01 | AC-01, AC-02 |
| FR-02 | US-02 | AC-03, AC-04 |
| FR-03 | US-03, US-14 | AC-07 (browsing leads to book details) |
| FR-04 | US-04 | AC-05, AC-06 |
| FR-05 | US-05, US-14 | AC-07 |
| FR-06 | US-06 | AC-08 |
| FR-07 | US-07 | AC-09 |
| FR-08 | US-08 | AC-10 |
| FR-09 | US-09 | AC-10, AC-11 |
| FR-10 | US-10 | AC-10 |
| FR-11 | US-11 | To be detailed in Sprint 3 planning |
| FR-12 | US-12 | To be detailed in Sprint 3 planning |
| FR-13 | US-13 | AC-12 |

## Sprint Planning

Work is split into three two-week sprints. Features are ordered by dependency: accounts and catalog first, then search and cart, then checkout and orders. Story points use the Fibonacci scale (1, 2, 3, 5, 8) and show relative effort.

| Sprint | Goal | User Stories | Requirements | Points | Expected Outcome |
|--------|------|--------------|--------------|--------|------------------|
| Sprint 1 | Account and Catalog Foundation | US-01, US-02, US-03, US-05, US-14 | FR-01, FR-02, FR-03, FR-05 | 21 | Users can register, log in and browse books with full details; admin can manage listings. |
| Sprint 2 | Search and Cart | US-04, US-06, US-07, US-13 | FR-04, FR-06, FR-07, FR-13 | 18 | Users can search books, manage the cart and recover forgotten passwords. |
| Sprint 3 | Checkout and Orders | US-08, US-09, US-10, US-11, US-12 | FR-08, FR-09, FR-10, FR-11, FR-12 | 26 | Users can complete a purchase, receive confirmation, manage their profile and track orders. |

**Definition of Done**

- All acceptance criteria for the story are met.
- Test cases are written, executed and passed with no open critical or high severity defects.
- Relevant non-functional requirements are verified.
- The story is reviewed and accepted by the product owner.
- Test results and defects are documented.

## Assumptions and Constraints

- Only books that are in stock can be added to the cart.
- Prices are shown in Pakistani Rupees (PKR) and include applicable taxes.
- Online payments go through a third-party payment gateway; the system does not store full card numbers.
- Users must be logged in to complete checkout.
- A valid email address is required for registration and order notifications.

## Tools and Techniques

- **Gherkin** for acceptance criteria (Given / When / Then)
- **User story format** (As a / I want / so that)
- **Requirement analysis techniques:** requirement elicitation, prioritization (High / Medium / Low), traceability matrix and sprint planning with story points
- **Microsoft Word** for the final document

## How to Use This Repository

1. Open `Requirement_Analysis_Online_Book_Store.docx` in Microsoft Word, LibreOffice or Google Docs to read the full assignment.
2. Use the **Acceptance Criteria** scenarios as the starting point for manual test cases (one scenario can produce several test cases covering valid, invalid and boundary data).
3. Use the **Traceability Matrix** to confirm that every requirement is covered by at least one test.

## Author

**Talal Iqbal**
QA Intern | 10Pearls
