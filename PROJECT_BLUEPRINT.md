# PawMart Project Blueprint

> The master learning and architecture plan for a production-style pet shop ecommerce platform with a SaaS-style business dashboard. Use this as the source of truth for what to build and what to learn.

## 0. Project Vision

Build **PawMart**, a pet shop ecommerce platform where customers can browse products, add items to cart, checkout, view orders, leave reviews, and manage their account. The business/admin side behaves like a SaaS-style dashboard where company staff can manage products, inventory, orders, users, reports, file imports, audit logs, scheduled jobs, external integrations, and AI-generated business summaries.

This is not just a CRUD app. The goal is to learn how real software is built, shipped, debugged, secured, monitored, and improved.


### Document naming rule

This file is called **`PROJECT_BLUEPRINT.md`** because it is the complete project plan: learning goals, architecture, features, stack decisions, security rules, system design notes, and reference links.

Use **`ROADMAP.md`** separately as the progress tracker. `ROADMAP.md` should be shorter and should answer: what phase am I on, what is done, what is blocked, and what should I build next?

Suggested repo docs:

```text
PROJECT_BLUEPRINT.md   # full project and learning plan
ROADMAP.md             # progress tracker and phase checklist
README.md              # public project overview and setup instructions
CHANGELOG.md           # releases and meaningful changes
BUG_LOG.md             # what broke, root cause, fix, prevention
ARCHITECTURE.md        # diagrams, system design notes, tradeoffs
SECURITY.md            # auth, permissions, endpoint protection, secrets
```

---

## 1. Core Learning Goals

Keep this section visible throughout the project. Every phase should connect back to at least one of these goals.

### Full-stack and product engineering

- [ ] Frontend development
- [ ] React.js fundamentals
- [ ] End-to-end engineering
- [ ] API integration
- [ ] APIs and backend logic
- [ ] Databases and storage
- [ ] Auth and permissions
- [ ] Hosting and cloud

### Backend depth

- [ ] Java and Spring Boot backend development
- [ ] Spring MVC controllers
- [ ] Spring service-layer architecture
- [ ] Spring Data JPA / Hibernate
- [ ] Spring Security
- [ ] Backend data pipelines
- [ ] REST API design
- [ ] Business logic design
- [ ] Service-layer architecture
- [ ] Database schema design
- [ ] Transactions
- [ ] Validation
- [ ] Testing
- [ ] Debugging
- [ ] Caching
- [ ] Rate limiting
- [ ] System architecture
- [ ] System design
- [ ] CSV/Excel data ingestion
- [ ] Import validation pipelines
- [ ] Report generation
- [ ] PDF generation
- [ ] Scheduled job design
- [ ] SaaS-style multi-user permission design
- [ ] Audit logging
- [ ] Admin analytics APIs

### DevOps and production engineering

- [ ] CI/CD and version control
- [ ] Docker
- [ ] Docker Compose
- [ ] Environment variables
- [ ] `.env` files ignored with `.gitignore`
- [ ] Deployment
- [ ] Logs
- [ ] Error tracking
- [ ] Monitoring
- [ ] Alerts
- [ ] Automated database backups
- [ ] Load balancing and scaling
- [ ] Health checks and rollback practice

### Security and reliability

- [ ] API security
- [ ] No open endpoints
- [ ] Protected customer routes
- [ ] Protected admin routes
- [ ] Role-based permissions
- [ ] Input validation
- [ ] Secure file uploads
- [ ] Secure payment webhooks
- [ ] Audit logs
- [ ] Incident notes: document what broke, why, and how it was fixed

### SaaS-style business dashboard learning

- [ ] Company login
- [ ] Company-scoped users
- [ ] Role-based users: owner/admin, manager, staff
- [ ] Permission matrix design
- [ ] CSV upload
- [ ] Excel upload
- [ ] Data validation
- [ ] Import preview
- [ ] Import error handling
- [ ] Dashboard charts
- [ ] Monthly reports
- [ ] PDF export
- [ ] Audit logs for business actions
- [ ] External API integration beyond payments
- [ ] Scheduled background jobs
- [ ] AI summary simulation

### Git discipline

- [ ] Clean commits
- [ ] Branching
- [ ] Pull requests
- [ ] Rebasing
- [ ] Squashing
- [ ] PR reviews
- [ ] Good commit messages
- [ ] Issue tracking
- [ ] Bug documentation
- [ ] Release notes

---

## 2. Reference Roadmaps

Use these as learning references while building PawMart.

### roadmap.sh references

- Full Stack Roadmap: https://roadmap.sh/full-stack
- Backend Roadmap: https://roadmap.sh/backend
- DevOps Roadmap: https://roadmap.sh/devops
- Backend Projects: https://roadmap.sh/backend/projects
- DevOps Projects: https://roadmap.sh/devops/projects
- Git and GitHub Roadmap: https://roadmap.sh/git-github
- System Design Roadmap: https://roadmap.sh/system-design
- API Design Roadmap: https://roadmap.sh/api-design
- API Security Best Practices: https://roadmap.sh/api-security-best-practices
- Data Engineer Roadmap: https://roadmap.sh/data-engineer

### Embedded roadmap.sh project ideas

Implement these inside PawMart when the matching phase is reached. Adapt Node/Mongo examples to Spring Boot, PostgreSQL, Redis, and Docker Compose.

| roadmap.sh project | PawMart phase | PawMart implementation |
|---|---:|---|
| https://roadmap.sh/projects/ecommerce-api | 4-7 | Product, cart, order, admin, auth, and Stripe APIs |
| https://roadmap.sh/projects/image-processing-service | 8 | Admin product image upload, thumbnails, validation, and transformations |
| https://roadmap.sh/projects/caching-server | 9 | Redis-backed product/category caching plus `X-Cache` debug headers in dev |
| https://roadmap.sh/projects/multi-container-service | 10 | Compose stack for frontend, backend, PostgreSQL, Redis, and monitoring tools |
| roadmap.sh Checkpoint - CLI Apps | 13 | `pawmart-tools` Java CLI for log integrity and API smoke checks |
| https://roadmap.sh/projects/file-integrity-checker | 13 | SHA-256 integrity checker for exported application/security logs |
| https://roadmap.sh/projects/automated-backups | 18 | Scheduled PostgreSQL backups, secure storage, restore script, and restore drill |
| https://roadmap.sh/projects/monitoring | 19 | Prometheus scraping, Grafana dashboards, and alert rules |
| https://roadmap.sh/projects/scalable-ecommerce-platform | 21-22 | Scaling practice first, optional microservices split only after monolith works |

