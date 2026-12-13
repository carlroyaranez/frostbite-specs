# Project Estimation (IFPUG-FPA)

TITLE: Development of a Web and Android College Organization Membership and Fee Management System using Laravel for Student Councils
TEAM: ColdRes

## Estimate

```
# Project Estimation (Target)
frostbite

## Data List
Data Group,Function Code,DET,RET
Accounts and Role Assignments,ILF,5,3
Organizations and Recognition/Renewal,ILF,5,3
Membership Periods,ILF,4,1
Membership Applications and Period Rosters,ILF,8,2
Fee Definitions,ILF,6,1
Fee Assessments,ILF,6,1
Payment Ledger,ILF,9,2
Sensitive Change History,ILF,7,1

## Process List
Process,Function Code,DET,FTR
Authenticate accounts,EI,3,1
Manage accounts and roles,EI,5,1
  Manage accounts and roles: Maintain account status,EI,2,1
  Manage accounts and roles: Assign roles and scope,EI,3,1
Configure college workspace,EI,5,3
  Configure college workspace: Configure organizations and periods,EI,4,2
  Configure college workspace: Assign officers and record recognition,EI,4,2
Process membership applications,EI,6,4
  Process membership applications: Submit or renew application,EI,4,4
  Process membership applications: Validate application,EI,4,4
  Process membership applications: Record application decision,EI,4,3
  Process membership applications: Show application error,EO,3,3
Maintain period rosters,EI,5,4
  Maintain period rosters: Maintain assigned roster,EI,5,4
Manage fee assessments,EI,5,6
  Manage fee assessments: Define and assess fees,EI,5,6
  Manage fee assessments: View own assessments,EQ,4,3
Record and review payments,EI,7,5
  Record and review payments: Record payment,EI,6,4
  Record and review payments: Check payment reference,EQ,2,1
  Record and review payments: Correct payment record,EI,5,4
  Record and review payments: View own payment history,EQ,5,4
Reconcile fees,EO,5,6
  Reconcile fees: View scoped reconciliation summary,EO,5,6
Review sensitive change history,EQ,5,2
  Review sensitive change history: Review authorized change history,EQ,5,2
```
