# Phase 2: Requirements Definition (MoSCoW)

**Goal:** Translate the locked scope into clear, testable, and buildable requirements using MoSCoW prioritization.

---

## 1. User Roles & Responsibilities

### 1.1. System Admin
**Primary Responsibilities:**
- Technical administration and system configuration
- User account creation, modification, and deactivation
- Password reset and account recovery
- System monitoring and maintenance
- Certificate template configuration
- Access to all modules except Blotter (for security)

**Typical Tasks:**
- Create user accounts for new staff members
- Reset forgotten passwords
- Configure certificate templates
- Monitor system health and performance
- Generate system reports

### 1.2. Barangay Captain
**Primary Responsibilities:**
- Final approval authority for certificates
- Oversight of all barangay operations
- Full access to Blotter Management
- Strategic decision-making and reporting

**Typical Tasks:**
- Review and approve/reject certificate requests
- View blotter incidents and status
- Review high-level reports (population, certificates)
- Monitor system usage and compliance

### 1.3. Barangay Secretary
**Primary Responsibilities:**
- Daily operations management
- Full access to Resident Management
- Certificate creation and approval workflow (first level)
- Full access to Blotter Management
- Report generation

**Typical Tasks:**
- Create and update resident records
- Create certificate requests
- Review and approve certificates (before Captain)
- Log and manage blotter incidents
- Generate and export reports

### 1.4. Barangay Staff
**Primary Responsibilities:**
- Data entry and record management
- Certificate preparation (draft creation)
- Resident record viewing and basic updates
- Report viewing (read-only)

**Typical Tasks:**
- Enter new resident information
- Create draft certificate requests
- Search and view resident records
- View reports (no export capability)

---

## 2. User Role Matrix (Permission Matrix)

| Module/Feature | System Admin | Barangay Captain | Barangay Secretary | Barangay Staff |
|----------------|--------------|------------------|-------------------|----------------|
| **Authentication** |
| Login/Logout | ✅ | ✅ | ✅ | ✅ |
| **User Management** |
| Create Users | ✅ | ❌ | ❌ | ❌ |
| Edit Users | ✅ | ❌ | ❌ | ❌ |
| Deactivate Users | ✅ | ❌ | ❌ | ❌ |
| Reset Passwords | ✅ | ❌ | ❌ | ❌ |
| **Resident Management** |
| Create Residents | ✅ | ❌ | ✅ | ✅ |
| View Residents | ✅ | ✅ | ✅ | ✅ |
| Update Residents | ✅ | ❌ | ✅ | ✅ (Limited) |
| Delete/Archive Residents | ✅ | ❌ | ✅ | ❌ |
| Search/Filter Residents | ✅ | ✅ | ✅ | ✅ |
| **Household Management** |
| Create Households | ✅ | ❌ | ✅ | ✅ |
| View Households | ✅ | ✅ | ✅ | ✅ |
| Update Households | ✅ | ❌ | ✅ | ❌ |
| **Certificate Management** |
| Create Certificate Request | ✅ | ❌ | ✅ | ✅ |
| View Certificates | ✅ | ✅ | ✅ | ✅ |
| Edit Draft Certificates | ✅ | ❌ | ✅ | ✅ (Own only) |
| Approve Certificates (Secretary) | ✅ | ❌ | ✅ | ❌ |
| Approve Certificates (Captain) | ✅ | ✅ | ❌ | ❌ |
| Reject Certificates | ✅ | ✅ | ✅ | ❌ |
| Print Certificates | ✅ | ✅ | ✅ | ✅ |
| View Certificate History | ✅ | ✅ | ✅ | ✅ |
| **Blotter Management** |
| Create Blotter Entry | ❌ | ✅ | ✅ | ❌ |
| View Blotter Entries | ❌ | ✅ | ✅ | ❌ |
| Update Blotter Entries | ❌ | ✅ | ✅ | ❌ |
| Change Blotter Status | ❌ | ✅ | ✅ | ❌ |
| View Blotter History/Versions | ❌ | ✅ | ✅ | ❌ |
| **Reports** |
| View Population Report | ✅ | ✅ | ✅ | ✅ |
| View Certificate Report | ✅ | ✅ | ✅ | ✅ |
| View Blotter Summary | ✅ | ✅ | ✅ | ❌ |
| Export Reports to PDF | ✅ | ✅ | ✅ | ❌ |
| Export Reports to Excel | ✅ | ❌ | ✅ | ❌ |
| **System Configuration** |
| Configure Certificate Templates | ✅ | ❌ | ❌ | ❌ |
| View Audit Logs | ✅ | ✅ (Own actions) | ✅ (Own actions) | ❌ |
| System Settings | ✅ | ❌ | ❌ | ❌ |

**Legend:**
- ✅ = Full Access
- ❌ = No Access
- ✅ (Limited) = Restricted Access (specified in notes)

---

## 3. Functional Requirements (MoSCoW)

### 3.1. MUST HAVE (Critical for MVP)

#### REQ-001: Secure Authentication
**Description:** System must provide secure user authentication.

**Requirements:**
- Username and password login
- Password must be hashed (bcrypt/argon2)
- Session management with secure tokens (JWT)
- Session timeout after 30 minutes of inactivity
- Password requirements: minimum 8 characters, at least one letter and one number
- Failed login attempt tracking (lock after 5 failed attempts for 15 minutes)

