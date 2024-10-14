# Introduction 

IE Bank Corp's current website is being upgraded to provide new features and a new homepage this includes creating a new unique field called country when the user creates an account. This data is saved and stored in a PostGres database. SQLAlchemy is utilized as an object relational mapper. The primary objective is to introduce the new features and ensure that the system is fully functional by testing it in a Development as well as in a User Acceptance Testing (UAT) environment before deployment to production. Other important upgrades:


## Features and Capabilities
1. Home Page: Display a homepage when users access the root URL of the web application.
2. Country Field for Accounts: Add the ability for users to input and submit a country field while creating a new bank account.
3. Unit and Functional Tests: Improve the backend by writing tests for code quality and reliability.
4. Monitoring: Integrate Azure Application Insights to monitor the application’s performance and errors.
5. UAT Environment Deployment: Deploy the app to a UAT environment, which mimics the production environment, allowing business analysts to test new features.

## Objectives
Enhance the usability of the bank account management system by allowing users to add a country field when creating accounts.
Address technical debt by improving code quality with the implementation of unit and functional tests. Ensure the application can be monitored effectively and all aspects are tested thoroughly before production deployment.


## Assumptions

The following assumptions are made in the design and development of the bank account management system:

- **Availability of Hardware/Software Platform**: It is assumed that the necessary hardware and software (servers, cloud infrastructure, etc.) will be available to support the development, testing, and deployment of the application.
  
- **Developments in Technology**: It is assumed that there will be no major shifts in technology that would require significant changes to the current technology stack (Node.js, Flask, SQLAlchemy, Azure services, etc.).
  

- **Availability of Specific Equipment**: It is assumed that the necessary equipment, such as testing environments, monitoring tools (Azure Application Insights), and deployment resources (Azure subscription), will be available for successful completion of the project.

Any changes to these assumptions may impact the requirements or timelines of the project.


