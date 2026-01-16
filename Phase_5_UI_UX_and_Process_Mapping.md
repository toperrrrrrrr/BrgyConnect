# Phase 5: UI/UX & Process Mapping

**Goal:** Match real barangay workflows by defining user flow and screen requirements for core MVP features.

## 1. Process Flow Diagram (Example: Certificate Issuance)

This section maps the current manual process to the new digital equivalent, highlighting the efficiency gains.

| Step | Current Manual Process | Digital Equivalent in BMS | Time/Efficiency Gain |
|------|----------------------|--------------------------|---------------------|
| 1. Request/Data | Citizen/Staff fills out a physical request form. Staff manually looks up resident record in logbooks/folders. | Staff searches for resident in Resident Registry. Creates a new certificate request from the resident's profile screen. | Eliminates manual lookup and paper forms. Ensures data consistency. |
| 2. Preparation | Staff manually types the certificate content into a pre-printed form or word document, gets a dry seal. | Staff (Role: Staff) selects the certificate type and prepares the content based on a digital template. The system automatically populates resident data. Status changes to `Draft`. | Saves time on data entry and formatting. Reduces errors. |
| 3. Approval | Staff routes the paper document to the Barangay Secretary for review, then to the Barangay Captain for final signature. | Staff submits the request. System sends a digital notification/task to the Barangay Secretary (Role: Secretary). Secretary reviews and submits for Captain approval. | Eliminates physical document routing. Provides a clear audit trail. |
| 4. Final Signatory | Barangay Captain reviews the paper and signs/affixes official seal. | Barangay Captain (Role: Captain) reviews the digital request and clicks Approve. Status changes to `Approved`. The Captain's digital signature is applied to the printable template. | Instantaneous approval. Clear accountability. |
| 5. Release | Staff releases the signed paper certificate and logs the issuance in a logbook. | Staff prints the final, approved certificate from the system. System automatically records the issuance details (date, type, status, approving officer) in the issuance history. | Digital record keeping. Certificates are instantly printable on demand. |

## 2. Wireframes / Screen List

This is the initial list of required screens and low-fidelity wireframe content, categorized by module.

| Module | Screen Title | Key Elements & Required User Interaction | Roles |
|--------|--------------|------------------------------------------|-------|
| Authentication | Login Screen | Username/Email, Password fields. Forgot Password link (Admin-only reset). | All Roles |
| Resident Management | Resident Registry (List View) | Search bar (by Name, Address, Status). Filter options. `+ New Resident` button. Paginated table of residents. | Admin, Secretary |
| Resident Management | Resident Profile (Detail) | Full demographic data, Household Head link, Certificate History tab, Blotter History tab. `Edit` and `Create Certificate` actions. | Admin, Secretary |
| Certificate Management | New Certificate Request Form | Resident lookup/pre-populated data. Dropdown for Certificate Type (e.g., Residency, Indigency). Text area for purpose/remarks. `Save Draft`, `Submit for Approval`. | Secretary, Staff |
| Certificate Management | Approval Queue (Captain/Secretary) | List of certificates with `Draft` status. `View Details` and `Approve / Reject` buttons. | Captain, Secretary |
| Blotter Management | Blotter Dashboard/Log | Incident list. Search/Filter by Status (Open, Resolved, Archived). `+ New Incident` button. | Captain, Secretary |
| Blotter Management | New Incident Form | Date/Time of Incident, Reporting Party details, Detailed Description, Incident Status dropdown. | Captain, Secretary |
| Reporting | Reports Dashboard | Links to specific reports: Population Summary, Certificate Issuance Log, Blotter High-Level Summary. Export to PDF action. | Admin, Captain |
| Admin/System | User Management (Admin Only) | List of Users. Create/Edit User (Role assignment, password reset). | Admin |

## Deliverables

- Process flow diagrams
- Wireframes / screen list