**Acceptance Criteria:**
- User can log in with valid credentials
- User cannot log in with invalid credentials
- Session expires after inactivity period
- Password is stored as hash, never in plain text
- Account locks after 5 failed login attempts

#### REQ-002: Role-Based Access Control (RBAC)
**Description:** System must enforce role-based permissions for all modules.

**Requirements:**
- Four distinct roles: Admin, Captain, Secretary, Staff
- Permissions enforced at API and UI level
- Unauthorized access attempts are logged
- Users can only access features allowed by their role

**Acceptance Criteria:**
- Each role sees only allowed menu items/screens
- API returns 403 Forbidden for unauthorized actions
- Permission violations are logged in audit trail
- Role changes take effect immediately (no logout required)

#### REQ-003: Resident Management - CRUD Operations
**Description:** System must support creating, viewing, and updating resident records.

**Requirements:**
- Create new resident with required fields: first_name, last_name, birth_date, sex, civil_status, address
- View resident list with pagination (20 records per page)
- View individual resident details
- Update resident information (by authorized roles)
- Search residents by name, address, or status
- Filter residents by sex, civil_status, or household

**Acceptance Criteria:**
- Staff/Secretary can create new resident records
- All users (except Staff for updates) can view residents
- Search returns results within 3 seconds for up to 10,000 records
- Resident updates are logged in audit trail
- Required field validation prevents incomplete records

#### REQ-004: Household Grouping
**Description:** System must support grouping residents into households.

**Requirements:**
- Create household with household head designation
- Assign residents to households via household_id foreign key
- View all residents in a household
- Update household information (address, head)
- One resident can be designated as household head per household

**Acceptance Criteria:**
- Secretary/Staff can create households
- Residents can be assigned to existing households
- Household view shows all members
- Household head is clearly identified
- Household updates are logged

#### REQ-005: Certificate Issuance - Create & Print
**Description:** System must support creating and printing barangay certificates.

**Requirements:**
- Create certificate request for: Barangay Clearance, Certificate of Residency, Certificate of Indigency, Business Clearance
- Auto-populate resident data from resident record
- Certificate status: draft, pending_approval, approved, rejected, released
- Print certificate as PDF with official format
- Certificate includes: resident details, certificate type, purpose, date issued, signatures

**Acceptance Criteria:**
- Staff/Secretary can create certificate requests
- Resident data auto-populates from selected resident
- Certificate can be saved as draft
- Approved certificates can be printed as PDF
- PDF format matches official barangay certificate template

#### REQ-006: Certificate Approval Workflow
**Description:** System must support two-level approval workflow for certificates.

**Requirements:**
- Draft certificates submitted by Staff/Secretary
- First approval: Secretary reviews and approves/rejects
- Second approval: Captain reviews and approves/rejects (final)
- Approval queue shows pending certificates
- Rejection requires reason/comment
- Approved certificates can be printed and released

**Acceptance Criteria:**
- Secretary sees certificates pending first approval
- Captain sees certificates pending final approval
- Approval workflow: Draft → Pending Secretary → Pending Captain → Approved
- Rejected certificates show rejection reason
- All approval actions are logged with timestamp and user

#### REQ-007: Blotter Incident Recording
**Description:** System must support recording and tracking blotter incidents.

**Requirements:**
- Create blotter entry with: incident_date, incident_time, reporting_party, description, status
- Status values: open, under_investigation, resolved, archived
- View list of all blotter entries (Captain/Secretary only)
- Update blotter entry status and details
- Search/filter blotter by date range, status, or reporting party

**Acceptance Criteria:**
- Captain/Secretary can create blotter entries
- Blotter entries are only visible to Captain/Secretary
- Status can be updated through workflow
- Search returns results within 3 seconds
- All blotter actions are logged

#### REQ-008: Audit Logging for Sensitive Actions
**Description:** System must log all sensitive actions immutably.

**Requirements:**
- Log all create/update/delete operations on: residents, certificates, blotters
- Log all approval/rejection actions
- Log all login/logout events
- Log all permission violations
- Audit log includes: user_id, action, entity_type, entity_id, timestamp, IP address
- Audit log is read-only (cannot be modified or deleted)
- Show edit history/versions for blotters

**Acceptance Criteria:**
- Every sensitive action creates an audit log entry
- Audit log cannot be modified by any user
- Audit log shows complete history of changes
- Blotter edit history shows all versions
- Audit log searchable by user, date, or entity

#### REQ-009: Basic Reports Generation
**Description:** System must generate basic reports for population and certificates.

**Requirements:**
- Population Summary Report: total residents, by sex, by civil status, by age group
- Certificate Issuance Report: certificates by type, by month, by status
- Reports show data for selected date range
- Reports display in readable format (table/list)

**Acceptance Criteria:**
- Reports generate within 5 seconds
- Population report shows accurate counts
- Certificate report shows all certificates in date range
- Reports can be viewed on screen
- Data is accurate and matches source records

### 3.2. SHOULD HAVE (Important but Not Blocking MVP)

#### REQ-010: Advanced Search and Filter
**Description:** Enhanced search and filtering capabilities across modules.

