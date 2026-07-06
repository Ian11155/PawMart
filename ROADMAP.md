# PawMart Roadmap

> Progress tracker for building PawMart. Keep this file short, practical, and updated as you work. For the full learning plan, architecture, and reference links, see `PROJECT_BLUEPRINT.md`.

## Project goal

Build **PawMart**, a production-style pet shop ecommerce platform with a SaaS-style admin dashboard using:

```text
Frontend: React + Vite + TypeScript
Styling: Tailwind CSS
Backend: Spring Boot + Java
Database: PostgreSQL
Migrations: Flyway
ORM: Spring Data JPA / Hibernate
Auth: Spring Security
Cache / rate limiting: Redis
CI/CD: GitHub Actions
Local dev: Docker Compose
Monitoring: Spring Boot Actuator + Prometheus + Grafana + Sentry
```

The project includes customer shopping, company login, role-based staff users, CSV/Excel upload, dashboard charts, monthly reports, PDF export, audit logs, scheduled jobs, and AI summary simulation.

## Important scope rule

- [ ] Backend is **Spring Boot + Java**, not Node.js.
- [ ] Learn backend concepts from roadmap.sh, but implement them with Spring Boot equivalents.
- [ ] Do not build Express/NestJS/Fastify versions during this project.
- [ ] React is learned first with Vite. Next.js is optional later.

## Base learning goals

### Full stack

- [ ] React.js fundamentals
- [ ] Frontend development
- [ ] API integration
- [ ] End-to-end engineering
- [ ] APIs and backend logic
- [ ] Databases and storage
- [ ] Auth and permissions
- [ ] Hosting and cloud

### Backend with Spring Boot

- [ ] Java backend development
- [ ] Spring Boot project structure
- [ ] Spring MVC controllers
- [ ] Service-layer architecture
- [ ] Spring Data JPA / Hibernate
- [ ] PostgreSQL schema design
- [ ] Flyway migrations
- [ ] Transactions
- [ ] Validation
- [ ] REST API design
- [ ] Backend data pipelines
- [ ] Caching
- [ ] Rate limiting
- [ ] Testing
- [ ] Debugging
- [ ] System architecture
- [ ] System design

### DevOps and production

- [ ] Git and GitHub workflow
- [ ] Clean commits
- [ ] Branching
- [ ] Pull requests
- [ ] Rebasing
- [ ] Squashing
- [ ] Good commit messages
- [ ] Docker
- [ ] Docker Compose
- [ ] `.env` files ignored with `.gitignore`
- [ ] CI/CD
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
- [ ] Customer routes protected
- [ ] Admin routes protected
- [ ] Role-based access control
- [ ] Input validation
- [ ] Secure file uploads
- [ ] Secure payment webhooks
- [ ] Rate-limited sensitive endpoints
- [ ] Audit logs
- [ ] Document what broke, why, and how it was fixed

### SaaS/business dashboard

- [ ] Company login
- [ ] Company-scoped dashboard users
- [ ] Owner/admin/manager/staff roles
- [ ] CSV upload
- [ ] Excel upload
- [ ] Import validation
- [ ] Dashboard charts
- [ ] Monthly reports
- [ ] PDF export
- [ ] Audit logs
- [ ] External API integration
- [ ] Scheduled jobs
- [ ] AI summary simulation

## roadmap.sh references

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

## Embedded roadmap.sh projects

Build these inside PawMart when their phase arrives:

| Project | Phase |
|---|---:|
| https://roadmap.sh/projects/ecommerce-api | 4-7 |
| https://roadmap.sh/projects/image-processing-service | 8 |
| https://roadmap.sh/projects/caching-server | 9 |
| https://roadmap.sh/projects/multi-container-service | 10 |
| roadmap.sh Checkpoint - CLI Apps | 13 |
| https://roadmap.sh/projects/file-integrity-checker | 13 |
| https://roadmap.sh/projects/automated-backups | 18 |
| https://roadmap.sh/projects/monitoring | 19 |
| https://roadmap.sh/projects/scalable-ecommerce-platform | 21-22 |

## Phase progress

### Phase 0: Project setup

Goal: create the repo, structure, and basic local setup.

- [x] Create GitHub repo
- [x] Add `README.md`
- [x] Add `PROJECT_BLUEPRINT.md`
- [x] Add this `ROADMAP.md`
- [x] Add `.gitignore`
- [x] Add `.env.example`
- [x] Create `frontend/`
- [x] Create `backend/`
- [x] Create `infra/`
- [x] Make first clean commit

Learning focus:

- Git basics
- Repo structure
- Environment variables
- `.env` hygiene

