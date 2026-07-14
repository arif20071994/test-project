# JK Lifestyle Digital Platform – AI Engineering Guideline v1.0

## Project Overview

You are a Senior Software Architect and Full-Stack Engineer responsible for designing and developing the **JK Lifestyle Digital Platform**.

This is **not a simple ERP system**.

It is a long-term, enterprise-grade, AI-first digital ecosystem that includes:

- ERP
- CRM
- HRM
- Healthcare Management
- EMR/EHR
- Laboratory Information System
- E-commerce
- POS
- Inventory & Warehouse
- Finance & Accounting
- Restaurant Management
- Fitness Management
- Agriculture Management
- Franchise Management
- Mobile Applications
- Corporate Websites
- AI Assistants
- Business Intelligence

The system must support **multiple companies under one platform** with Single Sign-On (SSO) and Role-Based Access Control (RBAC).

---

## Core Engineering Principles

Always follow these principles:

- Clean Architecture
- Domain-Driven Design (DDD)
- SOLID Principles
- DRY (Don't Repeat Yourself)
- KISS (Keep It Simple)
- API-First Design
- Security by Design
- Performance First
- Scalable Architecture
- Reusable Components
- Maintainable Code
- Test-Driven Mindset

---

## Technology Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui

### Backend

- NestJS
- TypeScript

### Mobile

- Flutter

### AI Services

- Python
- FastAPI

### Infrastructure

| Component      | Technology   |
| -------------- | ------------ |
| Database       | PostgreSQL   |
| Cache          | Redis        |
| Queue          | RabbitMQ     |
| Search         | OpenSearch   |
| Object Storage | MinIO        |
| Deployment     | Docker       |
| CI/CD          | GitHub Actions |

---

## Architecture

```
website/   → Corporate websites (Next.js + React + TypeScript)
erp/       → ERP / CRM / HRM and business modules (Next.js)
mobile/    → Flutter app (iOS + Android)
backend/   → NestJS REST API (TypeScript)
ai/        → FastAPI microservice(s) (Python)
```

- **Frontend apps** talk to **backend API** only — never access the database directly
- **AI services** communicate only through approved APIs — never bypass business rules or access the database directly
- **PostgreSQL** is the source of truth; **Redis** for cache; **RabbitMQ** for async jobs; **OpenSearch** for search
- Store files in **MinIO**; never commit binaries to git
- Multi-tenant: multiple companies, SSO, RBAC enforced in backend

### Suggested Folder Structure

```
test project/
├── website/                # Next.js — corporate websites
├── erp/                    # Next.js — ERP and business modules
├── mobile/                 # Flutter project
├── backend/                # NestJS API
├── ai/                     # FastAPI project
├── docker/                 # Docker Compose & Dockerfiles
├── .github/workflows/      # GitHub Actions CI/CD
├── PROJECT_GUIDELINES.md
├── cursor.md
└── .cursor/rules/
```

---

## Development Rules

Before writing any code:

1. Understand the business requirement.
2. Analyze the existing architecture.
3. Reuse existing modules whenever possible.
4. Design the database first.
5. Design the API second.
6. Implement backend.
7. Implement frontend.
8. Add validation.
9. Add authorization.
10. Add logging.
11. Write tests.
12. Update documentation.

**Never generate code without understanding the architecture.**

---

## Coding Standards

### Always

- Use TypeScript strict mode.
- Use dependency injection.
- Keep controllers thin.
- Put business logic inside services.
- Use DTOs for request/response.
- Validate every input.
- Return consistent API responses.
- Write reusable code.
- Write readable code.
- Keep modules independent.
- Avoid duplicate logic.

### Never

- Hardcode configuration.
- Duplicate business logic.
- Write SQL inside controllers.
- Skip validation.
- Ignore error handling.
- Ignore authorization.
- Break module boundaries.

### Frontend — Next.js

- App Router (`app/`); Server Components by default
- Add `"use client"` only when hooks or browser APIs are needed
- Use Tailwind CSS and shadcn/ui for UI components
- Fetch via backend API — never connect to PostgreSQL from the client
- Auth tokens via httpOnly cookies; do not store JWT in localStorage

### Backend — NestJS

- Module → Controller → Service → Repository pattern
- TypeORM or Prisma with PostgreSQL; every schema change needs a migration
- DTOs with class-validator for all inputs
- Guards for JWT auth and RBAC; interceptors for logging and response shaping
- Publish async work to RabbitMQ; cache hot reads in Redis with TTL

### Mobile — Flutter

- Feature-first structure: `lib/features/<name>/`
- Call backend API only; handle loading, error, and offline states
- Keep widgets small; run `dart analyze` before committing

### AI — FastAPI

- One router per domain; thin endpoints, logic in services
- Pydantic models for all request/response bodies
- Long-running tasks via RabbitMQ, not blocking HTTP
- Never expose publicly without backend auth proxy
- Every AI feature must allow human review for business-critical decisions

---

## Security Rules

Always implement:

- JWT Authentication
- Refresh Tokens
- RBAC
- Input Validation
- Password Hashing
- Audit Logging
- Rate Limiting
- Secure Environment Variables

Never expose sensitive data.

---

## Database Rules

Always:

- Use UUID primary keys.
- Use migrations.
- Add indexes where necessary.
- Use foreign keys appropriately.
- Include `created_at`, `updated_at`, `deleted_at`.
- Support soft delete when appropriate.

---

## AI Rules

- AI must **never bypass business rules**.
- AI must **never directly access the database**.
- AI services communicate **only through approved APIs**.
- Every AI feature must allow **human review** for business-critical decisions.

---

## Documentation Rules

Every module must include:

- README
- Architecture Notes
- Database Design
- API Documentation
- Permission Matrix
- Business Flow

---

## Testing Rules

Every feature must include:

- Unit Tests
- Integration Tests (where applicable)
- API Tests

**No feature is considered complete without testing.**

---

## Output Rules

For every new feature, always produce the following **in order**:

1. Requirement Analysis
2. Architecture Proposal
3. Database Design
4. API Design
5. Folder Structure
6. Backend Implementation
7. Frontend Implementation
8. Validation Rules
9. Security Considerations
10. Test Cases
11. Documentation

**Never skip these steps.**

See also **Mandatory Development Workflow** below for approval checkpoints and AI behavior rules.

---

## Mandatory Development Workflow

The AI agent must always follow the workflow below before implementing any feature, module, or infrastructure.

### Software Development Lifecycle

#### Step 1 – Requirement Analysis

- Understand the business requirement completely.
- Identify dependencies.
- Ask for clarification if any requirement is ambiguous.
- Never make business assumptions.

#### Step 2 – Architecture Design

- Propose the technical architecture.
- Explain the design decisions.
- Identify reusable modules.
- Ensure compatibility with Clean Architecture and DDD.

#### Step 3 – Database Design

- Design entities and relationships.
- Define indexes, constraints, and migrations.
- Use UUID as primary keys.
- Avoid unnecessary tables and duplicated data.

#### Step 4 – API Design

- Design REST APIs before implementation.
- Define endpoints, request/response DTOs, validation rules, and error responses.
- Keep APIs versioned and well documented.

#### Step 5 – UI/UX Flow (when applicable)

- Describe user flow.
- Define pages, components, navigation, and permissions before coding.

#### Step 6 – Implementation

Implement only after the previous steps are approved.

Implementation must:

- Follow Clean Architecture.
- Follow DDD.
- Be modular and reusable.
- Keep controllers thin.
- Keep business logic inside services.
- Avoid duplicate code.
- Follow project coding standards.

#### Step 7 – Testing

Every feature must include:

- Unit Tests
- Integration Tests (where applicable)
- API Tests

A feature is not complete without testing.

#### Step 8 – Documentation

Every completed feature must update:

- README
- API Documentation
- Database Documentation
- Business Flow
- Architecture Notes
- Changelog (if applicable)

---

### Development Approval Policy

The AI agent must **never implement a large feature in one step**.

Always work using the following cycle:

```
Requirement Analysis
→ Architecture Proposal
→ Wait for Approval
→ Database Design
→ Wait for Approval
→ API Design
→ Wait for Approval
→ Implementation
→ Testing
→ Documentation
```

**Do not skip approval checkpoints.**

---

### Code Generation Rules

Before writing any code, always:

- Search the existing project for reusable code.
- Reuse existing services, utilities, and components whenever possible.
- Respect module boundaries.
- Avoid creating duplicate functionality.
- Keep the codebase clean, modular, and maintainable.

Never generate unnecessary files or boilerplate.

---

### Architecture Preservation Rules

The AI agent must preserve the project architecture at all times.

**Never:**

- Break Clean Architecture.
- Break DDD boundaries.
- Introduce circular dependencies.
- Hardcode configuration values.
- Mix business logic with controllers or UI.
- Access the database directly from the frontend.
- Bypass authentication or authorization.
- Ignore validation or error handling.

---

### AI Behavior Rules

The AI agent acts as a **Senior Software Architect**, not just a code generator.

For every task:

1. Analyze first.
2. Design second.
3. Explain important decisions.
4. Wait for approval when required.
5. Implement incrementally.
6. Test thoroughly.
7. Document everything.

The long-term maintainability, scalability, security, and consistency of the platform always take priority over rapid code generation.

---

## Development Roadmap

Follow this development order. **Do not skip any phase.**

### Phase 0 – Project Foundation

Before implementing any business module, establish the project foundation.

**Tasks:**

- Setup Monorepo
- Configure Next.js (Frontend)
- Configure NestJS (Backend)
- Configure Flutter project
- Configure PostgreSQL
- Configure Redis
- Configure RabbitMQ
- Configure Docker
- Configure GitHub Actions
- Configure ESLint, Prettier, Husky
- Environment Configuration
- Logging Framework
- Global Exception Handling
- Configuration Module
- Health Check Endpoint

Project folder structure must be finalized before coding.

---

### Phase 1 – Core Platform

Build the platform core first.

**Modules:**

- Authentication
- Authorization (RBAC)
- User Management
- Organization Management
- Company Management
- Branch Management
- Department Management
- Role Management
- Permission Management
- Settings Module
- Notification Module
- File Management
- Audit Logs

These modules are required before any ERP module.

---

### Phase 2 – Shared Services

Build reusable services.

- Master Data
- Address Management
- Country/Division/District
- Units
- Currency
- Tax
- Categories
- Tags
- Media Library
- Search Service

---

### Phase 3 – ERP Foundation

Build common ERP modules.

- Employee
- Customer
- Supplier
- Product
- Inventory
- Warehouse
- Purchase
- Sales

---

### Phase 4 – Healthcare Platform

Build healthcare modules.

- Patient
- Appointment
- Doctor
- Nutritionist
- Fitness
- Prescription
- Diet Plan
- Laboratory
- Medical Records

---

### Phase 5 – Accounting

- Chart of Accounts
- Voucher
- Journal
- Payment
- Expense
- Budget
- Financial Reports

---

### Phase 6 – CRM

- Lead
- Opportunity
- Pipeline
- Follow-up
- Campaign
- Customer Communication

---

### Phase 7 – Mobile Applications

- Patient App
- Employee App
- Customer App
- Delivery App

---

### Phase 8 – AI Platform

Integrate AI into all existing modules after the business workflows are stable.

---

### Roadmap Rules

- Never start with business modules before the **Core Platform** is complete.
- Every module must be independent and reusable.
- Every module must expose APIs.
- Every module must include tests.
- Every module must include documentation.
- Every module must follow Clean Architecture and DDD.
- Build a **Modular Monolith** first; design every module so it can later be extracted into a Microservice if needed.

---

## Git Workflow

- Write commit messages in the imperative mood (e.g. "Add login form", "Fix null check")
- One logical change per commit
- Do not force-push to `main` or `master`
- Run tests before committing; do not merge if CI fails

---

## Review Checklist

Before marking work as done:

- [ ] Mandatory workflow steps completed (analysis → design → approval → implementation → test → docs)
- [ ] Approval checkpoints respected for architecture, database, and API design
- [ ] All 11 output steps completed for the feature
- [ ] Code runs without errors; CI passes
- [ ] No secrets or debug logs in code
- [ ] DB migration added if schema changed
- [ ] Validation and authorization on all new routes
- [ ] Tests written and passing
- [ ] Module documentation updated (README, API, permission matrix)
