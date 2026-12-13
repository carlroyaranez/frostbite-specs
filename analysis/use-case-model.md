# Use Case Model

TITLE: Development of a Web and Android College Organization Membership and Fee Management System using Laravel for Student Councils
TEAM: ColdRes

## Diagram

```
# Use case diagram
## Use cases
A. Authenticate accounts
B. Manage accounts and roles
    a. Maintain account status
    b. Assign roles and scope
C. Configure college workspace
    c. Configure organizations and periods
    d. Assign officers and record recognition
D. Process membership applications
    e. Submit or renew application
    f. Validate application
    g. Record application decision
    h. Show application error
E. Maintain period rosters
    i. Maintain assigned roster
F. Manage fee assessments
    j. Define and assess fees
    k. View own assessments
G. Record and review payments
    l. Record payment
    m. Check payment reference
    n. Correct payment record
    o. View own payment history
H. Reconcile fees
    p. View scoped reconciliation summary
I. Review sensitive change history
    q. Review authorized change history
## Actors
1. Student/member
2. Organization officer
3. Treasurer
4. Council administrator
5. System administrator
## Generalizations
## Communications
1 -> {A, D, F, G}
2 -> {A, D, E, I}
3 -> {A, G, H, I}
B <- {4, 5}
C <- {4}
D <- {4}
E <- {4}
F <- {4}
H <- {4}
I <- {2, 3, 4, 5}
A <- {4, 5}
## Relationships
A -> a
b <- A
B -> {a, b}
C -> {c, d}
D -> {e, f}
g <- D
h <- D
E -> i
F -> j
k <- F
G -> l
m <- G
n <- G
o <- G
H -> p
I -> q
## Specifications
A:
- pre-condition: The user has access to the college-approved account method.
- post-condition: The account is registered, the user session is started, or the active session is ended.
- exception: If the account or submitted details are invalid, then show an error on the authentication page.
B:
- pre-condition: The system administrator or council administrator is signed in with account-management permission.
- post-condition: Account status, role, and organization scope changes are saved.
- exception: If the administrator attempts an unauthorized change, then show an access error on the account-management page.
C:
- pre-condition: The council administrator is signed in with access to the participating college workspace.
- post-condition: Organization, membership-period, officer, recognition, and renewal records are saved.
- exception: If required workspace details are incomplete, then show validation errors on the workspace-setup page.
D:
- pre-condition: The student or assigned officer is signed in, and the student can access the applicable organization and period.
- post-condition: The application and any officer decision are saved with a current status.
- exception: If an application is incomplete or an officer lacks organization scope, then show a validation or access error on the application page.
E:
- pre-condition: The organization officer or council administrator is signed in with access to the organization and period.
- post-condition: The current-period roster is updated while prior-period records remain available.
- exception: If the user lacks access to the organization or period, then show an access error on the roster page.
F:
- pre-condition: The council administrator is authorized to assess fees, or the student is signed in to view personal assessments.
- post-condition: Fee definitions and assessments are saved, and students can view only their own assessments.
- exception: If the user lacks permission to define, assess, or view a fee, then show an access error on the fee page.
G:
- pre-condition: The treasurer is authorized for the organization, and a payment assessment exists for any payment being recorded.
- post-condition: The payment record and any correction history are saved, and the student can view the recorded payment history.
- exception: If an available payment reference duplicates an existing record, then show a duplicate warning on the payment-entry page.
H:
- pre-condition: The treasurer or authorized council administrator is signed in for the selected organization and period.
- post-condition: The requested roster and fee-reconciliation summary is displayed for the selected scope.
- exception: If the user lacks access to the selected organization or period, then show an access error on the summary page.
I:
- pre-condition: The signed-in user has permission to review the selected change history.
- post-condition: The permitted history of sensitive changes is displayed with the recorded actor and time.
- exception: If the user lacks permission to review the history, then show an access error on the history page.
## Basic flow
A:
1. The user selects sign-up or sign-in and submits information through the college-approved account method. -> The system verifies the account and submitted information.
2. The user completes the requested account action. -> The system registers the account or starts an authenticated session.
3. The signed-in user selects sign-out. -> The system ends the active session.
B:
1. The system administrator or council administrator opens account management. -> The system displays accounts within the administrator's scope.
2. The administrator creates, updates, or deactivates an account and assigns an approved role and organization scope. -> The system validates the requested changes.
3. The administrator submits the changes. -> The system saves the account state and applies its access scope.
C:
1. The council administrator opens the participating college workspace. -> The system displays its organization and period settings.
2. The administrator configures organizations, membership periods, officer assignments, and recognition or renewal details. -> The system validates the entries.
3. The administrator saves the configuration. -> The system stores the workspace records.
D:
1. The student selects an organization and membership period and submits an application or renewal. -> The system validates the required information.
2. The system accepts the valid application. -> The system records its current status and displays confirmation to the student.
3. The assigned officer opens the application and records approval or rejection. -> The system saves the decision and updates the status.
4. The student views the application. -> The system displays its current status.
E:
1. The organization officer or council administrator opens an assigned roster and selects a membership period. -> The system displays the scoped roster.
2. The user adds or updates a membership record. -> The system validates the change.
3. The user saves the roster. -> The system updates the selected period without overwriting earlier periods.
F:
1. The council administrator defines a fee name, amount, organization, and applicable period. -> The system validates the fee definition.
2. The administrator assesses the fee to eligible members. -> The system saves the assessments.
3. The student opens the fee page. -> The system displays only that student's assessments.
G:
1. The treasurer selects an assessment and enters the payment amount, date, and available channel or reference. -> The system checks the available reference for a duplicate.
2. The treasurer submits the payment record. -> The system saves the record with the acting user and time.
3. The treasurer corrects a payment record when needed. -> The system preserves the prior value and records the correction history.
4. The student opens payment history. -> The system displays only that student's recorded payments.
H:
1. The treasurer or authorized council administrator selects an organization and period. -> The system checks access to the selected scope.
2. The user requests the roster and fee-reconciliation summary. -> The system prepares results from the selected period's records.
3. The system displays the filtered summary. -> The user can review the roster and compare assessments with recorded payments.
I:
1. The authorized user selects a sensitive change history within their scope. -> The system checks the user's permission.
2. The user requests the history. -> The system retrieves permitted account, role, membership, fee, or payment changes.
3. The system displays the recorded actor and time for each permitted change. -> The user can review the history.
```