**Requirements:**
- Multi-field search (name + address + status)
- Advanced filters with multiple criteria
- Save frequently used filter combinations
- Search across residents, certificates, and blotters

**Acceptance Criteria:**
- Search works across multiple fields simultaneously
- Filters can be combined (AND/OR logic)
- Search results highlight matching terms
- Performance remains under 3 seconds

#### REQ-011: Configurable Certificate Templates
**Description:** Admin can configure certificate templates.

**Requirements:**
- Admin can edit certificate template format
- Templates support variables (resident name, date, etc.)
- Preview template before saving
- Multiple templates per certificate type (if needed)

**Acceptance Criteria:**
- Admin can modify template layout
- Variables are replaced with actual data
- Template preview shows final output
- Changes are saved and applied immediately

#### REQ-012: Soft Delete / Archive Records
**Description:** Records can be archived instead of permanently deleted.

**Requirements:**
- Soft delete sets is_deleted flag instead of removing record
- Archived records are hidden from normal views
- Admin can restore archived records
- Archive reason is required

**Acceptance Criteria:**
- Deleted records are not visible in normal searches
- Archive action is logged
- Admin can view and restore archived records
- Data integrity is maintained

#### REQ-013: Password Reset by Admin
**Description:** Admin can reset user passwords.

**Requirements:**
- Admin can reset any user's password
- New temporary password is generated
- User must change password on next login
- Password reset action is logged

**Acceptance Criteria:**
- Admin can access password reset function
- Temporary password is secure (random, 12 characters)
- User is forced to change password on login
- Reset action is logged in audit trail

#### REQ-014: Printable Reports in PDF Format
**Description:** Reports can be exported to PDF for printing.

**Requirements:**
- All reports can be exported to PDF
- PDF format is print-ready
- PDF includes report metadata (date generated, user)
- PDF file name includes report type and date

**Acceptance Criteria:**
- PDF export works for all report types
- PDF is properly formatted for printing
- PDF opens correctly in standard PDF viewers
- File size is reasonable (< 5MB for typical reports)

### 3.3. COULD HAVE (Nice to Have, Phase 2 Candidates)

#### REQ-015: Photo Upload for Residents
**Description:** Upload and store resident photos.

**Requirements:**
- Upload photo during resident creation/update
- Photo storage in file system or cloud storage
- Photo display in resident profile
- Photo size limit: 2MB, formats: JPG, PNG

#### REQ-016: Dashboard Summary
**Description:** Homepage dashboard with key metrics and recent activity.

**Requirements:**
- Display counts: total residents, pending certificates, open blotters
- Show recent activity feed
- Quick links to common tasks
- Role-based dashboard content

#### REQ-017: Export Reports to Excel
**Description:** Reports can be exported to Excel format.

**Requirements:**
- Export to .xlsx format
- Preserve formatting and data types
- Multiple sheets for complex reports

#### REQ-018: Basic Activity Notifications (In-App Only)
**Description:** In-app notifications for important events.

**Requirements:**
- Notify Secretary when certificate needs approval
- Notify Captain when certificate pending final approval
- Notification badge on relevant menu items
- Mark notifications as read

### 3.4. WON'T HAVE (Explicitly Excluded from MVP)

- Citizen self-service portal
- SMS or email notification services
- Financial or treasury modules
- Payroll or honorarium computation
- Mobile application (native or PWA)
- Multi-barangay or city-wide deployment
- Offline-first or no-internet operation
- National ID / PhilSys integration
- GIS mapping or household geolocation
- Full document management system
- Advanced analytics or business intelligence

---

## 4. Non-Functional Requirements

### 4.1. Security Requirements

#### SEC-001: Data Privacy Compliance (RA 10173)
**Requirements:**
- All personal data must be encrypted at rest (AES-256)
- All data transmission must use HTTPS (TLS 1.2+)
- Access controls must prevent unauthorized data access
- Data retention policy must be defined and enforced
- Users must be able to request data access/deletion (GDPR-like)
- Data breach notification procedures must be documented

**Acceptance Criteria:**
- Database encryption is enabled
- All API calls use HTTPS
- Unauthorized access attempts are blocked and logged
- Data retention policy is implemented
- Audit trail shows all data access

#### SEC-002: Authentication Security
**Requirements:**
- Passwords must be hashed using bcrypt (cost factor 12) or argon2
- Session tokens must be JWT with expiration
- CSRF protection must be implemented
- XSS protection must be implemented
- SQL injection prevention (parameterized queries)

**Acceptance Criteria:**
- Password hashes are not reversible
- Sessions expire after inactivity
- CSRF tokens are validated on state-changing operations
- User input is sanitized
- Database queries use parameterized statements

#### SEC-003: Access Control Security
**Requirements:**
- Role-based permissions enforced at API level
- Principle of least privilege applied
- Failed authorization attempts are logged
- Sensitive operations require re-authentication

**Acceptance Criteria:**
- API validates permissions before processing requests
- Users cannot access features outside their role
- Permission violations are logged
- Critical operations (e.g., user deletion) require password confirmation

### 4.2. Performance Requirements