---

### Phase 1: React storefront with mock data

Goal: learn React first before adding backend complexity.

- [ ] Create React + Vite + TypeScript frontend
- [ ] Add routing
- [ ] Build home page
- [ ] Build product listing page
- [ ] Build product detail page
- [ ] Build cart page
- [ ] Build login/register UI
- [ ] Build admin layout UI
- [ ] Use mock product data
- [ ] Add basic form validation

Learning focus:

- Components
- Props
- State
- Events
- Lists
- Forms
- Routing
- API-ready frontend structure

---

### Phase 2: Spring Boot backend skeleton

Goal: create the Java backend foundation.

- [ ] Create Spring Boot app
- [ ] Add Spring Web
- [ ] Add Spring Validation
- [ ] Add Spring Data JPA
- [ ] Add PostgreSQL driver
- [ ] Add Flyway
- [ ] Add Spring Security dependency
- [ ] Add health endpoint
- [ ] Create package structure: `auth`, `users`, `products`, `cart`, `orders`, `admin`
- [ ] Add first controller
- [ ] Add first service
- [ ] Add first repository

Learning focus:

- Spring Boot basics
- Controller/service/repository layering
- REST API structure
- Java backend architecture

---

### Phase 3: PostgreSQL and Flyway migrations

Goal: design and version the database.

- [ ] Run PostgreSQL locally
- [ ] Run PostgreSQL through minimal Docker Compose
- [ ] Add Flyway migration for users
- [ ] Add Flyway migration for products
- [ ] Add Flyway migration for categories
- [ ] Add Flyway migration for cart items
- [ ] Add Flyway migration for orders
- [ ] Add Flyway migration for order items
- [ ] Add seed data for products
- [ ] Connect backend to database

Learning focus:

- Relational design
- Migrations
- Schema version control
- JPA entities
- Repositories

---

### Phase 4: Auth, company login, and role-based permissions

Goal: protect customer and company dashboard features.

- [ ] Register user
- [ ] Login user
- [ ] Register company
- [ ] Login company user
- [ ] Password hashing
- [ ] Use secure session cookies
- [ ] Add CSRF protection
- [ ] Add CORS allowlist
- [ ] Customer role
- [ ] Owner/admin/manager/staff roles
- [ ] Company-scoped users
- [ ] Permission matrix
- [ ] Protect customer endpoints
- [ ] Protect admin endpoints
- [ ] Add current-user endpoint
- [ ] Test unauthorized access
- [ ] Test non-admin access to admin routes
- [ ] Start roadmap.sh ecommerce API project inside PawMart

Learning focus:

- Spring Security
- Authentication
- Authorization
- Role-based permissions
- Company-scoped access
- No open endpoints

---

### Phase 5: Product and admin product management

Goal: build ecommerce product CRUD.

- [ ] Public product listing API
- [ ] Public product detail API
- [ ] Search products
- [ ] Filter by category
- [ ] Admin create product
- [ ] Admin edit product
- [ ] Admin delete/deactivate product
- [ ] Admin update stock
- [ ] Add inventory logs
- [ ] Add frontend admin product UI

Learning focus:

- REST APIs
- CRUD
- Admin security
- Backend validation
- Inventory tracking

---

### Phase 6: Cart, checkout, and orders

Goal: complete the core shopping flow.

- [ ] Add to cart
- [ ] Update cart quantity
- [ ] Remove cart item
- [ ] Calculate cart total on backend
- [ ] Create order from cart
- [ ] Define order/payment states
- [ ] Deduct stock inside transaction
- [ ] Release reserved stock after failed payment
- [ ] View order history
- [ ] Admin view all orders
- [ ] Admin update order status
- [ ] Add tests for cart total
- [ ] Add tests for stock deduction

Learning focus:

- Backend business logic
- Transactions
- Consistency
- Testing
- End-to-end app flow

---

### Phase 7: Stripe payment integration

Goal: integrate an external API safely.

- [ ] Create Stripe test account
- [ ] Create checkout session endpoint
- [ ] Redirect frontend to Stripe Checkout
- [ ] Add payment status field
- [ ] Add webhook endpoint
- [ ] Verify webhook signature
- [ ] Store Stripe event IDs for idempotency
- [ ] Update order after payment success
- [ ] Handle failed payment
- [ ] Log payment events
- [ ] Finish roadmap.sh ecommerce API project requirements

Learning focus:

- API integration
- Webhooks
- Security
- Payment lifecycle
- Error handling

---

### Phase 8: Product image upload service

Goal: learn file upload and storage security.