### How to use the roadmap.sh links

Do not try to finish every roadmap before coding. Use them like this:

1. Pick the PawMart phase you are working on.
2. Check the matching roadmap.sh topic.
3. Learn only enough to implement the feature properly.
4. Build the feature.
5. Test it.
6. Deploy it.
7. Document what broke.
8. Move to the next phase.

---

## 3. Backend Learning Scope: Learn the Concepts, Skip Node.js

You are using **Spring Boot + Java** for the backend. That means you should still learn the backend concepts that appear in backend roadmaps, but implement them using Spring Boot instead of Node.js.

### Explicit exclusion

- [ ] Do **not** build the backend with Node.js, Express, Fastify, or NestJS for this project.
- [ ] Do **not** split focus by learning Node.js backend patterns while building PawMart.
- [ ] Learn the backend concepts through Java, Spring Boot, Spring Security, Spring Data JPA, PostgreSQL, Redis, Docker, and CI/CD instead.

### Node.js topic replacement map

| If a roadmap mentions... | Learn this instead in PawMart |
|---|---|
| Node.js runtime | Java runtime + Spring Boot application lifecycle |
| Express routes | Spring MVC controllers |
| Express middleware | Spring filters, interceptors, and Spring Security filter chain |
| Node package scripts for backend | Maven/Gradle lifecycle commands |
| npm backend dependencies | Maven/Gradle dependencies |
| Node environment variables | Spring profiles + environment variables |
| Node request validation | Bean Validation / Hibernate Validator |
| Node auth middleware | Spring Security authentication and authorization |
| Node ORM such as Prisma/TypeORM | Spring Data JPA + Hibernate |
| Node background jobs | Spring Scheduler first, RabbitMQ workers later |
| Node API tests | JUnit, Mockito, Spring Boot Test, MockMvc, Testcontainers |
| Node monitoring setup | Spring Boot Actuator + Prometheus + Grafana |
| Node logging libraries | SLF4J + Logback + structured JSON logs |

The goal is not to avoid backend learning. The goal is to avoid learning the same backend layer twice in two different ecosystems before the project is complete.

---

## 4. Final Recommended Tech Stack

### Current learning stack

Use this because the goal is to learn React first while still building a serious backend.

| Layer | Technology |
|---|---|
| Frontend | React + Vite + TypeScript |
| Styling | Tailwind CSS |
| UI system | Tailwind tokens + small shared component set |
| Forms | React Hook Form + Zod |
| Backend | Java + Spring Boot |
| API Style | REST API |
| Database | PostgreSQL |
| Database migrations | Flyway |
| ORM / data access | Spring Data JPA / Hibernate |
| Auth | Spring Security |
| Cache | Redis |
| Rate limiting | Redis-backed rate limits |
| Payments | Stripe test mode |
| Image storage | Cloudinary first, S3-compatible storage later |
| Background jobs | Spring Scheduler first, RabbitMQ later |
| Local development | Docker Compose |
| CI/CD | GitHub Actions |
| Error tracking | Sentry |
| Backend health/metrics | Spring Boot Actuator |
| Monitoring dashboards | Prometheus + Grafana |
| Deployment | Vercel/Netlify for frontend, Render/Railway/Fly.io/AWS for backend |

### UI system cut line

Do not build a full design system early. Start with:

- [ ] Tailwind theme tokens for color, spacing, radius, shadow, and typography
- [ ] Button
- [ ] Input
- [ ] Select
- [ ] Badge
- [ ] Alert
- [ ] Modal
- [ ] Product card
- [ ] Admin table
- [ ] Empty, loading, and error states

Rules:

- [ ] Components must have keyboard focus states
- [ ] Forms must have labels and error text
- [ ] Color choices must meet contrast requirements
- [ ] Product/admin pages should reuse these components before adding new ones

### Optional future upgrade

After learning React fundamentals, you can rebuild or migrate the frontend to:

```text
Next.js + React + TypeScript
```

Do this later for:

- SEO-friendly product pages
- server-side rendering
- file-based routing
- image optimization
- stronger ecommerce storefront structure

---

## 5. Target Architecture

### Version 1 architecture

```text
React + Vite frontend
Admin/SaaS dashboard
        |
        | HTTPS / REST API
        v
Spring Boot backend
        |
        | JPA / SQL
        v
PostgreSQL
        |
        +--> Redis for cache and rate limiting
        +--> Cloudinary or S3 for product images
        +--> Stripe for checkout payments
        +--> External APIs for supplier/product sync
        +--> Scheduled jobs
        +--> PDF/report generation
        +--> AI summary simulation
        +--> Sentry for error tracking
        +--> Actuator / Prometheus / Grafana for monitoring
```

### Later advanced architecture

```text
Frontend CDN
    |
Load balancer / reverse proxy
    |
Spring Boot API instances
    |
    +--> PostgreSQL primary database
    +--> Redis cache
    +--> RabbitMQ queue
    +--> Worker service
    +--> Object storage
    +--> Monitoring stack
```

---

## 6. Repo Structure

```text
pawmart/
  frontend/
    src/
    public/
    package.json
    vite.config.ts

  backend/
    src/main/java/com/pawmart/
      auth/
      users/
      products/
      categories/
      cart/
      orders/
      payments/
      inventory/
      reviews/
      admin/
      companies/
      staff/
      permissions/
      imports/
      reports/
      audit/
      jobs/
      integrations/
      notifications/
      ai/
      common/
    src/main/resources/
      db/migration/
      application.yml
    src/test/
    pom.xml

  infra/
    docker-compose.yml
    nginx/
    prometheus/
    grafana/
    scripts/
      backup-postgres.sh
      restore-postgres.sh

  docs/
    adr/
    incidents/
    runbooks/
    api/
    diagrams/

  .github/
    workflows/
      frontend-ci.yml
      backend-ci.yml
      deploy.yml

  .gitignore
  README.md
  ROADMAP.md
```

---

## 7. Product Scope

### Customer features

- [ ] Register
- [ ] Login
- [ ] Logout
- [ ] Browse products
- [ ] Search products
- [ ] Filter by animal type: dog, cat, bird, fish, hamster, rabbit
- [ ] Filter by category: food, toys, grooming, accessories, cages, health
- [ ] View product details
- [ ] Add item to cart
- [ ] Update cart quantity
- [ ] Remove item from cart
- [ ] Checkout
- [ ] Pay with Stripe test mode
- [ ] View order history
- [ ] View order detail
- [ ] Leave review
- [ ] Save wishlist item

