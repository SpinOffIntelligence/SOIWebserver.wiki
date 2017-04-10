# Data Scehma

## Relationships

* Media Target
* Acquired
* Acquirer
* Board Member
* Advisor
* Funded
* Investor
* Co Applicant
* Applicant
* Inventor
* Founders

### Partner

* Type (picklist)
* Date Partnered
* Description
* Source URL

### Spun Off

* Department
* Chair
* Type of Spinoff (picklist)
* Details of Institutional Involvement

### Teachers

* Start Date
* End Date
* Post

### Worked For

* Start Date
* End Date
* Role


## Entities

### Acquisition
* Name
* Type (picklist)
* Description
* Amount
* Date
* Source URL
* Relationships
   * Acquired (Company, Spin-Off)
   * Acquirer (Company, Spin-Off)

### Investment
* Name
* Description
* Type (picklist)
* Stage (picklist)
* Round (picklist)
* Amount
* Date
* Details
* Source URL
* Relationships
   * Investor (Company, Person)
   * Funded (Company, SpinOff)
   * Advisor (Person)

### Patent
* Name
* Description
* Patent Number
* Application Date
* Date Granted
* IPC main class
* IPC index class
* Reclasified IPC (MCD)
* IPC-Search file
* Source URL1
* Source URL2
* Relationships
   * Applicant (Company, SpinOff)
   * Co Applicant (Company, SpinOff)
   * Inventor (Person)