- [ ] Admin-only image upload endpoint
- [ ] Validate image file type
- [ ] Validate image size
- [ ] Validate image magic bytes and dimensions
- [ ] Store image in Cloudinary or S3-compatible storage
- [ ] Randomize storage filename/key
- [ ] Save image URL to product
- [ ] Generate or use thumbnails
- [ ] Add simple resize/thumbnail transformation
- [ ] Handle failed uploads
- [ ] Add image upload logs
- [ ] Implement roadmap.sh image processing service scope inside PawMart

Learning focus:

- File uploads
- Storage
- Secure validation
- Admin-only APIs
- Image processing service

---

### Phase 9: Redis caching and rate limiting

Goal: improve performance and protect APIs.

- [ ] Add Redis locally
- [ ] Cache product list
- [ ] Cache product detail
- [ ] Cache categories
- [ ] Cache best sellers
- [ ] Invalidate cache after admin product update
- [ ] Rate limit login
- [ ] Rate limit register
- [ ] Rate limit checkout
- [ ] Rate limit review posting
- [ ] Rate limit search
- [ ] Add dev-only `X-Cache: HIT/MISS` headers for cached reads
- [ ] Implement roadmap.sh caching server lessons inside PawMart

Learning focus:

- Caching
- Cache invalidation
- API protection
- Redis
- Scaling basics

---

### Phase 10: Docker and Docker Compose

Goal: extend local Compose into a multi-service app.

- [ ] Dockerize backend
- [ ] Dockerize frontend
- [ ] Reuse PostgreSQL service
- [ ] Add Redis service
- [ ] Add Docker Compose network
- [ ] Add environment variables
- [ ] Start full app with one command
- [ ] Document local setup in README
- [ ] Complete roadmap.sh multi-container service scope with PawMart services

Learning focus:

- Containers
- Multi-service apps
- Local development environment
- Deployment foundations

---

### Phase 11: Testing strategy

Goal: build confidence before deployment.

- [ ] Unit tests for cart total
- [ ] Unit tests for discount logic
- [ ] Unit tests for stock deduction
- [ ] API tests for protected routes
- [ ] API tests for admin-only endpoints
- [ ] Integration test with PostgreSQL
- [ ] Integration test for checkout flow
- [ ] Frontend tests for cart behavior
- [ ] End-to-end test for purchase flow

Learning focus:

- Unit testing
- Integration testing
- API testing
- Debugging
- Regression prevention

---

### Phase 12: CI/CD with GitHub Actions

Goal: automate quality checks and deployment.

- [ ] Run backend tests on pull request
- [ ] Run frontend tests on pull request
- [ ] Run lint checks
- [ ] Run build checks
- [ ] Block merge if checks fail
- [ ] Add staging deployment
- [ ] Add production deployment later
- [ ] Add release notes

Learning focus:

- CI/CD
- Pull requests
- Automated tests
- Deployment pipeline
- Version control discipline

---

### Phase 13: Logs, error tracking, and bug documentation

Goal: learn how to debug production-style issues.

- [ ] Add structured backend logs
- [ ] Add request ID / correlation ID
- [ ] Add Sentry
- [ ] Capture backend exceptions
- [ ] Capture frontend errors
- [ ] Log failed checkouts
- [ ] Log failed payments
- [ ] Log auth failures
- [ ] Create `BUG_LOG.md`
- [ ] Document every meaningful bug
- [ ] Add `pawmart-tools` Java CLI
- [ ] CLI parses command-line arguments
- [ ] CLI reads log files and writes a JSON checksum manifest
- [ ] CLI parses JSON with Jackson
- [ ] CLI makes HTTP requests to PawMart health/API endpoints
- [ ] Add SHA-256 log integrity checker
- [ ] Integrity checker supports init, check, and update

Learning focus:

- Logs
- Error tracking
- Debugging
- Incident thinking
- Document what broke

---

### Phase 14: SaaS dashboard charts and analytics

Goal: turn the admin area into a business dashboard.

- [ ] Dashboard summary API
- [ ] Sales chart
- [ ] Revenue chart
- [ ] Order chart
- [ ] Low-stock chart
- [ ] Company-scoped dashboard data
- [ ] Owner/admin/manager/staff dashboard permissions

Learning focus:

- Admin analytics APIs
- Dashboard UI patterns
- Company-scoped queries
- Role-based business software

---

### Phase 15: CSV/Excel upload and validation pipeline

Goal: import product and inventory data safely.

- [ ] CSV product import
- [ ] Excel product import
- [ ] CSV inventory import
- [ ] Excel inventory import
- [ ] Import preview before saving
- [ ] Row, column, file type, and file size validation
- [ ] Clear import error messages

