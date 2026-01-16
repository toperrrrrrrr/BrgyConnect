# Phase 7: Deployment & Training

**Goal:** Ensure real-world usability by successfully deploying the Minimum Viable Product (MVP) and enabling Barangay officials and staff to operate the system effectively.

## Steps

### 1. Prepare Production Environment

- Provision the chosen hosting environment (VPS or managed container service).
- Set up the production database (PostgreSQL instance) and ensure it is on a private network.
- Configure the deployment pipeline (Docker/CI/CD) to deploy the finalized Sprint 5 code.
- Set up HTTPS/SSL using services like Let's Encrypt.
- Implement the daily automated backup process for the database and file storage.
- Final security hardening and penetration testing on the live environment.

### 2. Data Seeding or Migration (If Any)

- Create and configure initial user accounts for the System Admin, Barangay Captain, Secretary, and Staff.
- Migrate essential existing paper-based data (e.g., initial Resident Master List) to the digital system. If large, this will be handled by the barangay staff during the training period as part of their initial tasks.
- Upload all necessary digital certificate templates into the system's configuration.

### 3. User Training Session

- Conduct role-specific training sessions for all users (Admin, Captain, Secretary, Staff).
- **Training Focus:**
  - Secretary/Staff: Daily workflows (Resident CRUD, Certificate Request, Blotter Entry, Report Generation).
  - Captain: Approval workflows (Certificates, Blotter Oversight).
  - Admin: User account management and system configuration.
- Confirm all users can successfully perform their `MUST HAVE` functions.

### 4. Go-Live Support Period

- Designate a two-week period post-deployment for high-priority, on-site, or remote support.
- Collect initial feedback and address critical usability or bug issues immediately.
- Monitor system performance and stability under real-world load.

## Deliverables

### Deployment Checklist
- Production Environment Provisioned and Secured
- HTTPS/SSL Active
- Daily Backups Configured
- Initial Admin/User Accounts Created
- Certificate Templates Uploaded

### Training Materials
- Step-by-step User Manuals (per role)
- Quick Reference Guides for key workflows (e.g., "How to Approve a Certificate")
- Support Contact Information and Ticketing Process

### Go-Live Sign-Off
Formal agreement from the Barangay Captain and Secretary confirming system usability and readiness for full operations.
