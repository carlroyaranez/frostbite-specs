# Feasibility Analysis

TITLE: Development of a Web and Android College Organization Membership and Fee Management System using Laravel for Student Councils
TEAM: ColdRes

## Items

```csv
# Conservative tolerance + required full-salary Default benchmark: NPV at 10% = PHP -9227406; no cash payback by Year 10.
# Other tolerances (NPV at 10%, indicative staffing): Balanced -12709274; Growth-Oriented -20433407; Aggressive -37662426; no payback.
# Conventional Tech (-7212503) and Accelerated Tech (-8662952) look less negative only by phasing salary payments; neither meets the full-salary-by-Year-4 rule.
# Sensitivity: 25% lower adoption NPV -9570149; 20% lower price -9501601; one-year launch delay -9615750; all still have no payback.
# Main driver is full payroll from Year 3: PHP 2154211/year including 13th-month pay and a conservative statutory-contribution provision.
# Lean team assumption: 3 people; Business Lead and Technical Lead founders plus an Android Developer, each paid PHP 5000/month honoraria through Year 2.
# Price/adoption hypothesis: campus subscription PHP 24000 in Year 1, +5% annually; 1, 2, 3, 4, 6, 8, 10, 13, 16, then 20 campuses by Years 1–10; PHP 5000 setup per new campus.
# Nonvalidated planning estimates: local permits/SEC, accounting, server, and marketing costs; own devices until replacements in Years 4 and 8; no office or online-payment fees in the MVP.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Core Inflows,Subscription revenue,"Campus SaaS: 1 college x PHP 24000 annual license",24000,1,1,No,
Inflow,Core Inflows,Subscription revenue,"Campus SaaS: 2 colleges x PHP 25200 annual license",50400,2,2,No,
Inflow,Core Inflows,Subscription revenue,"Campus SaaS: 3 colleges x PHP 26460 annual license",79380,3,3,No,
Inflow,Core Inflows,Subscription revenue,"Campus SaaS: 4 colleges x PHP 27783 annual license",111132,4,4,No,
Inflow,Core Inflows,Subscription revenue,"Campus SaaS: 6 colleges x PHP 29172 annual license",175033,5,5,No,
Inflow,Core Inflows,Subscription revenue,"Campus SaaS: 8 colleges x PHP 30631 annual license",245046,6,6,No,
Inflow,Core Inflows,Subscription revenue,"Campus SaaS: 10 colleges x PHP 32162 annual license",321623,7,7,No,
Inflow,Core Inflows,Subscription revenue,"Campus SaaS: 13 colleges x PHP 33770 annual license",439015,8,8,No,
Inflow,Core Inflows,Subscription revenue,"Campus SaaS: 16 colleges x PHP 35458 annual license",567343,9,9,No,
Inflow,Core Inflows,Subscription revenue,"Campus SaaS: 20 colleges x PHP 37232 annual license",744638,10,10,No,
Inflow,Core Inflows,Setup fees,"Onboarding: 1 new college x PHP 5000 base fee, adjusted 5% yearly",5000,1,1,No,
Inflow,Core Inflows,Setup fees,"Onboarding: 1 new college x PHP 5250 adjusted fee",5250,2,2,No,
Inflow,Core Inflows,Setup fees,"Onboarding: 1 new college x PHP 5513 adjusted fee",5513,3,3,No,
Inflow,Core Inflows,Setup fees,"Onboarding: 1 new college x PHP 5788 adjusted fee",5788,4,4,No,
Inflow,Core Inflows,Setup fees,"Onboarding: 2 new colleges; PHP 5000 base fee adjusted 5% yearly",12155,5,5,No,
Inflow,Core Inflows,Setup fees,"Onboarding: 2 new colleges; PHP 5000 base fee adjusted 5% yearly",12763,6,6,No,
Inflow,Core Inflows,Setup fees,"Onboarding: 2 new colleges; PHP 5000 base fee adjusted 5% yearly",13401,7,7,No,
Inflow,Core Inflows,Setup fees,"Onboarding: 3 new colleges; PHP 5000 base fee adjusted 5% yearly",21107,8,8,No,
Inflow,Core Inflows,Setup fees,"Onboarding: 3 new colleges; PHP 5000 base fee adjusted 5% yearly",22162,9,9,No,
Inflow,Core Inflows,Setup fees,"Onboarding: 4 new colleges; PHP 5000 base fee adjusted 5% yearly",31027,10,10,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","SEC formation and initial local permits; planning estimate",20000,0,0,Yes,
Outflow,Professional Services,Legal,"One-time incorporation review and filing assistance",10000,0,0,Yes,
Outflow,Operating Expenses,Others,"Google Play Console registration PHP 1500 and initial domain PHP 1500",3000,0,0,Yes,
Outflow,Personnel Services,Honoraria,"Three MVP proponents x PHP 5000 monthly honorarium",180000,0,2,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Annual SEC and local permit renewals; BIR annual registration fee excluded",15000,1,10,Yes,
Outflow,Professional Services,Others,"Annual outsourced accounting and tax filing support",15000,1,10,Yes,
Outflow,Communication Expenses,Internet subscription,"Production VPS, database backup, and basic monitoring; usage allowance",12000,1,10,No,
Outflow,Operating Expenses,Advertising,"Low-cost social and campus-community outreach",18000,1,10,No,
Outflow,Operating Expenses,Others,"Annual domain renewal",2000,1,10,Yes,
Outflow,"Labor and Wages","Labor and wages [salary item: list its Staff; leave Value per Year empty]","Full monthly salaries at STAFF rates; honoraria end after Year 2",,3,10,Yes,Business Lead;Technical Lead;Android Developer
Outflow,Operating Expenses,Others,"13th-month pay plus estimated employer statutory contributions",333751,3,10,Yes,
Outflow,Equipment and Machinery,ICT equipment,"Replace 3 proponents' development laptops at PHP 45000 each",135000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment,"Replace 3 proponents' development laptops at PHP 45000 each",135000,8,8,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 3% non-VAT percentage tax on PHP 29000 receipts",870,1,1,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 3% non-VAT percentage tax on PHP 55650 receipts",1670,2,2,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 3% non-VAT percentage tax on PHP 84893 receipts",2547,3,3,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 3% non-VAT percentage tax on PHP 116920 receipts",3508,4,4,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 3% non-VAT percentage tax on PHP 187188 receipts",5616,5,5,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 3% non-VAT percentage tax on PHP 257809 receipts",7734,6,6,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 3% non-VAT percentage tax on PHP 335024 receipts",10051,7,7,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 3% non-VAT percentage tax on PHP 460122 receipts",13804,8,8,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 3% non-VAT percentage tax on PHP 589505 receipts",17685,9,9,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Estimated 3% non-VAT percentage tax on PHP 775665 receipts",23270,10,10,No,
```