#### PERF-001: Response Time
**Requirements:**
- Page load time: < 2 seconds for typical pages
- Search results: < 3 seconds for up to 10,000 records
- Report generation: < 5 seconds for standard reports
- Certificate PDF generation: < 2 seconds

**Acceptance Criteria:**
- 95% of page loads complete within 2 seconds
- Search queries return results within 3 seconds
- Reports generate within performance targets
- System remains responsive under normal load (10 concurrent users)

#### PERF-002: Scalability
**Requirements:**
- System must support 5-10 concurrent users
- Database must handle 10,000+ resident records
- System must handle 100+ certificates per month
- File storage must support certificate PDFs (estimate: 50MB/month)

**Acceptance Criteria:**
- System performs well with maximum expected users
- Database queries remain fast as data grows
- File storage has adequate capacity
- No performance degradation under expected load

### 4.3. Availability Requirements

#### AVAIL-001: System Uptime
**Requirements:**
- System must be available 99% during barangay operating hours (8 AM - 5 PM, Monday-Friday)
- Planned maintenance windows: weekends or after hours
- Unplanned downtime: < 4 hours per month
- Backup and recovery: RTO (Recovery Time Objective) < 4 hours, RPO (Recovery Point Objective) < 24 hours

**Acceptance Criteria:**
- System uptime monitoring is in place
- Maintenance windows are scheduled and communicated
- Backup procedures are tested quarterly
- Recovery procedures are documented and tested

### 4.4. Usability Requirements

#### USE-001: User Interface
**Requirements:**
- Interface must be intuitive for users with basic computer literacy
- Navigation must be clear and consistent
- Forms must have clear labels and validation messages
- System must work on modern browsers (Chrome, Firefox, Edge - last 2 versions)
- Mobile-responsive design (though mobile app is out of scope, web should work on tablets)

**Acceptance Criteria:**
- New users can complete basic tasks with minimal training
- Navigation is consistent across all pages
- Error messages are clear and actionable
- System works on specified browsers
- Interface is usable on tablet-sized screens

#### USE-002: Accessibility
**Requirements:**
- Basic keyboard navigation support
- Sufficient color contrast (WCAG AA minimum)
- Text is readable (minimum 12px font size)

**Acceptance Criteria:**
- Users can navigate using keyboard
- Color contrast meets WCAG AA standards
- Text is legible for users with normal vision

### 4.5. Data Requirements

#### DATA-001: Data Integrity
**Requirements:**
- Database must enforce referential integrity (foreign keys)
- Required fields must be validated
- Data types must be enforced (dates, numbers, etc.)
- Duplicate prevention where applicable (e.g., unique username)

**Acceptance Criteria:**
- Orphaned records cannot be created
- Invalid data is rejected with clear error messages
- Data types are validated before storage
- Unique constraints prevent duplicates

#### DATA-002: Data Backup
**Requirements:**
- Daily automated database backups
- Backups retained for 30 days
- Backup restoration tested quarterly
- Backup files encrypted and stored securely

**Acceptance Criteria:**
- Backups run automatically daily
- Backup files are accessible and restorable
- Restoration procedure is documented and tested
- Backup storage is secure

### 4.6. Audit & Logging Requirements

#### AUDIT-001: Audit Trail
**Requirements:**
- All sensitive actions must be logged
- Audit logs must be immutable (append-only)
- Audit logs must include: user, action, entity, timestamp, IP address
- Audit logs must be searchable and filterable
- Audit log retention: minimum 7 years (RA 10173 compliance)

**Acceptance Criteria:**
- Every sensitive action creates an audit entry
- Audit logs cannot be modified or deleted
- Audit logs contain all required information
- Audit logs can be searched by date, user, or entity
- Audit logs are retained per retention policy

---

## 5. Business Rules

### BR-001: Certificate Approval Workflow
- Certificates must go through two-level approval: Secretary → Captain
- Only Secretary and Captain can approve certificates
- Staff can create draft certificates but cannot approve
- Rejected certificates can be edited and resubmitted
- Once approved, certificates cannot be edited (only printed)

### BR-002: Blotter Access
- Only Barangay Captain and Secretary can access Blotter Management
- System Admin and Staff have no access to Blotter
- Blotter entries can be edited, but all edits are logged with version history
- Blotter status can only be changed by authorized users (Captain/Secretary)

### BR-003: Resident Data Management
- Residents must be assigned to a household (can be single-person household)
- Household head must be a resident in the system
- Resident records can be updated by Secretary and Staff (Staff: limited fields)
- Resident records cannot be permanently deleted (soft delete/archive only)

### BR-004: User Account Management
- Only System Admin can create, modify, or deactivate user accounts
- User roles cannot be changed by the user themselves
- Deactivated users cannot log in but their historical actions remain in audit logs
- Password reset by Admin generates temporary password that must be changed on first login

### BR-005: Data Privacy (RA 10173)
- Personal data can only be accessed by authorized users
- Data access must be logged
- Data retention must follow defined policy
- Users have right to request data access (to be implemented in future phase)

---

## 6. Data Requirements

### 6.1. Required Data Fields

#### Resident Record
- **Required:** first_name, last_name, birth_date, sex, civil_status, address, household_id
- **Optional:** middle_name, contact_number, email, occupation, educational_attainment
- **System:** id (PK), created_at, updated_at, created_by, is_active

