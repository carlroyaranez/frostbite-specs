# Project Estimation (COSMIC)

TITLE: Development of a Web and Android College Organization Membership and Fee Management System using Laravel for Student Councils
TEAM: ColdRes

## Estimate

```
# Project Estimation (Target)
frostbite

## Data List
Data Group
Accounts and Role Assignments
Organizations and Recognition/Renewal
Membership Periods
Membership Applications and Period Rosters
Fee Definitions
Fee Assessments
Payment Ledger
Sensitive Change History

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate accounts,Sign up account,Back-end,User submits sign-up through the college-approved account method,Student/member; Organization officer; Treasurer; Council administrator; System administrator
Authenticate accounts,Sign in,Back-end,User submits sign-in through the college-approved account method,Student/member; Organization officer; Treasurer; Council administrator; System administrator
Authenticate accounts,Sign out,Back-end,Signed-in user requests sign-out,Student/member; Organization officer; Treasurer; Council administrator; System administrator
Manage accounts and roles,View scoped accounts,Back-end,Administrator opens account management,System administrator; Council administrator
  Manage accounts and roles: Maintain account status,Create account,Back-end,Administrator submits a new account,System administrator; Council administrator
  Manage accounts and roles: Maintain account status,Update account,Back-end,Administrator submits account changes,System administrator; Council administrator
  Manage accounts and roles: Maintain account status,Deactivate account,Back-end,Administrator deactivates an account,System administrator; Council administrator
  Manage accounts and roles: Assign roles and scope,Assign role and organization scope,Back-end,Administrator submits a role and organization-scope assignment,System administrator; Council administrator
Configure college workspace,View college workspace configuration,Front-end (Web),Council administrator opens the participating college workspace,Council administrator
  Configure college workspace: Configure organizations and periods,Save organization settings,Back-end,Council administrator saves organization details,Council administrator
  Configure college workspace: Configure organizations and periods,Set membership period,Back-end,Council administrator saves a membership-period configuration,Council administrator
  Configure college workspace: Assign officers and record recognition,Assign organization officers,Back-end,Council administrator submits officer assignments,Council administrator
  Configure college workspace: Assign officers and record recognition,Record recognition and renewal details,Back-end,Council administrator submits organization recognition or renewal details,Council administrator
Process membership applications,View application status,Front-end (Web),Student requests the current status of an application,Student/member
  Process membership applications: Submit or renew application,Submit application (Web),Front-end (Web),Student submits a membership application on the web,Student/member
  Process membership applications: Submit or renew application,Submit application (Android),Front-end (Android),Student submits a membership application on Android,Student/member
  Process membership applications: Submit or renew application,Renew application (Web),Front-end (Web),Student submits a renewal on the web,Student/member
  Process membership applications: Submit or renew application,Renew application (Android),Front-end (Android),Student submits a renewal on Android,Student/member
  Process membership applications: Record application decision,Approve application,Back-end,Assigned officer records approval,Organization officer
  Process membership applications: Record application decision,Reject application,Back-end,Assigned officer records rejection,Organization officer
Maintain period rosters,View period roster,Front-end (Web),Officer or council administrator requests an organization roster for a period,Organization officer; Council administrator
  Maintain period rosters: Maintain assigned roster,Add roster membership,Back-end,Authorized user adds a membership to the assigned roster,Organization officer; Council administrator
  Maintain period rosters: Maintain assigned roster,Update roster membership,Back-end,Authorized user updates an assigned roster record,Organization officer; Council administrator
Manage fee assessments,Open fee assessment workspace,Front-end (Web),Council administrator opens fee assessment management,Council administrator
  Manage fee assessments: Define and assess fees,Define organization fee,Back-end,Council administrator submits a fee definition,Council administrator
  Manage fee assessments: Define and assess fees,Assess fee to members,Back-end,Authorized user submits fee assessments for eligible members,Council administrator
  Manage fee assessments: View own assessments,View own fee assessments (Web),Front-end (Web),Student requests personal fee assessments,Student/member
  Manage fee assessments: View own assessments,View own fee assessments (Android),Front-end (Android),Student requests personal fee assessments,Student/member
Record and review payments,View payment register,Front-end (Web),Treasurer opens the payment register for an assigned organization,Treasurer
  Record and review payments: Record payment,Record payment against assessment,Back-end,Treasurer submits a payment against an assessment,Treasurer
  Record and review payments: Correct payment record,Record payment correction,Back-end,Treasurer submits a correction to a recorded payment,Treasurer
  Record and review payments: View own payment history,View own payment history (Web),Front-end (Web),Student requests personal recorded payment history,Student/member
  Record and review payments: View own payment history,View own payment history (Android),Front-end (Android),Student requests personal recorded payment history,Student/member
Reconcile fees,Select reconciliation scope,Front-end (Web),Treasurer selects an organization and membership period,Treasurer
  Reconcile fees: View scoped reconciliation summary,Request reconciliation summary,Back-end,Authorized user requests the scoped roster and fee reconciliation summary,Treasurer; Council administrator
Review sensitive change history,Select change-history scope,Front-end (Web),Authorized user selects a sensitive change-history scope,System administrator; Council administrator; Treasurer; Organization officer
  Review sensitive change history: Review authorized change history,View authorized change history,Back-end,Authorized user requests the permitted change history,System administrator; Council administrator; Treasurer; Organization officer

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate accounts,Sign up account,Entry,Accounts and Role Assignments
Authenticate accounts,Sign up account,Write,Accounts and Role Assignments
Authenticate accounts,Sign in,Entry,Accounts and Role Assignments
Authenticate accounts,Sign in,Read,Accounts and Role Assignments
Authenticate accounts,Sign in,Exit,Accounts and Role Assignments
Authenticate accounts,Sign out,Entry,Accounts and Role Assignments
Authenticate accounts,Sign out,Exit,Accounts and Role Assignments
Manage accounts and roles,View scoped accounts,Entry,Accounts and Role Assignments
Manage accounts and roles,View scoped accounts,Read,Accounts and Role Assignments
Manage accounts and roles,View scoped accounts,Exit,Accounts and Role Assignments
  Manage accounts and roles: Maintain account status,Create account,Entry,Accounts and Role Assignments
  Manage accounts and roles: Maintain account status,Create account,Write,Accounts and Role Assignments
  Manage accounts and roles: Maintain account status,Update account,Entry,Accounts and Role Assignments
  Manage accounts and roles: Maintain account status,Update account,Write,Accounts and Role Assignments
  Manage accounts and roles: Maintain account status,Deactivate account,Entry,Accounts and Role Assignments
  Manage accounts and roles: Maintain account status,Deactivate account,Write,Accounts and Role Assignments
  Manage accounts and roles: Assign roles and scope,Assign role and organization scope,Entry,Accounts and Role Assignments
  Manage accounts and roles: Assign roles and scope,Assign role and organization scope,Read,Accounts and Role Assignments
  Manage accounts and roles: Assign roles and scope,Assign role and organization scope,Write,Accounts and Role Assignments
Configure college workspace,View college workspace configuration,Entry,Organizations and Recognition/Renewal
Configure college workspace,View college workspace configuration,Read,Organizations and Recognition/Renewal
Configure college workspace,View college workspace configuration,Read,Membership Periods
Configure college workspace,View college workspace configuration,Exit,Organizations and Recognition/Renewal
  Configure college workspace: Configure organizations and periods,Save organization settings,Entry,Organizations and Recognition/Renewal
  Configure college workspace: Configure organizations and periods,Save organization settings,Write,Organizations and Recognition/Renewal
  Configure college workspace: Configure organizations and periods,Set membership period,Entry,Membership Periods
  Configure college workspace: Configure organizations and periods,Set membership period,Write,Membership Periods
  Configure college workspace: Assign officers and record recognition,Assign organization officers,Entry,Accounts and Role Assignments
  Configure college workspace: Assign officers and record recognition,Assign organization officers,Read,Accounts and Role Assignments
  Configure college workspace: Assign officers and record recognition,Assign organization officers,Write,Accounts and Role Assignments
  Configure college workspace: Assign officers and record recognition,Record recognition and renewal details,Entry,Organizations and Recognition/Renewal
  Configure college workspace: Assign officers and record recognition,Record recognition and renewal details,Write,Organizations and Recognition/Renewal
Process membership applications,View application status,Entry,Membership Applications and Period Rosters
Process membership applications,View application status,Read,Membership Applications and Period Rosters
Process membership applications,View application status,Exit,Membership Applications and Period Rosters
  Process membership applications: Submit or renew application,Submit application (Web),Entry,Membership Applications and Period Rosters
  Process membership applications: Submit or renew application,Submit application (Web),Write,Membership Applications and Period Rosters
  Process membership applications: Submit or renew application,Submit application (Android),Entry,Membership Applications and Period Rosters
  Process membership applications: Submit or renew application,Submit application (Android),Write,Membership Applications and Period Rosters
  Process membership applications: Submit or renew application,Renew application (Web),Entry,Membership Applications and Period Rosters
  Process membership applications: Submit or renew application,Renew application (Web),Write,Membership Applications and Period Rosters
  Process membership applications: Submit or renew application,Renew application (Android),Entry,Membership Applications and Period Rosters
  Process membership applications: Submit or renew application,Renew application (Android),Write,Membership Applications and Period Rosters
  Process membership applications: Record application decision,Approve application,Entry,Membership Applications and Period Rosters
  Process membership applications: Record application decision,Approve application,Read,Membership Applications and Period Rosters
  Process membership applications: Record application decision,Approve application,Write,Membership Applications and Period Rosters
  Process membership applications: Record application decision,Approve application,Write,Sensitive Change History
  Process membership applications: Record application decision,Reject application,Entry,Membership Applications and Period Rosters
  Process membership applications: Record application decision,Reject application,Read,Membership Applications and Period Rosters
  Process membership applications: Record application decision,Reject application,Write,Membership Applications and Period Rosters
  Process membership applications: Record application decision,Reject application,Write,Sensitive Change History
Maintain period rosters,View period roster,Entry,Membership Applications and Period Rosters
Maintain period rosters,View period roster,Read,Accounts and Role Assignments
Maintain period rosters,View period roster,Read,Organizations and Recognition/Renewal
Maintain period rosters,View period roster,Read,Membership Periods
Maintain period rosters,View period roster,Read,Membership Applications and Period Rosters
Maintain period rosters,View period roster,Exit,Membership Applications and Period Rosters
  Maintain period rosters: Maintain assigned roster,Add roster membership,Entry,Membership Applications and Period Rosters
  Maintain period rosters: Maintain assigned roster,Add roster membership,Write,Membership Applications and Period Rosters
  Maintain period rosters: Maintain assigned roster,Update roster membership,Entry,Membership Applications and Period Rosters
  Maintain period rosters: Maintain assigned roster,Update roster membership,Read,Membership Applications and Period Rosters
  Maintain period rosters: Maintain assigned roster,Update roster membership,Write,Membership Applications and Period Rosters
Manage fee assessments,Open fee assessment workspace,Entry,Fee Assessments
Manage fee assessments,Open fee assessment workspace,Read,Fee Definitions
Manage fee assessments,Open fee assessment workspace,Read,Fee Assessments
Manage fee assessments,Open fee assessment workspace,Exit,Fee Assessments
  Manage fee assessments: Define and assess fees,Define organization fee,Entry,Fee Definitions
  Manage fee assessments: Define and assess fees,Define organization fee,Write,Fee Definitions
  Manage fee assessments: Define and assess fees,Assess fee to members,Entry,Fee Assessments
  Manage fee assessments: Define and assess fees,Assess fee to members,Read,Fee Definitions
  Manage fee assessments: Define and assess fees,Assess fee to members,Read,Membership Applications and Period Rosters
  Manage fee assessments: Define and assess fees,Assess fee to members,Write,Fee Assessments
  Manage fee assessments: View own assessments,View own fee assessments (Web),Entry,Fee Assessments
  Manage fee assessments: View own assessments,View own fee assessments (Web),Read,Fee Assessments
  Manage fee assessments: View own assessments,View own fee assessments (Web),Exit,Fee Assessments
  Manage fee assessments: View own assessments,View own fee assessments (Android),Entry,Fee Assessments
  Manage fee assessments: View own assessments,View own fee assessments (Android),Read,Fee Assessments
  Manage fee assessments: View own assessments,View own fee assessments (Android),Exit,Fee Assessments
Record and review payments,View payment register,Entry,Payment Ledger
Record and review payments,View payment register,Read,Payment Ledger
Record and review payments,View payment register,Exit,Payment Ledger
  Record and review payments: Record payment,Record payment against assessment,Entry,Payment Ledger
  Record and review payments: Record payment,Record payment against assessment,Read,Fee Assessments
  Record and review payments: Record payment,Record payment against assessment,Write,Payment Ledger
  Record and review payments: Record payment,Record payment against assessment,Write,Sensitive Change History
  Record and review payments: Correct payment record,Record payment correction,Entry,Payment Ledger
  Record and review payments: Correct payment record,Record payment correction,Read,Payment Ledger
  Record and review payments: Correct payment record,Record payment correction,Write,Payment Ledger
  Record and review payments: Correct payment record,Record payment correction,Write,Sensitive Change History
  Record and review payments: View own payment history,View own payment history (Web),Entry,Payment Ledger
  Record and review payments: View own payment history,View own payment history (Web),Read,Fee Assessments
  Record and review payments: View own payment history,View own payment history (Web),Read,Payment Ledger
  Record and review payments: View own payment history,View own payment history (Web),Exit,Payment Ledger
  Record and review payments: View own payment history,View own payment history (Android),Entry,Payment Ledger
  Record and review payments: View own payment history,View own payment history (Android),Read,Fee Assessments
  Record and review payments: View own payment history,View own payment history (Android),Read,Payment Ledger
  Record and review payments: View own payment history,View own payment history (Android),Exit,Payment Ledger
Reconcile fees,Select reconciliation scope,Entry,Organizations and Recognition/Renewal
Reconcile fees,Select reconciliation scope,Read,Accounts and Role Assignments
Reconcile fees,Select reconciliation scope,Read,Organizations and Recognition/Renewal
Reconcile fees,Select reconciliation scope,Read,Membership Periods
Reconcile fees,Select reconciliation scope,Exit,Membership Periods
  Reconcile fees: View scoped reconciliation summary,Request reconciliation summary,Entry,Membership Periods
  Reconcile fees: View scoped reconciliation summary,Request reconciliation summary,Read,Membership Applications and Period Rosters
  Reconcile fees: View scoped reconciliation summary,Request reconciliation summary,Read,Fee Assessments
  Reconcile fees: View scoped reconciliation summary,Request reconciliation summary,Read,Payment Ledger
  Reconcile fees: View scoped reconciliation summary,Request reconciliation summary,Exit,Payment Ledger
Review sensitive change history,Select change-history scope,Entry,Sensitive Change History
Review sensitive change history,Select change-history scope,Read,Accounts and Role Assignments
Review sensitive change history,Select change-history scope,Read,Sensitive Change History
Review sensitive change history,Select change-history scope,Exit,Sensitive Change History
  Review sensitive change history: Review authorized change history,View authorized change history,Entry,Sensitive Change History
  Review sensitive change history: Review authorized change history,View authorized change history,Read,Sensitive Change History
  Review sensitive change history: Review authorized change history,View authorized change history,Exit,Sensitive Change History
```
