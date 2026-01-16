# Phase 4: Technology & Stack Selection

**Goal:** Select a robust, cost-effective, and well-supported technology stack that aligns with the Modular Monolith architecture and is easy for a single barangay to host and maintain.

## 1. Tech Stack Decision

A combination of widely-used, open-source technologies is recommended to minimize licensing costs and ensure a large talent pool for maintenance.

| Component | Technology | Rationale |
|-----------|------------|-----------|
| Backend Framework | Python (Django or Flask) | Django is highly recommended for its "batteries-included" approach (ORM, Admin Panel, ORM, security features) which speeds up development for the defined scope. Flask is an alternative for a more lightweight micro-framework. |
| Frontend Framework | React / Vue.js | Modern, component-based frameworks for a responsive, web-based UI. They are ideal for creating a rich user experience (e.g., dynamic search/filtering in the Resident Registry) while ensuring clear separation from the backend. |
| Database | PostgreSQL | A powerful, open-source, and highly reliable relational database. It is mature, supports complex queries, and is often the standard choice for enterprise applications, easily handling the future tenant_id for multi-barangay scaling. |
| Authentication/Authorization | OAuth 2.0 / JWT | Standard protocols for secure login and session management, integrating seamlessly with the chosen backend framework's security features to enforce Role-Based Access Control (RBAC). |

## 2. Hosting & Deployment Plan

To meet the constraint of low-to-mid range cloud infrastructure, a containerized deployment on a simplified cloud service is ideal.

- **Hosting Environment:** A Virtual Private Server (VPS) or a comparable managed container service from a major cloud provider (e.g., DigitalOcean, AWS Lightsail, Google Cloud Run) to minimize infrastructure complexity and cost for a single-barangay deployment.
- **Deployment Model:** Docker for containerization to ensure a consistent environment across development and production. Deployment should be managed via a simple CI/CD process (e.g., pushing to a container registry) for daily automated backups and updates.
- **Security:** HTTPS (SSL/TLS) must be enforced using a service like Let's Encrypt, and the database should be on a private network, not exposed directly to the public internet.

## Deliverables

- Tech stack decision
- Hosting plan