#### Household Record
- **Required:** household_head (resident_id), address
- **Optional:** contact_number, household_income_range
- **System:** id (PK), created_at, updated_at

#### Certificate Record
- **Required:** resident_id, certificate_type, status, purpose
- **Optional:** remarks, rejection_reason
- **System:** id (PK), created_at, updated_at, created_by, approved_by_secretary, approved_by_captain, issued_at

#### Blotter Record
- **Required:** incident_date, incident_time, description, status, reporting_party
- **Optional:** location, involved_parties, resolution_notes
- **System:** id (PK), created_at, updated_at, created_by

### 6.2. Data Validation Rules

- **Names:** Minimum 2 characters, maximum 100 characters, letters and spaces only
- **Dates:** Must be valid dates, birth_date cannot be in the future
- **Sex:** Must be one of: Male, Female, Other
- **Civil Status:** Must be one of: Single, Married, Widowed, Divorced, Separated
- **Certificate Type:** Must be one of: Barangay Clearance, Certificate of Residency, Certificate of Indigency, Business Clearance
- **Status Values:** 
  - Certificate: draft, pending_secretary, pending_captain, approved, rejected, released
  - Blotter: open, under_investigation, resolved, archived

---

## 7. Interface Requirements

### 7.1. User Interface Requirements
- Modern, clean design suitable for government office environment
- Consistent color scheme and branding
- Responsive layout (works on desktop and tablet)
- Clear navigation menu with role-based visibility
- Breadcrumb navigation for deep pages
- Loading indicators for long operations
- Success/error messages clearly displayed

### 7.2. API Requirements
- RESTful API design
- JSON request/response format
- Standard HTTP status codes (200, 201, 400, 401, 403, 404, 500)
- API versioning (v1)
- Rate limiting to prevent abuse
- API documentation (Swagger/OpenAPI)

### 7.3. Integration Requirements (Future)
- Export functionality for reports (PDF, Excel)
- Print functionality for certificates
- No external system integrations in MVP (all self-contained)

---

## 8. User Stories & Use Cases

### 8.1. User Stories (As a... I want to... So that...)

#### Authentication & User Management
- **US-001:** As a **System Admin**, I want to create user accounts for new staff members, so that they can access the system with appropriate permissions.
- **US-002:** As a **System Admin**, I want to reset user passwords, so that users who forgot their passwords can regain access.
- **US-003:** As a **user**, I want to log in with my username and password, so that I can access the system securely.
- **US-004:** As a **user**, I want my session to timeout after inactivity, so that my account remains secure if I forget to log out.

#### Resident Management
- **US-005:** As a **Barangay Secretary**, I want to create new resident records, so that I can maintain an accurate database of barangay residents.
- **US-006:** As a **Barangay Staff**, I want to search for residents by name or address, so that I can quickly find resident information.
- **US-007:** As a **Barangay Secretary**, I want to update resident information, so that records remain current and accurate.
- **US-008:** As a **user**, I want to view all residents in a household, so that I can see family relationships.

#### Certificate Management
- **US-009:** As a **Barangay Staff**, I want to create a certificate request from a resident's profile, so that I can prepare certificates efficiently.
- **US-010:** As a **Barangay Secretary**, I want to review and approve certificate requests, so that certificates are validated before final approval.
- **US-011:** As a **Barangay Captain**, I want to see certificates pending my approval, so that I can provide final authorization.
- **US-012:** As a **Barangay Staff**, I want to print approved certificates as PDF, so that I can provide them to residents.

#### Blotter Management
- **US-013:** As a **Barangay Secretary**, I want to record blotter incidents, so that incidents are properly documented.
- **US-014:** As a **Barangay Captain**, I want to view all blotter entries and their status, so that I can monitor incidents.
- **US-015:** As a **Barangay Secretary**, I want to update blotter status, so that incident resolution is tracked.

#### Reports
- **US-016:** As a **Barangay Captain**, I want to view population summary reports, so that I can understand barangay demographics.
- **US-017:** As a **Barangay Secretary**, I want to generate certificate issuance reports, so that I can track certificate volume and types.
- **US-018:** As a **Barangay Secretary**, I want to export reports to PDF, so that I can share reports with stakeholders.

### 8.2. Key Use Cases

#### UC-001: Create and Issue Certificate
**Actors:** Barangay Staff, Barangay Secretary, Barangay Captain

**Preconditions:**
- User is logged in
- Resident record exists in system

**Main Flow:**
1. Staff searches for resident
2. Staff selects resident and creates certificate request
3. System auto-populates resident data
4. Staff fills in certificate details and saves as draft
5. Staff submits certificate for approval
6. Secretary reviews certificate in approval queue
7. Secretary approves or rejects certificate
8. If approved, Captain reviews certificate
9. Captain approves or rejects certificate
10. If approved, Staff prints certificate as PDF
11. System records certificate issuance in history

**Alternative Flows:**
- 7a. Secretary rejects: Certificate returns to draft with rejection reason
- 9a. Captain rejects: Certificate returns to draft with rejection reason

**Postconditions:**
- Certificate is issued and recorded in system
- Certificate PDF is available for printing

#### UC-002: Record Blotter Incident
**Actors:** Barangay Secretary, Barangay Captain

