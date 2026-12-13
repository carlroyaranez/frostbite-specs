# Business Requirements

TITLE: Development of a Web and Android College Organization Membership and Fee Management System using Laravel for Student Councils
TEAM: ColdRes

## Requirements

```
# Requirements Determination
## User Requirements
1. The users can sign up, sign in, and sign out securely through the college-approved account method.
2. The app will let administrators manage user accounts and assign roles, with other users limited to their own records or assigned organizations.
3. The app will let council administrators set up the participating college workspace, its organizations and membership periods, officer assignments, and organization recognition and renewal records.
4. The app will let students submit or renew membership applications through web or Android and see their status; assigned officers can review, approve, or reject each application.
5. The users can maintain organization rosters by membership period for their assigned organizations while preserving prior-period records.
6. The app will let council administrators define organization fees and assess them to members, and students can see their own fee assessments.
7. The users can record payments received through approved channels, correct records with an attributable history, and let students view their own recorded payment history.
8. The users can view organization rosters and basic fee collection and reconciliation summaries by organization and period when authorized for that organization.
9. The users can review who made and when sensitive changes to accounts, roles, membership decisions, fee assessments, and payment records when authorized.
---
-1. The system will collect only identity and contact information approved by the college and needed for membership and fee administration.
-2. The system will protect personal and financial records with secure communications, protected credentials and sessions, backend role and organization checks, controlled backups, and college-approved retention and deletion rules; authentication will use a phishing-resistant method when the approved identity service supports it, and reviewable access logs will support security-incident investigation.
-3. The web experience will support council administration and reporting, while Android will support student self-service; core student flows should remain practical on constrained internet connections.
-4. Online payment processing, refunds, waivers, installment plans, and late penalties may be added only after the college approves the applicable policies; the MVP records payments made through existing channels.
-5. Event management, messaging campaigns, attendance, and public organization discovery are deferred until a validated need exists.
-6. Advanced analytics and custom report building are deferred; the MVP provides only roster and basic reconciliation summaries.
-7. Offline synchronization and multi-college tenancy are deferred beyond the initial single-college release.
-8. Android officer workflows and notifications are deferred unless validated as essential to membership decisions.
## Functional Requirements
1. Authentication: The system shall allow the users to sign up using the college-approved account method, sign in, sign out, and access protected functions only after authentication.
2. Account and Role Management: The system shall allow the users to create, update, and deactivate accounts, assign approved roles, and enforce each role's access to records and organization scope for protected operations.
3. Organization Setup: The system shall allow the users to set up the participating college workspace, configure its organizations and membership periods, assign officers, and record organization recognition and renewal details.
4. Membership Applications: The system shall allow the users to submit and renew applications, view application status, review assigned applications, record approval or rejection decisions, and receive clear feedback for incomplete or invalid submissions.
5. Period-Based Rosters: The system shall allow the users to view and maintain rosters for assigned organizations and membership periods without overwriting prior-period membership records.
6. Fee Assessments: The system shall allow the users to define a fee name, amount, organization, and applicable period, assess the fee to eligible members, and let each student view only their own assessments.
7. Payment Records: The system shall allow the users to record a payment's amount, date, and available channel or reference, detect duplicate entries when available reference data permits, preserve traceable corrections, and let students view only their own payment history.
8. Reconciliation Summaries: The system shall allow the users to view organization rosters and basic fee collection summaries filtered by organization and period and compare recorded payments with assessments.
9. Sensitive Change History: The system shall allow the users to review attributable records of account and role changes, membership decisions, fee assessments, and payment additions or corrections, including who acted and when.
```