### Admin features

- [ ] Company/business login
- [ ] Owner/admin/manager/staff roles
- [ ] Role-based dashboard access
- [ ] Admin dashboard overview
- [ ] Product management
- [ ] Inventory management
- [ ] Order management
- [ ] Customer/user management
- [ ] Staff management
- [ ] CSV/Excel product import
- [ ] CSV/Excel inventory import
- [ ] Import preview before saving
- [ ] Validation errors shown clearly
- [ ] Sales charts
- [ ] Revenue charts
- [ ] Order charts
- [ ] Low-stock charts
- [ ] Monthly sales reports
- [ ] PDF report export
- [ ] Audit logs
- [ ] External API integration
- [ ] Scheduled report generation
- [ ] Scheduled low-stock alerts
- [ ] AI summary simulation for monthly business performance

### Production-learning features

- [ ] Dockerfile
- [ ] Docker Compose
- [ ] GitHub Actions CI
- [ ] GitHub Actions deployment pipeline
- [ ] Redis caching
- [ ] Redis rate limiting
- [ ] Logs
- [ ] Error tracking
- [ ] Monitoring dashboards
- [ ] Alerts
- [ ] Automated DB backups
- [ ] Background jobs/data pipelines
- [ ] Scaling, health checks, and rollback practice later

---

## 8. Database Model

### Initial tables

```text
users
- id
- name
- email
- password_hash
- role
- enabled
- created_at
- updated_at

companies
- id
- name
- slug
- created_at
- updated_at

company_users
- id
- company_id
- user_id
- role_id
- status
- created_at
- updated_at

roles
- id
- company_id
- name
- created_at
- updated_at

role_permissions
- id
- role_id
- permission_key
- created_at

categories
- id
- name
- slug
- created_at
- updated_at

products
- id
- name
- slug
- description
- price
- stock_quantity
- animal_type
- category_id
- image_url
- thumbnail_url
- active
- created_at
- updated_at

cart_items
- id
- user_id
- product_id
- quantity
- created_at
- updated_at

orders
- id
- user_id
- status
- payment_status
- subtotal
- shipping_fee
- total_amount
- stripe_session_id
- created_at
- updated_at

order_items
- id
- order_id
- product_id
- product_name_snapshot
- price_at_purchase
- quantity
- line_total

reviews
- id
- user_id
- product_id
- rating
- comment
- approved
- created_at
- updated_at

inventory_logs
- id
- product_id
- change_amount
- reason
- created_by_user_id
- created_at

import_jobs
- id
- company_id
- type
- status
- original_filename
- total_rows
- valid_rows
- error_rows
- created_by_user_id
- created_at
- completed_at

import_errors
- id
- import_job_id
- row_number
- column_name
- error_message
- raw_value

sales_reports
- id
- company_id
- month
- total_revenue
- total_orders
- average_order_value
- created_at

report_exports
- id
- company_id
- report_id
- file_url
- format
- created_by_user_id
- created_at

audit_logs
- id
- company_id
- actor_user_id
- action
- entity_type
- entity_id
- created_at

scheduled_jobs
- id
- company_id
- job_type
- status
- last_run_at
- next_run_at

external_api_logs
- id
- company_id
- integration_name
- request_status
- created_at

ai_summaries
- id
- company_id
- report_id
- summary_text
- created_at
```

### Initial constraints and indexes

- [ ] `users.email` is unique and case-normalized
- [ ] `categories.slug` is unique
- [ ] `products.slug` is unique
- [ ] `products.price` uses fixed precision decimal, not float
- [ ] `products.stock_quantity >= 0`
- [ ] `reviews.rating` is between 1 and 5
- [ ] One review per user per product unless intentionally changed later
- [ ] Foreign keys exist for user/product/category/order relationships
- [ ] Company-owned admin data has `company_id`
- [ ] Company-scoped tables index `company_id`
- [ ] Index product filters: `category_id`, `animal_type`, `active`, and `slug`
- [ ] Index order lookups by `user_id` and `created_at`
- [ ] Add optimistic locking or transactional row locking before stock deduction

### Later tables

```text
wishlist_items
shipping_addresses
payments
discount_codes
sales_reports
low_stock_alerts
abandoned_carts
product_view_events
short_links
short_link_clicks
audit_logs
error_logs
admin_actions
backup_logs
```

---

## 9. API Design

### Public APIs

```text
GET    /api/products
GET    /api/products/{id}
GET    /api/categories
GET    /api/search?query=cat-food
GET    /api/short-links/{code}
```

### Auth APIs

```text
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/auth/me

POST   /api/company/register
POST   /api/company/login
GET    /api/company/me
```

### Customer APIs

```text
GET    /api/cart
POST   /api/cart/items
PATCH  /api/cart/items/{id}
DELETE /api/cart/items/{id}

POST   /api/orders
GET    /api/orders/me
GET    /api/orders/{id}

POST   /api/reviews
PATCH  /api/reviews/{id}
DELETE /api/reviews/{id}

GET    /api/wishlist
POST   /api/wishlist/items
DELETE /api/wishlist/items/{id}
```

### Payment APIs

```text
POST   /api/payments/stripe/checkout-session
POST   /api/payments/stripe/webhook
GET    /api/payments/{id}
```

### Admin APIs

```text
POST   /api/admin/products
PATCH  /api/admin/products/{id}
DELETE /api/admin/products/{id}
POST   /api/admin/products/{id}/images

GET    /api/admin/orders
GET    /api/admin/orders/{id}
PATCH  /api/admin/orders/{id}/status

GET    /api/admin/users
PATCH  /api/admin/users/{id}/role
PATCH  /api/admin/users/{id}/status

GET    /api/admin/reports/sales
GET    /api/admin/reports/low-stock
GET    /api/admin/audit-logs

GET    /api/admin/dashboard/summary
GET    /api/admin/dashboard/sales
GET    /api/admin/dashboard/orders
GET    /api/admin/dashboard/inventory

GET    /api/admin/staff
POST   /api/admin/staff
PATCH  /api/admin/staff/{id}/role
PATCH  /api/admin/staff/{id}/status

POST   /api/admin/imports/products
POST   /api/admin/imports/inventory
GET    /api/admin/imports/{id}
GET    /api/admin/imports/{id}/errors

GET    /api/admin/reports/monthly
POST   /api/admin/reports/monthly/generate
GET    /api/admin/reports/{id}/pdf

POST   /api/admin/external-sync/products
GET    /api/admin/external-sync/logs

POST   /api/admin/ai-summary/monthly
GET    /api/admin/ai-summary/{id}
```