**Preconditions:**
- User is logged in
- User has Blotter access (Captain or Secretary)

**Main Flow:**
1. Secretary navigates to Blotter Management
2. Secretary clicks "New Incident"
3. Secretary enters incident details (date, time, description, reporting party)
4. Secretary sets initial status (open)
5. Secretary saves blotter entry
6. System logs creation in audit trail
7. Secretary can update status as investigation progresses
8. System maintains version history of all edits

**Postconditions:**
- Blotter incident is recorded
- Audit trail is created
- Incident is visible to authorized users

#### UC-003: Search and View Resident
**Actors:** Any authenticated user

**Preconditions:**
- User is logged in

**Main Flow:**
1. User navigates to Resident Registry
2. User enters search criteria (name, address, etc.)
3. System displays matching residents
4. User selects a resident
5. System displays resident profile with:
   - Demographic information
   - Household information
   - Certificate history
   - Blotter history (if authorized)

**Postconditions:**
- User has viewed resident information
- Access is logged in audit trail

---

## 9. Requirement Dependencies & Traceability

### 9.1. Requirement Dependencies

**Critical Path Dependencies:**
- **REQ-001 (Authentication)** → Required for all other requirements
- **REQ-002 (RBAC)** → Required for all module access
- **REQ-003 (Resident Management)** → Required for REQ-005 (Certificates)
- **REQ-005 (Certificates)** → Required for REQ-006 (Approval Workflow)
- **REQ-003, REQ-005, REQ-007** → Required for REQ-009 (Reports)

**Module Dependencies:**
- **Resident Module** → Independent (depends only on Auth/RBAC)
- **Certificate Module** → Depends on Resident Module
- **Blotter Module** → Independent (depends only on Auth/RBAC)
- **Reports Module** → Depends on Resident, Certificate, and Blotter Modules

### 9.2. Requirement Traceability Matrix

| Requirement ID | Phase 1 Scope Reference | Phase 3 Design Reference | Phase 6 Sprint | Test Case ID |
|---------------|------------------------|-------------------------|----------------|--------------|
| REQ-001 | Section 1.5 (RBAC) | Auth Module | Sprint 1 | TC-AUTH-001 |
| REQ-002 | Section 1.5 (RBAC) | Auth Module | Sprint 1 | TC-AUTH-002 |
| REQ-003 | Section 1.1 (Residents) | Resident Module | Sprint 2 | TC-RES-001 |
| REQ-004 | Section 1.1 (Households) | Resident Module | Sprint 2 | TC-RES-002 |
| REQ-005 | Section 1.2 (Certificates) | Certificate Module | Sprint 3 | TC-CERT-001 |
| REQ-006 | Section 1.2 (Approval) | Certificate Module | Sprint 3 | TC-CERT-002 |
| REQ-007 | Section 1.3 (Blotter) | Blotter Module | Sprint 4 | TC-BLOT-001 |
| REQ-008 | Section 1.3 (Audit) | Audit Module | Sprint 4 | TC-AUDIT-001 |
| REQ-009 | Section 1.4 (Reports) | Reports Module | Sprint 5 | TC-REP-001 |

### 9.3. Requirement to Feature Mapping

| MVP Feature (Phase 1) | Requirements |
|----------------------|--------------|
| Resident & Household Registry | REQ-003, REQ-004, REQ-010 |
| Certificate Issuance | REQ-005, REQ-006, REQ-011, REQ-014 |
| Blotter Management | REQ-007, REQ-008 |
| Reports | REQ-009, REQ-014 |
| RBAC | REQ-001, REQ-002 |

---

## 10. Error Handling & Edge Cases

### 10.1. Error Handling Requirements

#### ERR-001: Input Validation Errors
**Requirements:**
- All user input must be validated before processing
- Validation errors must be displayed clearly with specific field and reason
- Invalid data must not be saved to database
- Error messages must be user-friendly (not technical)

**Error Scenarios:**
- Required field is empty
- Invalid data format (e.g., date, email)
- Data exceeds maximum length
- Invalid data type (e.g., text in number field)

**Acceptance Criteria:**
- Error messages appear next to invalid fields
- Error messages explain what is wrong and how to fix it
- Form submission is prevented until errors are fixed
- Error state is visually distinct (red border, icon)

