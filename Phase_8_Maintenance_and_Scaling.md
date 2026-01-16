# Phase 8: Maintenance & Scaling

**Goal:** Long-term sustainability and strategic planning for the system's growth beyond the initial MVP deployment.

## 1. Maintenance Plan (Post Go-Live)

### Technical Support:
- **Level 1 (Barangay Staff):** Simple issues (e.g., password resets, basic user errors) handled by the System Admin role within the barangay.
- **Level 2 (External Vendor/Developer):** Bug fixes, security patch application, infrastructure issues (hosting/database). Defined as a retainer or time-and-materials contract.

### System Updates:
- **Regular Security Patching:** Apply updates to the operating system, database, and backend/frontend frameworks (e.g., Python, PostgreSQL, React/Vue) every quarter.
- **Minor Enhancements:** Allocate a small, recurring budget/time-slot for quality-of-life improvements based on Go-Live feedback (Phase 7).

### Data Management:
- **Backup & Recovery:** Ensure the daily automated backup process remains functional and conduct a drill recovery at least twice a year.
- **Data Retention Policy:** Establish and enforce a policy aligned with RA 10173 on how long blotter and resident data must be stored.

## 2. Support & Documentation

- **Primary Support Channel:** Designated email address or chat group for Level 2 support requests.
- **Documentation Repository:** Maintain an up-to-date repository (e.g., internal Wiki or cloud folder) for all technical documentation, code comments, and the user manuals created in Phase 7.
- **Feedback Loop:** Establish a formal channel for the Barangay Captain and Secretary to submit feature requests and long-term feedback.

## 3. Phase 2 Roadmap (Scaling & New Features)

Based on the Explicitly Out of Scope (MVP Exclusions) and COULD HAVE features, the Phase 2 roadmap will focus on expanding utility and reach.

- **Citizen Access (High Priority):** Implement the Citizen self-service portal (currently `WON'T HAVE`) for resident-initiated requests, status tracking, and announcements.
- **Communications (High Priority):** Integrate SMS or email notification services to notify residents about announcements and certificate status changes (currently `WON'T HAVE`).
- **Data Enrichment (Medium Priority):** Implement Photo upload for residents and explore basic GIS mapping/household geolocation to improve data accuracy and visual tools.
- **Operational Expansion (Future):** Scope out the technical requirements for Multi-barangay or city-wide deployment using the existing `tenant_id` database design from Phase 3.

## Deliverables

- Maintenance plan
- Phase 2 roadmap