### API rules

Every endpoint must answer these questions:

- [ ] Is it public, customer-only, admin-only, or super-admin-only?
- [ ] What request body does it accept?
- [ ] What validation does it perform?
- [ ] What status codes can it return?
- [ ] What errors can happen?
- [ ] Is the endpoint rate limited?
- [ ] Does it need audit logging?
- [ ] Does it expose private data?
- [ ] Does it have tests for 401/403 cases?
- [ ] Does it enforce company ownership?
- [ ] Can staff from another company access it?
- [ ] Can managers view reports without changing owner/admin permissions?
- [ ] Do import endpoints validate file type, size, rows, columns, and malformed values?
- [ ] Do report export endpoints require authentication and company access?
- [ ] Can AI summaries expose another company's data?
- [ ] Does every admin/business action record an audit log?

---

## 10. Git Workflow

### Branches

```text
main                 production-ready code
develop              integration branch
feature/auth         feature branch example
feature/products     feature branch example
feature/cart         feature branch example
fix/cart-total-bug   bugfix branch example
chore/docker-compose infrastructure branch example
```

### Workflow for every feature

1. Create an issue.
2. Create a branch from `develop`.
3. Make small commits.
4. Write or update tests.
5. Update documentation if needed.
6. Push branch.
7. Open pull request.
8. Let CI run.
9. Fix failing tests.
10. Rebase if needed.
11. Squash merge into `develop`.
12. Merge/release to `main` when stable.
13. Document what broke if anything failed.

### Commit message format

Use Conventional Commits:

```text
feat(products): add product listing API
feat(cart): add cart quantity update
fix(auth): block non-admin access to admin endpoints
test(orders): add checkout total calculation tests
docs(debug): document Stripe webhook failure
chore(ci): add backend test workflow
refactor(products): move product validation to service layer
```

### PR checklist

```text
## What changed?
- 

## Why?
- 

## How was it tested?
- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual test
- [ ] API test

## Security checklist
- [ ] No open endpoints added
- [ ] Auth checked
- [ ] Permissions checked
- [ ] Input validation added
- [ ] Secrets not committed

## Docs
- [ ] README updated if needed
- [ ] API docs updated if needed
- [ ] Incident/debug notes added if something broke
```

---

## 11. Phase Roadmap

## Phase 0: Project setup

### Goal

Set up the repo, tooling, and basic development habits.

### Build

- [ ] Create GitHub repo
- [ ] Add `README.md`
- [ ] Add `ROADMAP.md`
- [ ] Add `.gitignore`
- [ ] Add `.env.example`
- [ ] Add `frontend/`
- [ ] Add `backend/`
- [ ] Add `infra/`
- [ ] Add `docs/`
- [ ] Add issue templates
- [ ] Add PR template

### Learn

- Git basics
- Clean commits
- Repo structure
- Environment variables
- `.env` safety

### Done when

- [ ] Repo exists
- [ ] You can create a branch and open a PR
- [ ] `.env` is ignored
- [ ] `.env.example` is committed
- [ ] README explains how to run the project

References:

- https://roadmap.sh/git-github
- https://roadmap.sh/full-stack

---

## Phase 1: React storefront with mock data

### Goal

Learn React fundamentals before adding backend complexity.

### Build

- [ ] React + Vite + TypeScript setup
- [ ] Home page
- [ ] Product listing page
- [ ] Product detail page
- [ ] Category filter
- [ ] Search input
- [ ] Cart page using local state
- [ ] Basic responsive layout
- [ ] Reusable components

### Learn

- Components
- Props
- State
- Events
- Lists
- Conditional rendering
- Forms
- React Router
- TypeScript props/types

### Done when

- [ ] User can browse mock products
- [ ] User can add mock products to cart
- [ ] Cart total updates correctly
- [ ] Components are reusable

References:

- https://roadmap.sh/frontend
- https://roadmap.sh/full-stack

---

## Phase 2: Spring Boot backend skeleton

### Goal

Create a real backend API structure.

### Build

- [ ] Spring Boot project
- [ ] Health check endpoint
- [ ] Product controller
- [ ] Product service
- [ ] Product repository placeholder
- [ ] Global error handler
- [ ] DTOs
- [ ] Validation
- [ ] Basic unit test

### Learn

- Controller/service/repository structure
- REST APIs
- DTOs
- Validation
- Error handling
- Unit testing

### Done when

- [ ] `GET /api/health` works
- [ ] `GET /api/products` returns sample backend data
- [ ] Frontend calls Spring Boot API
- [ ] At least one backend unit test passes

References:

- https://roadmap.sh/backend
- https://roadmap.sh/api-design

---

## Phase 3: PostgreSQL and Flyway migrations

### Goal

Move from mock data to a real database.

### Build

- [ ] PostgreSQL database
- [ ] Minimal Docker Compose file for PostgreSQL
- [ ] Flyway migrations
- [ ] `users` table
- [ ] `categories` table
- [ ] `products` table
- [ ] Seed sample products
- [ ] Product repository with Spring Data JPA
- [ ] Product CRUD service

### Learn

- Relational database design
- SQL basics
- Migrations
- JPA entities
- Repositories
- Database constraints
- Docker Compose basics

### Done when

- [ ] Product data comes from PostgreSQL
- [ ] Migration files are committed
- [ ] Database can be recreated from migrations
- [ ] Product listing still works after restart
- [ ] `docker compose up db` starts PostgreSQL locally

References:

- https://roadmap.sh/backend
- https://roadmap.sh/full-stack

---

## Phase 4: Auth, company login, and role-based permissions

### Goal

Add secure login and role-based access.

### Build

- [ ] Register API
- [ ] Login API
- [ ] Company register API
- [ ] Company login API
- [ ] Password hashing
- [ ] Session-based auth with secure, HttpOnly, SameSite cookies
- [ ] CSRF protection for cookie-authenticated unsafe methods
- [ ] Explicit CORS allowlist for frontend origins
- [ ] Customer role
- [ ] Owner/admin/manager/staff roles
- [ ] Company-scoped users
- [ ] Permission matrix
- [ ] Current user endpoint
- [ ] Protected customer endpoints
- [ ] Protected admin endpoints
- [ ] 401/403 tests

