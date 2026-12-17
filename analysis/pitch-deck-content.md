# Frostbite ? Pitch Deck Content

**Project title:** Development of a Web and Android College Organization Membership and Fee Management System using Laravel for Student Councils  
**Team:** ColdRes  
**Tagline:** Clearer membership. Accountable fee records.  
**Typography:** Aptos Display for slide titles; Aptos for body and labels. Both are sans-serif and are set as editable PowerPoint text.  
**Evidence note:** Market size, willingness to pay, adoption, and a committed college partner are not established by the approved artifacts. Financial model figures below are planning assumptions, not validated offers or results.

## Slide 1 ? Frostbite

**Headline:** Frostbite  
**Project title:** Web + Android College Organization Membership and Fee Management System  
**Tagline:** Clearer membership. Accountable fee records.  
**Team:** ColdRes  
**Contact:** No team email or phone is documented in the approved artifacts. Add an approved contact before presenting.

**Visual:** Council web administration and student Android self-service connect to a shared Laravel API. Client frameworks and identity provider remain undecided.

## Slide 2 ? The problem

**Headline:** Membership and fee records need a shared, accountable workflow.  
**Approved need:** The MVP requirements cover membership applications and decisions, period-based rosters, fee assessments and records, and reconciliation. Local process pain has not been measured in the approved artifacts.  
**Why it matters:** Approved sense-making cites research linking student-society involvement with social integration and lower attrition/dropout; CHED policy calls for student-affairs services supporting student organizations.  
**Implication:** Keep membership status, period rosters, and manually recorded payments traceable and scoped by role.  
**Evidence boundary:** These sources establish context, not the scale of local record-management pain or demand for Frostbite.

**Visual:** Application ? period roster ? fee record/reconciliation, with scope and traceability as design goals.

## Slide 3 ? The solution

**Headline:** One shared workflow, two focused experiences.  
**Council web:** Configure organizations, periods, officers; review applications; maintain period rosters; define and assess fees; record/correct payments; review reconciliation and change history.  
**Student web + Android:** Apply or renew; see application status, own fee assessments, and recorded payment history.  
**Shared controls:** Authenticated access, role and organization scope, period history, attributable sensitive changes.  
**MVP boundary:** Payments are entered after receipt through existing approved channels; Frostbite does not process online payments. Offline synchronization is excluded.  
**Proposed architecture:** Web + Android ? shared Laravel backend/API ? proposed PostgreSQL data store. Final database, hosting, identity, and client frameworks require confirmation.

**Visual:** Two client cards connected to a shared API and data layer; label proposed/undecided choices accurately.

## Slide 4 ? Market opportunity

**Headline:** A focused first market; market size still needs validation.  
**Beachhead scope:** The approved requirements defer multi-college tenancy beyond an initial single-college release.  
**Context, not TAM:** Approved sense-making reports that digital channels were 57.4% of Philippine retail payment volume in 2024; it also records broadband affordability/access barriers. These figures do not measure demand for this product.  
**Adoption hypothesis:** The feasibility model assumes 1 college in Year 1, growing to 20 by Year 10. This is a scenario assumption, not a validated addressable-market count or forecast.  
**Missing evidence:** Number of eligible colleges/organizations; decision-maker interest; current process costs; willingness to pay; pilot access.

**Visual:** One-campus pilot ? validate workflow and demand ? assess wider adoption. Mark later adoption as a hypothesis, not a forecast.

## Slide 5 ? Business model

**Headline:** Model a campus subscription; validate the economics before scaling.  
**Revenue model in feasibility scenario:** Annual campus subscription plus one-time onboarding for each new campus.  
**Scenario assumptions:** PHP 24,000 annual subscription per campus in Year 1; 5% annual price increase; PHP 5,000 base setup fee per new campus. These are unvalidated planning assumptions, not approved prices.  
**Feasibility result:** Conservative/default model: NPV at 10% = **?PHP 9,227,405**; no cash payback by Year 10. Full payroll from Year 3 is modeled at PHP 2,154,211/year including 13th-month pay and estimated statutory contributions.  
**Takeaway:** Validate demand, pricing, delivery cost, and staffing before treating the model as viable.

**Visual:** Subscription + onboarding feed operating costs; show an explicit ?economics need validation? callout. Do not present the scenario as a forecast.

## Slide 6 ? Team

**Headline:** A lean three-role MVP planning assumption.  
**Documented feasibility roles:** Business Lead (founder); Technical Lead (founder); Android Developer. The model assumes three MVP proponents, each receiving PHP 5,000/month honoraria through Year 2.  
**Evidence gap:** The artifacts do not provide team member names, biographies, credentials, prior delivery record, or named assignments. The roles are a staffing assumption, not proof of individual qualifications.

**Visual:** Three role cards with role titles only. Add names and verified qualifications only after the team supplies them.

## Slide 7 ? Call to action

**Headline:** Help validate a practical first-campus pilot.  
**Ask:** Identify a participating college partner to confirm the account method, membership and fee policies, authorized roles, and data-retention rules.  
**Then:** Agree on a bounded pilot workflow, baseline and target measures, and a realistic pricing/adoption test.  
**Pilot measurement gap:** The approved artifacts do not set pilot metrics, baselines, or targets. Agree on these with a participating college before measuring outcomes.  
**Contact:** ColdRes ? contact details not documented in approved artifacts; add before presenting.

**Visual:** Confirm policies ? run bounded pilot ? measure ? decide whether to proceed.

## Approved artifact references used

- ColdRes. (2026). *Sense-Making* (approved project findings; includes cited social, economic, policy, and technology evidence).
- ColdRes. (2026). *Business Requirements* (approved MVP user and functional requirements).
- ColdRes. (2026). *Use Case Model* (approved MVP actors, flows, conditions, and exceptions).
- ColdRes. (2026). *Feasibility Analysis* (approved planning scenario, assumptions, and NPV/payback findings; figures are estimates).
- ColdRes. (2026). *Database Design Choices: UUID Identity, Synchronization, and Schema Evolution*; *Frostbite MVP Full Schema Snapshot v1.0.0* (design proposal; selected deployment details remain subject to confirmation).

## Sense-making citations reproduced for deck claims

- Gallagher, D., & Gilmore, A. (2013). Social integration and the role of student societies in higher education. *International Journal of Nonprofit and Voluntary Sector Marketing, 18*(4), 275?286. https://doi.org/10.1002/nvsm.1472
- Commission on Higher Education. (2013). *Enhanced policies and guidelines on student affairs and services* (CHED Memorandum Order No. 09, s. 2013). https://ched.gov.ph/wp-content/uploads/2017/10/CMO-No.09-s2013.pdf
- Bangko Sentral ng Pilipinas. (2025). *2024 report on the status of digital payments in the Philippines*. https://www.bsp.gov.ph/PaymentAndSettlement/2024_Report_on_E-payments_Measurement.pdf
- World Bank. (2024). *Better internet for all Filipinos: Reforms promoting competition and increasing investment for broadband infrastructure*. https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099011824231036851