#### ERR-002: Authentication Errors
**Requirements:**
- Failed login attempts must show generic error message (don't reveal if username exists)
- Account lockout message must be clear
- Session timeout must show appropriate message
- Unauthorized access attempts must be logged

**Error Scenarios:**
- Invalid username/password
- Account locked (too many failed attempts)
- Session expired
- Unauthorized access attempt

**Acceptance Criteria:**
- Error messages don't reveal sensitive information
- Users understand what went wrong
- Appropriate actions are suggested (e.g., "Contact admin to unlock account")

#### ERR-003: System Errors
**Requirements:**
- System errors must not expose technical details to users
- Generic error message must be shown: "An error occurred. Please try again or contact support."
- Technical error details must be logged for developers
- Critical errors must trigger alerts to system admin

**Error Scenarios:**
- Database connection failure
- Server error (500)
- Network timeout
- File system error

**Acceptance Criteria:**
- Users see friendly error message
- Technical details are logged
- System admin is notified of critical errors
- System can recover gracefully

#### ERR-004: Data Not Found Errors
**Requirements:**
- 404 errors must show appropriate message
- Deleted records must show "Record not found" message
- Search with no results must show "No records found" message

**Error Scenarios:**
- Resident record not found
- Certificate not found
- Invalid URL/navigation

**Acceptance Criteria:**
- Clear message that record doesn't exist
- Option to go back or search again
- No technical error details exposed

### 10.2. Edge Cases & Boundary Conditions

#### Edge Case-001: Concurrent User Actions
**Scenario:** Two users try to update the same resident record simultaneously
**Requirement:** Last save wins, or implement optimistic locking with conflict notification
**Acceptance:** System handles concurrent updates without data corruption

#### Edge Case-002: Large Data Sets
**Scenario:** System has 15,000+ resident records
**Requirement:** Search and pagination must remain performant
**Acceptance:** Search returns results within 3 seconds, pagination works smoothly

#### Edge Case-003: Certificate Approval Chain
**Scenario:** Secretary approves, then Captain rejects, then Secretary approves again
**Requirement:** Workflow must handle all state transitions correctly
**Acceptance:** Certificate status reflects correct current state, history is complete

#### Edge Case-004: Deleted Household Head
**Scenario:** Household head resident is archived/deleted
**Requirement:** System must handle orphaned households or prevent deletion
**Acceptance:** Either prevent deletion or automatically reassign household head

#### Edge Case-005: Certificate Without Resident
**Scenario:** Resident record is deleted but certificates exist
**Requirement:** Foreign key constraints prevent this, or soft delete maintains relationships
**Acceptance:** Data integrity is maintained, no orphaned certificates

---

## 11. Acceptance Criteria Summary

### 11.1. General Acceptance Criteria

- All MUST HAVE requirements are implemented and tested
- All security requirements are met (RA 10173 compliance)
- Performance requirements are validated under expected load
- User acceptance testing completed with actual barangay staff
- Documentation is complete (user manuals, technical docs, API docs)
- System is deployed and accessible
- Training materials are provided
- All critical bugs are resolved

### 11.2. Requirement-Specific Acceptance Criteria

Each requirement has detailed acceptance criteria listed in Section 3 (Functional Requirements) and Section 4 (Non-Functional Requirements).

### 11.3. Definition of Done (DoD)

A requirement is considered **DONE** when all of the following are met:

1. ✅ **Code Complete:** All functional requirements for the requirement are implemented
2. ✅ **Unit Tests:** Code passes all unit tests (minimum 80% coverage)
3. ✅ **Integration Tests:** Feature works correctly with other system components
4. ✅ **Security:** Security requirements are met (RBAC, encryption, audit logging)
5. ✅ **Performance:** Performance requirements are validated (response times, load handling)
6. ✅ **User Acceptance:** Feature has been tested by actual barangay staff users
7. ✅ **Documentation:** Technical documentation is updated (code comments, API docs)
8. ✅ **Code Review:** Code has been reviewed and approved by peer/lead
9. ✅ **Deployment:** Feature is deployed to staging environment and tested
10. ✅ **Bug Free:** No critical or high-priority bugs remain
11. ✅ **Accessibility:** Basic accessibility requirements are met (keyboard navigation, contrast)
12. ✅ **Error Handling:** Error scenarios are handled gracefully with appropriate messages

### 11.4. Test Scenarios

#### Test Scenario-001: Complete Certificate Workflow
1. Staff creates certificate request
2. Secretary approves
3. Captain approves
4. Staff prints certificate
5. Verify all steps logged in audit trail
6. Verify certificate appears in history

#### Test Scenario-002: Permission Enforcement
1. Staff tries to access Blotter (should be denied)
2. Staff tries to approve certificate (should be denied)
3. Admin tries to access Blotter (should be denied)
4. Verify 403 errors are returned
5. Verify violations are logged

#### Test Scenario-003: Data Integrity
1. Create resident with required fields
2. Create household and assign resident
3. Create certificate for resident
4. Try to delete resident (should be prevented or soft delete)
5. Verify relationships are maintained

---

## 12. Requirement Validation & Review Process

### 12.1. Requirement Validation Checklist

Before a requirement is considered valid and ready for implementation:

- ✅ Requirement is clear and unambiguous
- ✅ Requirement is testable (can be verified)
- ✅ Requirement is feasible (technically and within budget)
- ✅ Requirement aligns with Phase 1 scope
- ✅ Requirement has defined acceptance criteria
- ✅ Requirement has identified dependencies
- ✅ Requirement has estimated effort/complexity
- ✅ Requirement has been reviewed by stakeholders
- ✅ Requirement has been approved

### 12.2. Requirement Review Process

**Review Participants:**
- Project Manager
- Technical Lead
- Barangay Secretary (primary user)
- Barangay Captain (approver)
- QA Lead

**Review Steps:**
1. Requirements document is shared with reviewers
2. Reviewers provide feedback within 1 week
3. Requirements are updated based on feedback
4. Review meeting is held to discuss complex requirements
5. Final approval is obtained from stakeholders
6. Requirements are baselined (locked)

**Review Criteria:**
- Completeness: Are all requirements captured?
- Clarity: Are requirements clear and understandable?
- Consistency: Are requirements consistent with each other?
- Testability: Can requirements be tested?
- Feasibility: Are requirements achievable?

### 12.3. Requirement Change Process

**If a requirement needs to be changed after Phase 2 approval:**

1. **Submit Requirement Change Request**
   - Document what needs to change and why
   - Identify impact on other requirements
   - Estimate effort and timeline impact

2. **Impact Analysis**
   - Review affected requirements
   - Assess impact on design and development
   - Update traceability matrix

3. **Approval**
   - Change must be approved by Project Manager and stakeholders
   - If significant, may require Phase 1 scope change request

4. **Documentation Update**
   - Update requirements document
   - Update traceability matrix
   - Communicate changes to team

**Note:** Requirement changes should be minimized after Phase 2 approval. Major changes may require Phase 1 scope change request.

---

## 13. Data Relationships & Constraints

### 13.1. Entity Relationships

**Resident ↔ Household:**
- Many-to-One relationship (many residents belong to one household)
- Foreign Key: `residents.household_id` → `households.id`
- Constraint: Resident must belong to a household (can be single-person household)

**Resident ↔ Certificate:**
- One-to-Many relationship (one resident can have many certificates)
- Foreign Key: `certificates.resident_id` → `residents.id`
- Constraint: Certificate cannot exist without resident

**User ↔ All Entities:**
- One-to-Many relationships (users create/own records)
- Foreign Keys: `created_by`, `approved_by`, etc. → `users.id`
- Constraint: All actions must be traceable to a user

**Blotter:**
- Independent entity (no direct foreign key relationships)
- Linked to users via `created_by`
- Constraint: Only Captain/Secretary can create/view

### 13.2. Data Integrity Constraints

**Referential Integrity:**
- Cannot delete household if residents still assigned
- Cannot delete resident if certificates exist (soft delete only)
- Cannot create certificate for non-existent resident
- Cannot assign resident to non-existent household

**Business Logic Constraints:**
- One household head per household
- Certificate status transitions must follow workflow
- Blotter status transitions must be valid
- User roles cannot be self-modified

**Data Validation Constraints:**
- Required fields cannot be null
- Data types must match (dates, numbers, text)
- Enumerated values must be from allowed list
- String lengths must be within limits

---

## 14. Requirement Prioritization Within MoSCoW

### 14.1. MUST HAVE Priority Order

**Critical Path (Must be done first):**
1. REQ-001: Authentication (blocks everything)
2. REQ-002: RBAC (required for all modules)
3. REQ-003: Resident Management (required for certificates)
4. REQ-005: Certificate Creation (core feature)
5. REQ-006: Approval Workflow (core feature)
6. REQ-009: Basic Reports (completes MVP)

**Can be done in parallel:**
- REQ-004: Household Grouping (can be done with REQ-003)
- REQ-007: Blotter Management (independent)
- REQ-008: Audit Logging (can be implemented incrementally)

### 14.2. SHOULD HAVE Priority Order

1. REQ-014: PDF Export (high value, low effort)
2. REQ-010: Advanced Search (high value for users)
3. REQ-013: Password Reset (important for operations)
4. REQ-011: Configurable Templates (nice but not blocking)
5. REQ-012: Soft Delete (data safety)

### 14.3. COULD HAVE Priority Order

1. REQ-016: Dashboard (high visibility, moderate effort)
2. REQ-018: Notifications (improves workflow)
3. REQ-017: Excel Export (nice to have)
4. REQ-015: Photo Upload (low priority)

---

## Deliverables Checklist

- ✅ User roles and responsibilities defined (Section 1)
- ✅ User role matrix (permission matrix) completed (Section 2)
- ✅ Functional requirements with MoSCoW prioritization (Section 3)
- ✅ Non-functional requirements with specific metrics (Section 4)
- ✅ Business rules documented (Section 5)
- ✅ Data requirements and validation rules (Section 6)
- ✅ Interface requirements defined (Section 7)
- ✅ User stories and use cases (Section 8)
- ✅ Requirement dependencies and traceability (Section 9)
- ✅ Error handling and edge cases (Section 10)
- ✅ Acceptance criteria and test scenarios (Section 11)
- ✅ Requirement validation and review process (Section 12)
- ✅ Data relationships and constraints (Section 13)
- ✅ Requirement prioritization within MoSCoW (Section 14)

---

## Success Criteria for Phase 2

Phase 2 is considered **COMPLETE** when:

1. ✅ All requirements are documented with clear acceptance criteria
2. ✅ Requirements are traceable to Phase 1 scope
3. ✅ Requirements have been reviewed and approved by stakeholders
4. ✅ User stories and use cases are defined for key workflows
5. ✅ Requirement dependencies are identified
6. ✅ Error handling and edge cases are documented
7. ✅ Requirements are ready for Phase 3 (System Design)

---

**Next Steps:** 
1. Review and validate all requirements with stakeholders
2. Obtain formal approval on requirements document
3. Baseline requirements (lock document)
4. Proceed to Phase 3 (System Design & Architecture) to translate these requirements into technical design specifications

**⚠️ IMPORTANT:** Requirements should be baselined (locked) after approval. Changes require formal change request process as defined in Section 12.3.