### Learn

- Authentication
- Authorization
- Spring Security
- Password hashing
- Role-based access control
- Company-scoped access
- Cookie security and CSRF
- No open endpoints

### Done when

- [ ] Guest cannot access customer APIs
- [ ] Customer cannot access admin APIs
- [ ] Admin can access admin APIs
- [ ] Staff cannot access another company's dashboard
- [ ] Logout invalidates the server session
- [ ] Tests prove protected endpoints are protected

References:

- https://roadmap.sh/backend
- https://roadmap.sh/api-security-best-practices
- https://roadmap.sh/projects/ecommerce-api

---

## Phase 5: Product and admin product management

### Goal

Build a real admin workflow.

### Build

- [ ] Admin product list
- [ ] Create product
- [ ] Edit product
- [ ] Deactivate product
- [ ] Stock quantity field
- [ ] Category management
- [ ] Product validation
- [ ] Audit log for admin actions

### Learn

- Admin CRUD
- Backend validation
- Permissions
- Audit logs
- Frontend forms
- Error states

### Done when

- [ ] Admin can manage products
- [ ] Customer only sees active products
- [ ] Product changes are audit logged
- [ ] Non-admin users cannot access admin product APIs

References:

- https://roadmap.sh/backend/projects
- https://roadmap.sh/full-stack

---

## Phase 6: Cart, checkout, and orders

### Goal

Build the core ecommerce flow.

### Build

- [ ] Add to cart API
- [ ] Update cart item quantity
- [ ] Remove cart item
- [ ] Cart total calculation
- [ ] Create order
- [ ] Define order states: draft, pending_payment, paid, cancelled, fulfilled
- [ ] Define payment states: unpaid, requires_payment, paid, failed, refunded
- [ ] Order items snapshot
- [ ] Reserve or deduct stock inside one transaction
- [ ] Order status lifecycle
- [ ] Order history page
- [ ] Admin order management

### Learn

- Ecommerce business logic
- Transactions
- Inventory consistency
- Edge cases
- Integration testing

### Critical edge cases

- [ ] Cannot checkout empty cart
- [ ] Cannot buy inactive product
- [ ] Cannot buy more than stock quantity
- [ ] Cart total cannot be trusted from frontend
- [ ] Price must be calculated on backend
- [ ] Stock deduction/reservation should be transactional
- [ ] Failed or abandoned payments must release reserved stock
- [ ] Duplicate checkout attempts must not create duplicate paid orders

### Done when

- [ ] Customer can create an order
- [ ] Stock reduces after order
- [ ] Admin can update order status
- [ ] Tests cover cart total and stock deduction

References:

- https://roadmap.sh/backend/projects
- https://roadmap.sh/system-design

---

## Phase 7: Stripe payment integration

### Goal

Add real external API integration using Stripe test mode.

### Build

- [ ] Create Stripe checkout session
- [ ] Redirect user to Stripe checkout
- [ ] Handle success/cancel pages
- [ ] Stripe webhook endpoint
- [ ] Verify webhook signature
- [ ] Store Stripe event IDs for idempotency
- [ ] Update payment status
- [ ] Update order status after payment success
- [ ] Release reserved stock after failed/cancelled payment

### Learn

- External API integration
- Webhooks
- Idempotency
- Secure payment flow
- Debugging third-party APIs

### Done when

- [ ] Test payment creates a paid order
- [ ] Failed/cancelled payment is handled
- [ ] Webhook endpoint is secured
- [ ] Webhook replay/duplicate event does not break order state
- [ ] Order/payment state transitions are documented and tested

References:

- https://roadmap.sh/api-design
- https://roadmap.sh/api-security-best-practices
- https://roadmap.sh/projects/ecommerce-api

---

## Phase 8: Product image upload service

### Goal

Add product image upload safely.

### Build

- [ ] Admin-only image upload endpoint
- [ ] File size validation
- [ ] File type validation
- [ ] Magic-byte validation
- [ ] Max image dimension validation
- [ ] Upload to Cloudinary or S3-compatible storage
- [ ] Randomized storage filename/key
- [ ] Server-side image transformation before display
- [ ] Simple resize/thumbnail transformation
- [ ] Store image URL in database
- [ ] Store thumbnail URL
- [ ] Reject unsafe files
- [ ] Tests for invalid uploads

### Learn

- File uploads
- Object storage
- Backend validation
- Security risks
- Admin-only endpoints

### Done when

- [ ] Admin can upload product images
- [ ] Product pages display images
- [ ] Non-admin users cannot upload product images
- [ ] Invalid files are rejected

References:

- https://roadmap.sh/backend/projects
- https://roadmap.sh/api-security-best-practices
- https://roadmap.sh/projects/image-processing-service

---

## Phase 9: Redis caching and rate limiting

### Goal

Improve performance and protect APIs.

### Build

- [ ] Redis in Docker Compose
- [ ] Cache product list
- [ ] Cache product detail
- [ ] Cache categories
- [ ] Cache best sellers
- [ ] Rate limit login endpoint
- [ ] Rate limit register endpoint
- [ ] Rate limit checkout endpoint
- [ ] Rate limit review endpoint
- [ ] Return proper 429 response
- [ ] Add dev-only `X-Cache: HIT/MISS` response header for cached product/category reads

### Learn

- Caching
- Cache invalidation
- Rate limiting
- API abuse prevention
- Performance basics

### Done when

- [ ] Product list uses cache
- [ ] Cache invalidates after admin product update
- [ ] Login endpoint blocks excessive attempts
- [ ] Rate-limit tests pass

References:

- https://roadmap.sh/backend
- https://roadmap.sh/api-design
- https://roadmap.sh/api-security-best-practices
- https://roadmap.sh/projects/caching-server

---

## Phase 10: Docker and Docker Compose

### Goal

Extend the local Compose setup into a full multi-service app.

### Build

- [ ] Backend Dockerfile
- [ ] Frontend Dockerfile
- [ ] Extend Docker Compose file
- [ ] PostgreSQL service
- [ ] Redis service
- [ ] Backend service
- [ ] Frontend service
- [ ] Environment variable configuration
- [ ] Local startup docs

### Learn

- Containers
- Multi-container apps
- Networking between services
- Environment variables
- Local production-like setup

### Done when

- [ ] `docker compose up` starts the project
- [ ] Frontend can call backend
- [ ] Backend can call PostgreSQL and Redis
- [ ] No secrets are committed

References:

- https://roadmap.sh/devops
- https://roadmap.sh/devops/projects
- https://roadmap.sh/projects/multi-container-service

---

## Phase 11: Testing strategy

### Goal

Learn to close the loop: build, test, deploy, debug, fix.

### Backend tests

- [ ] Unit tests for services
- [ ] Unit tests for cart total calculation
- [ ] Unit tests for stock deduction logic
- [ ] Unit tests for discount logic
- [ ] Integration tests for product APIs
- [ ] Integration tests for auth APIs
- [ ] Integration tests for admin authorization
- [ ] Integration tests for checkout
- [ ] Testcontainers later for PostgreSQL and Redis

### Frontend tests

- [ ] Component tests for cart
- [ ] Component tests for product cards
- [ ] Form validation tests
- [ ] End-to-end checkout test with Playwright later

### Done when

- [ ] CI runs tests automatically
- [ ] Protected endpoint tests prove 401/403 behavior
- [ ] Checkout logic has tests
- [ ] Bug fixes include regression tests

References:

- https://roadmap.sh/backend
- https://roadmap.sh/full-stack

---

## Phase 12: CI/CD with GitHub Actions

### Goal

Automate build and test checks.

### Build

- [ ] Frontend CI workflow
- [ ] Backend CI workflow
- [ ] Run lint
- [ ] Run tests
- [ ] Run build
- [ ] Block PR if CI fails
- [ ] Optional deploy workflow

### Example CI checks

```text
On pull request:
- install frontend dependencies
- run frontend lint
- run frontend tests
- build frontend
- install backend dependencies
- run backend tests
- build backend
```

### Learn

- CI/CD
- Pull request quality gates
- Automated testing
- Build pipelines
- Deployment workflow

### Done when

- [ ] Every PR runs CI
- [ ] Broken code cannot be merged casually
- [ ] Build status is visible on GitHub

References:

- https://roadmap.sh/devops
- https://roadmap.sh/git-github

---

## Phase 13: Logs, error tracking, and bug documentation

### Goal

Learn how to debug and explain failures.

### Build

- [ ] Structured backend logs
- [ ] Request ID / correlation ID
- [ ] Sentry integration
- [ ] Error boundaries in frontend
- [ ] Log failed checkout
- [ ] Log failed payment webhook
- [ ] Log admin permission failures
- [ ] Incident notes folder
- [ ] `pawmart-tools` Java CLI module or package
- [ ] CLI parses command-line arguments
- [ ] CLI reads exported log files
- [ ] CLI writes a JSON checksum manifest
- [ ] CLI parses JSON with Jackson
- [ ] CLI makes HTTP requests to PawMart health/API endpoints for smoke checks
- [ ] SHA-256 file integrity checker for exported logs
- [ ] Integrity check command supports init, check, and update

### Incident note template

Create files in `docs/incidents/`:

```markdown
# Incident: Short title

Date:
Environment:
Detected by:

## What broke?

## User impact

## Root cause

## How I debugged it

## Fix

## Regression test added

## Prevention

## Follow-up tasks
```

### Done when

- [ ] Errors are visible in logs
- [ ] Important errors appear in Sentry
- [ ] At least 3 bugs have incident notes
- [ ] At least 1 bug has a regression test
- [ ] CLI smoke check can call a running PawMart API
- [ ] Log integrity checker detects a modified log file

References:

- https://roadmap.sh/devops
- https://roadmap.sh/backend
- https://roadmap.sh/projects/file-integrity-checker

---

## Phase 14: SaaS dashboard charts and analytics

### Goal

Turn the admin area into a business dashboard.

### Build

- [ ] Dashboard summary API
- [ ] Sales chart
- [ ] Revenue chart
- [ ] Order chart
- [ ] Low-stock chart
- [ ] Company-scoped dashboard data
- [ ] Owner/admin/manager/staff dashboard permissions

### Learn

- Admin analytics APIs
- Dashboard UI patterns
- Company-scoped queries
- Role-based business software

### Done when

- [ ] Staff only sees dashboard data for their company
- [ ] Managers can view reports but cannot change owner/admin permissions
- [ ] Dashboard charts load from backend APIs

References:

- https://roadmap.sh/backend
- https://roadmap.sh/full-stack

---

## Phase 15: CSV/Excel upload and validation pipeline

### Goal

Import business data safely before saving it.

### Build

- [ ] CSV product import
- [ ] Excel product import
- [ ] CSV inventory import
- [ ] Excel inventory import
- [ ] Import preview before saving
- [ ] Row, column, file type, and file size validation
- [ ] Clear import error messages
- [ ] Import job and import error tables

### Learn

- CSV/Excel data ingestion
- Validation pipelines
- File upload security
- Import error handling

### Done when

- [ ] Valid imports can be previewed and saved
- [ ] Invalid imports show row-level errors
- [ ] Import data cannot cross company boundaries

References:

- https://roadmap.sh/backend
- https://roadmap.sh/data-engineer

---

## Phase 16: Monthly reports and PDF export

### Goal

Generate business reports that can be viewed and exported.

### Build

- [ ] Monthly sales report API
- [ ] Report generation endpoint
- [ ] PDF export endpoint
- [ ] Report export records
- [ ] AI summary simulation for monthly business performance

### Learn

- Report generation
- PDF generation
- Summary generation
- Authenticated file export

### Done when

- [ ] Company users can generate monthly reports
- [ ] PDF exports require login and company access
- [ ] AI summary simulation only uses the current company's data

References:

- https://roadmap.sh/backend
- https://roadmap.sh/data-engineer

---

## Phase 17: Background jobs and data pipelines

### Goal

Add backend data processing without overcomplicating the app.

### Build scheduled jobs

- [ ] Scheduled report generation
- [ ] Low-stock alert job
- [ ] Abandoned cart cleanup job
- [ ] Best-selling product calculation job
- [ ] Weekly recommendation job
- [ ] External supplier/product sync job

### Learn

- Data pipelines
- Batch jobs
- ETL thinking
- Scheduling
- Reporting tables
- Operational alerts

### Done when

- [ ] Jobs run on schedule
- [ ] Jobs write results to database
- [ ] Job failures are logged
- [ ] Admin dashboard can show reports/alerts

References:

- https://roadmap.sh/backend
- https://roadmap.sh/data-engineer

---

## Phase 18: Automated database backups

### Goal

Learn production database safety.

### Build