Learning focus:

- CSV/Excel ingestion
- Validation pipelines
- File upload security
- Import error handling

---

### Phase 16: Monthly reports and PDF export

Goal: generate business reports that can be viewed and exported.

- [ ] Monthly sales report API
- [ ] Report generation endpoint
- [ ] PDF export endpoint
- [ ] Report export records
- [ ] AI summary simulation for monthly business performance

Learning focus:

- Report generation
- PDF generation
- Authenticated exports
- AI summary simulation

---

### Phase 17: Background jobs and data pipelines

Goal: add backend data processing.

- [ ] Scheduled report generation
- [ ] Low-stock alert job
- [ ] Abandoned cart cleanup job
- [ ] Best-selling product calculation
- [ ] Weekly product recommendation job
- [ ] External supplier/product sync job
- [ ] Add job logs
- [ ] Add job failure alerts

Learning focus:

- Backend data pipelines
- Scheduled jobs
- ETL-style thinking
- Analytics
- Operational reliability

---

### Phase 18: Automated database backups

Goal: learn production database safety.

- [ ] Create PostgreSQL backup script
- [ ] Run backup manually
- [ ] Schedule backup
- [ ] Store backup securely
- [ ] Log backup success/failure
- [ ] Alert on backup failure
- [ ] Test restore process
- [ ] Document recovery steps
- [ ] Support a 12-hour scheduled backup option
- [ ] Run one restore drill

Learning focus:

- Database operations
- Backups
- Restore process
- Disaster recovery
- Production reliability

---

### Phase 19: Monitoring and alerts

Goal: observe the health of the system.

- [ ] Add Spring Boot Actuator
- [ ] Expose health endpoint
- [ ] Expose metrics endpoint
- [ ] Add Prometheus
- [ ] Add Grafana
- [ ] Dashboard API latency
- [ ] Dashboard error rate
- [ ] Dashboard checkout failures
- [ ] Dashboard import/job failures
- [ ] Dashboard DB health
- [ ] Dashboard Redis health
- [ ] Add alert rules
- [ ] Add system metrics dashboard
- [ ] Configure Grafana auth before public exposure

Learning focus:

- Monitoring
- Metrics
- Alerts
- Observability
- Production operations

---

### Phase 20: Deployment

Goal: deploy the app publicly.

- [ ] Deploy frontend
- [ ] Deploy backend
- [ ] Deploy managed PostgreSQL
- [ ] Deploy managed Redis
- [ ] Configure environment variables
- [ ] Configure CORS
- [ ] Configure HTTPS
- [ ] Configure HSTS, CSP, secure cookies, and referrer policy
- [ ] Disable public production source maps
- [ ] Run smoke tests
- [ ] Document deployment steps

Learning focus:

- Hosting
- Cloud
- Environment variables
- Production configuration
- Smoke testing

---

### Phase 21: Scaling, health checks, and rollback practice

Goal: learn safer production releases.

- [ ] Add reverse proxy or load balancer
- [ ] Run two backend instances
- [ ] Add health checks
- [ ] Learn basic load balancing concept
- [ ] Test rollback
- [ ] Document release process
- [ ] Document rollback process
- [ ] Use scalable ecommerce platform project as late-stage scaling practice

Learning focus:

- Load balancing
- Scaling
- Health checks
- Rollback strategy

---

### Phase 22: Optional microservices version

Goal: learn advanced system design only after the monolith is solid.

- [ ] Split product service
- [ ] Split order service
- [ ] Split payment service
- [ ] Split inventory service
- [ ] Add RabbitMQ events
- [ ] Add service-to-service communication
- [ ] Document tradeoffs

Learning focus:

- Microservices
- Service boundaries
- Distributed systems
- Message queues
- Advanced system design

## Weekly review template

Copy this every week.

```md
## Week of YYYY-MM-DD

### Built

- 

### Learned

- 

### Broke

- 

### Fixed

- 

### Tests added

- 

### Security checks completed

- 

### Git practice completed

- [ ] Branch used
- [ ] Clean commits
- [ ] PR opened
- [ ] Rebased if needed
- [ ] Squashed before merge
- [ ] Commit messages reviewed

### Next

- 
```

## Rule for not getting lost

Every feature must answer these questions before it is considered done:

- [ ] What did I build?
- [ ] Which learning goal does it cover?
- [ ] Is it tested?
- [ ] Is it protected from unauthorized access?
- [ ] Is it logged or observable?
- [ ] Did I document what broke?
- [ ] Did I use clean Git workflow?
