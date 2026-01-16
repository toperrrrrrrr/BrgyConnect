# Phase 3: System Design & Architecture

**Goal:** Define a clear, implementable system design that developers can build directly, while remaining cost‑efficient and scalable for barangay use.

## 1. Architecture Overview

### Chosen Architecture: Modular Monolith (Web-Based)

**Rationale:**
- Lower cost and simpler deployment for barangays
- Easier maintenance compared to microservices
- Clear module boundaries allow future refactoring

### High-Level Components:
- Web Client (Browser)
- Application Server
- Relational Database
- File Storage (for documents)

## 2. Core System Modules

### Authentication & Authorization Module
- User login & logout
- Role-based access control (RBAC)
- Session management

### Resident Management Module
- Resident CRUD operations
- Household grouping
- Demographic data handling

### Certificate Management Module
- Certificate request creation
- Approval workflow
- Printable certificate generation
- Issuance history

### Blotter Management Module
- Incident logging
- Status tracking
- Restricted access enforcement
- Audit trail

### Reporting Module
- Population reports
- Certificate issuance reports
- Blotter summaries

### Audit & Logging Module
- Track sensitive actions
- Immutable logs

## 3. Database Design (Logical Schema)

### users
- id (PK)
- username
- password_hash
- role
- is_active
- created_at

### residents
- id (PK)
- first_name
- last_name
- birth_date
- sex
- civil_status
- address
- household_id (FK)
- created_at

### households
- id (PK)
- household_head
- address

### certificates
- id (PK)
- resident_id (FK)
- certificate_type
- status (draft, approved, released)
- issued_by
- approved_by
- issued_at

### blotters
- id (PK)
- incident_date
- description
- status
- created_by
- updated_at

### audit_logs
- id (PK)
- user_id
- action
- entity
- entity_id
- timestamp

## 4. Access Control Model

| Role | Residents | Certificates | Blotter | Reports |
|------|-----------|--------------|---------|---------|
| Admin | Full | Full | None | Full |
| Captain | View | Approve | Full | View |
| Secretary | Full | Create/Full | Full | Full |
| Staff | Create/View | Prepare | None | View |

## 5. Deployment Model

- Single application server
- Single database instance
- HTTPS enforced
- Daily automated backups

## 6. Scalability & Future Considerations

- Modules can be extracted later if scaling is required
- Database designed to support multi-barangay via tenant_id (future)