- [ ] Backup script using `pg_dump`
- [ ] Restore script using `psql`
- [ ] Backup schedule
- [ ] 12-hour scheduled backup option
- [ ] Backup logs
- [ ] Failure notification
- [ ] Secure remote/object storage option for backup files
- [ ] Restore documentation

### Learn

- Database backups
- Disaster recovery
- Cron/scheduled tasks
- Operational scripts
- Runbooks

### Done when

- [ ] Backup file can be created
- [ ] Backup success/failure is logged
- [ ] You can restore database locally from backup
- [ ] Restore steps are documented
- [ ] Restore drill has been run at least once

References:

- https://roadmap.sh/devops/projects
- https://roadmap.sh/devops
- https://roadmap.sh/projects/automated-backups

---

## Phase 19: Monitoring and alerts

### Goal

Know when the system is healthy or broken.

### Build

- [ ] Spring Boot Actuator health endpoints
- [ ] Prometheus metrics scraping
- [ ] Grafana dashboards
- [ ] API latency dashboard
- [ ] Error rate dashboard
- [ ] Order count dashboard
- [ ] Checkout failure dashboard
- [ ] Import failure dashboard
- [ ] Database connection health
- [ ] Redis health
- [ ] Alert for high error rate
- [ ] Alert for checkout failures
- [ ] Alert for import/job failures
- [ ] System metrics dashboard for CPU, memory, disk, and network
- [ ] Grafana auth is configured before any public exposure

### Learn

- Monitoring
- Metrics
- Alerts
- Observability
- Production debugging

### Done when

- [ ] You can see API latency
- [ ] You can see error rate
- [ ] You can see checkout/import failures
- [ ] You can trigger and observe a test alert

References:

- https://roadmap.sh/devops
- https://roadmap.sh/devops/projects
- https://roadmap.sh/projects/monitoring

---

## Phase 20: Deployment

### Goal

Deploy the app so it can be used outside your laptop.

### Build

- [ ] Deploy frontend
- [ ] Deploy backend
- [ ] Deploy managed PostgreSQL
- [ ] Deploy managed Redis
- [ ] Configure environment variables
- [ ] Configure CORS
- [ ] Configure HTTPS
- [ ] Configure HSTS
- [ ] Configure CSP
- [ ] Configure secure cookie settings
- [ ] Configure Referrer-Policy and X-Content-Type-Options
- [ ] Disable public production source maps or use hidden source maps
- [ ] Configure production logging
- [ ] Configure production error tracking

### Suggested first deployment

```text
Frontend: Vercel, Netlify, or Cloudflare Pages
Backend: Render, Railway, Fly.io, or AWS
Database: Managed PostgreSQL
Redis: Managed Redis
```

### Learn

- Hosting
- Cloud basics
- Environment variables
- Production configuration
- Debugging deployed apps

### Done when

- [ ] Public frontend URL works
- [ ] Frontend calls production backend
- [ ] Production backend uses production database
- [ ] Secrets are stored in platform env vars, not Git

References:

- https://roadmap.sh/devops
- https://roadmap.sh/full-stack

---

## Phase 21: Scaling, health checks, and rollback practice

### Goal

Learn safer production releases without overbuilding deployment infrastructure.

### Build

- [ ] Reverse proxy with Nginx or cloud load balancer
- [ ] Run two backend instances
- [ ] Add health checks
- [ ] Basic load balancing concept
- [ ] Rollback plan
- [ ] Release process documentation

### Learn

- Load balancing
- Horizontal scaling
- Health checks
- Rollbacks
- Release strategy

### Done when

- [ ] Two backend instances can run
- [ ] Traffic can be routed between instances
- [ ] Health checks can detect a bad instance
- [ ] Rollback steps are documented

References:

- https://roadmap.sh/devops
- https://roadmap.sh/devops/projects
- https://roadmap.sh/system-design
- https://roadmap.sh/projects/scalable-ecommerce-platform

---

## Phase 22: Optional microservices version

### Goal

Only do this after the monolith works well.

### Possible services

```text
product-service
cart-service
order-service
payment-service
inventory-service
notification-service
reporting-service
```

### Learn

- Service boundaries
- Distributed systems
- Message queues
- Event-driven architecture
- Failure handling
- Data consistency

### Warning

Do not start here. First build a clean modular monolith. Split services only after you understand the domain and have a working application.

Treat https://roadmap.sh/projects/scalable-ecommerce-platform as the late-stage version of PawMart, not a second app.

References:

- https://roadmap.sh/system-design
- https://roadmap.sh/backend
- https://roadmap.sh/devops
- https://roadmap.sh/projects/scalable-ecommerce-platform

---

## 12. Security Checklist

Use this checklist before merging any backend feature.

### Endpoint access

- [ ] Public endpoint is intentionally public
- [ ] Customer endpoint requires login
- [ ] Admin endpoint requires admin role
- [ ] Super-admin endpoint requires super-admin role
- [ ] Object ownership is checked
- [ ] User cannot access another user's order/cart/review
- [ ] Company-scoped admin data requires matching company access
- [ ] Staff from one company cannot access another company's dashboard

### Input validation

- [ ] Request body is validated
- [ ] Query params are validated
- [ ] IDs are validated
- [ ] File uploads validate type and size
- [ ] CSV/Excel imports validate file type, size, rows, columns, and malformed values
- [ ] Price is never trusted from frontend
- [ ] Role is never trusted from frontend

### Secrets

- [ ] `.env` is in `.gitignore`
- [ ] `.env.example` contains only fake values
- [ ] Stripe secret key is not committed
- [ ] Session secret is not committed
- [ ] Database password is not committed

### API protection

- [ ] Rate limit login
- [ ] Rate limit registration
- [ ] Rate limit checkout
- [ ] Rate limit reviews
- [ ] Validate Stripe webhook signature
- [ ] Use proper CORS settings
- [ ] Return safe error messages
- [ ] PDF report exports require authentication and company access
- [ ] AI summaries never expose another company's data
- [ ] Admin/business actions create audit logs
- [ ] Configure CSP before production
- [ ] Configure HSTS before production
- [ ] Configure secure cookie flags before production
- [ ] Run dependency audit before release
- [ ] Do not expose public production source maps

### Tests

- [ ] Test unauthenticated request returns 401
- [ ] Test unauthorized role returns 403
- [ ] Test users cannot access other users' resources
- [ ] Test invalid input returns 400
- [ ] Test rate limit returns 429

References:

- https://roadmap.sh/api-security-best-practices
- https://roadmap.sh/api-design

---

## 13. System Design Notes to Write

Create design notes in `docs/adr/` or `docs/diagrams/`.

### Required design documents

- [ ] `ADR-001-tech-stack.md`
- [ ] `ADR-002-auth-strategy.md`
- [ ] `ADR-003-database-schema.md`
- [ ] `ADR-004-checkout-flow.md`
- [ ] `ADR-005-image-storage.md`
- [ ] `ADR-006-caching-strategy.md`
- [ ] `ADR-007-rate-limiting.md`
- [ ] `ADR-008-background-jobs.md`
- [ ] `ADR-009-deployment-strategy.md`
- [ ] `ADR-010-monitoring-and-alerts.md`
- [ ] `ADR-011-cli-tools.md`
- [ ] `ADR-012-company-permissions.md`
- [ ] `ADR-013-import-validation-pipeline.md`
- [ ] `ADR-014-reporting-and-pdf-export.md`

### Diagrams to create

- [ ] High-level architecture diagram
- [ ] Checkout sequence diagram
- [ ] Auth flow diagram
- [ ] Admin product management flow
- [ ] Background jobs flow
- [ ] Deployment architecture diagram

References:

- https://roadmap.sh/system-design

---

## 14. Definition of Done

A feature is not done when it only works on your laptop.

A feature is done when:

- [ ] It has frontend UI if needed
- [ ] It has backend API if needed
- [ ] It has database migration if needed
- [ ] It validates input
- [ ] It has correct auth/permission checks
- [ ] It handles errors
- [ ] It has tests
- [ ] It has useful logs
- [ ] It does not expose secrets
- [ ] It has been tested manually
- [ ] It passes CI
- [ ] It has documentation if needed
- [ ] Any bugs found were documented

---

## 15. Weekly Review Template

Use this every week.

```markdown
# PawMart Weekly Review

Week:

## What I built

- 

## What I learned

- 

## What broke

- 

## How I fixed it

- 

## Tests added

- 

## Security checks completed

- 

## Git practice completed

- [ ] Branches
- [ ] Clean commits
- [ ] Pull request
- [ ] Rebase
- [ ] Squash
- [ ] PR description

## Next week

- 
```

---

## 16. MVP Cut Line

If the project becomes too large, finish this MVP first:

- [ ] React storefront
- [ ] Spring Boot product API
- [ ] PostgreSQL database
- [ ] Auth with customer/company roles
- [ ] Admin product management
- [ ] Cart
- [ ] Checkout/order creation without Stripe first
- [ ] Basic company-scoped dashboard
- [ ] Basic tests
- [ ] Docker Compose
- [ ] GitHub Actions CI
- [ ] Deployment

After MVP, add:

- [ ] Stripe
- [ ] Image uploads
- [ ] CSV/Excel imports
- [ ] Charts, reports, and PDF exports
- [ ] AI summary simulation
- [ ] Redis caching
- [ ] Rate limiting
- [ ] Logs and Sentry
- [ ] Background jobs
- [ ] DB backups
- [ ] Prometheus/Grafana
- [ ] Scaling, health checks, and rollback practice

---

## 17. Final Portfolio Description

Use this when the project is complete:

> PawMart is a production-style pet shop ecommerce and SaaS-style business dashboard built with React, Spring Boot, PostgreSQL, Redis, Docker, and GitHub Actions. It includes customer shopping, admin product management, company-scoped role-based dashboard users, CSV/Excel imports, validation pipelines, charts, monthly reports, PDF exports, audit logs, Stripe checkout, image uploads, caching, rate limiting, scheduled jobs, AI summary simulation, database backups, logs, error tracking, monitoring dashboards, alerts, and deployment workflows.

---

## 18. Final Skill Coverage Checklist

When this roadmap is complete, you should have touched every original learning goal.

| Learning goal | Covered by |
|---|---|
| Backend data pipelines | Background jobs, reports, low-stock alerts, abandoned carts |
| APIs | Product, cart, order, auth, payment, admin, dashboard, import, and report APIs |
| End-to-end engineering | Frontend to backend to database to deploy |
| API integration | Stripe, Cloudinary/S3, Sentry, external product/supplier sync |
| Git control | Branches, PRs, rebasing, squashing, clean commits |
| Document what broke | Incident notes and weekly reviews |
| Unit tests, deploy, debug | CI, tests, deployment, logs, Sentry |
| System design | Architecture diagrams, checkout flow, scaling notes |
| System architecture | Frontend, backend, DB, cache, storage, jobs, monitoring |
| Frontend | React storefront and admin UI |
| APIs and backend logic | Spring Boot modules and services |
| Databases and storage | PostgreSQL, Flyway, image storage |
| Auth and permissions | Spring Security, customer/company roles, staff permissions |
| Hosting and cloud | Frontend/backend deployment |
| CI/CD and version control | GitHub Actions and Git workflow |
| Security | API security checklist |
| Rate limiting | Redis-backed rate limits |
| Caching and CDN | Redis caching, image CDN/storage later |
| Error tracking and logs | Sentry and structured logs |
| Monitoring and alerts | Actuator, Prometheus, Grafana |
| Testing | Unit, integration, API, frontend, E2E tests |
| Load balancing and scaling | Nginx/load balancer, multi-instance backend, health checks, rollback docs |
| `.env` to `.gitignore` | Project setup and secret management |
| No open endpoints | Auth tests, permission checks, security checklist |
| SaaS dashboard | Company users, roles, dashboard charts, reports, imports, audit logs |

---

## 19. Recommended Build Order Summary

```text
0. Project setup
1. React storefront with mock data
2. Spring Boot backend skeleton
3. PostgreSQL and Flyway migrations
4. Auth, company login, and role-based permissions
5. Product and admin product management
6. Cart + checkout + orders
7. Stripe payment integration
8. Product image upload service
9. Redis caching + rate limiting
10. Docker + Docker Compose
11. Testing strategy
12. GitHub Actions CI/CD
13. Logs, error tracking, and bug documentation
14. SaaS dashboard charts and analytics
15. CSV/Excel upload and validation pipeline
16. Monthly reports and PDF export
17. Background jobs/data pipelines
18. Automated DB backups
19. Monitoring + alerts
20. Deployment
21. Scaling, health checks, and rollback practice
22. Optional microservices version
```

---

## 20. Rule for Not Getting Lost

For every new feature, write one sentence before coding:

```text
This feature teaches me: <frontend/backend/devops/security/testing/system-design topic>.
```

If a feature does not teach you something important or improve PawMart as a product, skip it for now.
