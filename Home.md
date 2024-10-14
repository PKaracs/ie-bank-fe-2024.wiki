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


## General System Description

### System Context

The bank account management system consists of the following components:

1. **Frontend (User Interface)**:
   - **Function**: The frontend provides the user interface that allows bank customers and staff to interact with the system. It is responsible for rendering the home page, managing bank account data, and facilitating the addition of new fields such as the "country" field during account creation.
   - **Interface**: The frontend is built using Vue.js and communicates with the backend via RESTful API calls. It is hosted on Azure App Service.
  
2. **Backend (Business Logic)**:
   - **Function**: The backend handles all business logic, processes user requests, manages data validation, and communicates with the database to retrieve or update account information. It also implements new features like adding the "country" field to bank accounts.
   - **Interface**: The backend is built using Python's Flask framework. It communicates with the frontend via APIs and with the database using SQLAlchemy. It is hosted on Azure App Service.
  
3. **Database (Data Storage)**:
   - **Function**: The database stores all the bank account information, including the newly added "country" field. It manages user data, transactions, and system logs.
   - **Interface**: The backend connects to the database via SQLAlchemy. The database is hosted on Azure PostgreSQL Flexible Server.

## Infrastructure Architecture design

<img width="620" alt="Screenshot 2024-10-14 at 11 15 42" src="https://github.com/user-attachments/assets/c34326c4-82ce-4bac-98bd-59a66ddc8eb8">

#### **Development Environment**

The **Development** environment is used by the development team for building, testing, and iterating on new features. It prioritizes flexibility, faster deployment cycles, and lower costs over high availability or large-scale performance.

##### Components:
1. **App Service App [icon: azure-app-services]**: 
   - Minimal scaling, typically limited to one or two instances.
   - Auto-scaling is disabled to reduce costs.
   
2. **SQL Database [icon: azure-sql-database]**: 
   - A small instance with a lower-tier pricing model to minimize costs.
   - No production-level data, only test datasets.

3. **Application Insights [icon: azure-application-insights]**: 
   - Basic telemetry tracking for testing performance.
   - Used primarily for debugging and identifying issues during development.

4. **Azure Monitor & Log Analytics [icon: azure-monitor]**: 
   - Monitoring is set up with lower alert thresholds since performance and stability aren’t the primary focus.
   - Logs are stored for short periods to save resources.

---

#### **UAT (User Acceptance Testing) Environment**

The **UAT Environment** is designed to mirror the production setup as closely as possible. It is used for testing by end users or stakeholders before final deployment to production. This environment focuses on stability and replicating real-world scenarios without full-scale deployment.

##### Components:
1. **App Service App [icon: azure-app-services]**: 
   - Similar setup to production but with fewer instances for cost efficiency.
   - Auto-scaling is enabled but at a reduced capacity compared to production.

2. **SQL Database [icon: azure-sql-database]**: 
   - Mid-tier database instance.
   - Contains anonymized production data or test datasets that closely mimic real data.

3. **Application Insights [icon: azure-application-insights]**: 
   - Full telemetry tracking is enabled to replicate production behavior.
   - Used to gather insights on how the system performs under near-real conditions.

4. **Azure Monitor & Log Analytics [icon: azure-monitor]**: 
   - Alerts are set up to reflect production standards, but logs may have shorter retention periods.
   - Complete monitoring is enabled to ensure issues are caught before production release.

---
## Environments Design

### 1. Local Development Environment

**Purpose:**  
The Local Development Environment is designed for individual developers to build, test, and debug code on their local machines. It allows for quick iteration and experimentation without impacting other team members or the broader system.

**Components:**
- **Development Tools**: 
  - IDEs (e.g., Visual Studio Code, JetBrains) for writing code.
  - Local emulators or simulators for testing APIs or mobile applications.
  
- **Local Database**: 
  - A lightweight database (e.g., SQLite, PostgreSQL) for storing test data and configurations.

- **Version Control**: 
  - Git for managing source code and collaboration.

- **Containerization (Optional)**: 
  - Docker to create consistent development environments that mirror production setups.

---

### 2. Cloud Development Environment

**Purpose:**  
The Cloud Development Environment allows developers to collaborate on projects in a shared environment that mimics production. This environment is suitable for integrating and testing code collaboratively before moving to UAT.

**Components:**
- **Cloud Services**: 
  - Azure App Service for hosting applications.
  - Azure SQL Database for cloud-based data storage.

- **CI/CD Pipeline**: 
  - Azure DevOps or GitHub Actions for automated build and deployment processes.
  
- **Application Insights**: 
  - Monitoring and telemetry to track application performance during development.

- **Shared Resources**: 
  - Shared storage and repositories for code, documentation, and assets.

---

### 3. User Acceptance Test (UAT) Environment

**Purpose:**  
The UAT Environment is used for testing the application with real users or stakeholders to ensure that it meets their requirements and functions as expected. This environment mimics the production environment as closely as possible to validate the application before deployment.

**Components:**
- **App Service**: 
  - Azure App Service to host the application in a configuration similar to production.

- **SQL Database**: 
  - A cloud SQL Database instance that uses a snapshot of production data for realistic testing.

- **Monitoring Tools**: 
  - Application Insights and Azure Monitor configured to track application behavior and performance.

- **User Access**: 
  - Access control mechanisms to allow designated users to test the application.

---

## Release Strategy

**Overview:**  
The release strategy is designed to ensure smooth, reliable deployments across all environments while minimizing downtime and risks. The strategy includes automated processes for continuous integration and delivery, ensuring that all changes are tested and validated before they reach production.

### Key Elements of the Release Strategy:

1. **Continuous Integration (CI)**:
   - Automated builds and tests triggered on every pull request using GitHub Actions.
   - Running unit tests and integration tests to catch issues early.

2. **Continuous Deployment (CD)**:
   - Automatic deployment to the Cloud Development Environment upon successful CI.
   - Manual approval step to deploy from Cloud Development to the UAT Environment, ensuring that all stakeholders are aligned.

3. **Environment Configuration**:
   - Use of Infrastructure as Code (IaC) in this case Azure bicep to define and provision infrastructure consistently across environments.
   - Configuration files for environment-specific settings (e.g., database connections, API keys) to avoid hardcoding.

4. **Staging and Production Releases**:
   - UAT testing followed by a final approval step before releasing to Production.

5. **Monitoring and Rollback Procedures**:
   - Post-deployment monitoring using Application Insights to detect issues immediately.
   - Defined rollback procedures to revert to the last stable release in case of critical failures.

6. **Documentation and Communication**:
   - Clear documentation of deployment procedures, including how to execute manual steps.


##Functional Requirements

# Functional Requirements

1. **Home Page Display**
   - The web application must display a home page when a user accesses the root URL.

2. **Account Creation**
   - The web application must allow users to create a new bank account by entering the required information, including the country.

3. **Country Field Addition**
   - The system must include a new field for the country when creating a bank account.

4. **Monitoring and Analytics**

5. **Ensuring CI/CD pipelines are set up**

6. **Development Deployment**

7. **Unique identifier for each user**

8. **Input Validation**

9. **Error Handling**

10. **Monitoring system health with Azure Insights**

11. **Home Page**

12. **Unit tests and functional tests**

13. **Add Bank Account**

14. **Edit Bank Account**

15. **View Bank Account**

16. **Delete Bank Account**

17. **Backup and Recovery**
    - The system must implement regular data backups and provide recovery options in case of data loss.

18. **Sleek User Interface**

19. **Monitoring and Analytics**
    - The system must integrate with Azure Application Insights to monitor application performance and usage.

20. **User Acceptance Testing (UAT) Deployment**
    - In order to test the product on selected users.


# Non-Functional Requirements: Security Controls

## 1. Authentication and Authorization

**Description**: Secure authentication and authorization mechanisms must be enforced for Azure App Service and Azure Database for PostgreSQL across all environments.

### Security Controls:
- **Development Environment**: 
  - Utilize Azure Active Directory (Azure AD) for user authentication.
  - Require developers to authenticate using Multi-Factor Authentication (MFA).
  
- **Testing/UAT Environment**: 
  - Implement Role-Based Access Control (RBAC) in Azure AD to restrict access.

- **Production Environment**: 
  - Enforce Azure AD with MFA for all production access.


## 2. **Audit Logging**
   - **Requirement**: Maintain comprehensive audit logs to track user activities and system changes, which can be reviewed for compliance and security analysis.
   - **Implementation**:
     - **Development**: Basic logging of actions taken within the development environment, focusing on critical operations.
     - **UAT**: Implement detailed logging of user interactions and changes to facilitate user acceptance feedback.
     - **Production**: Utilize Azure Monitor and Log Analytics to capture and analyze detailed logs of all user activities, including authentication attempts, data modifications, and system errors.

## 3. **Vulnerability Management**
   - **Requirement**: Regularly scan for vulnerabilities and apply security patches to the application and underlying infrastructure.
   - **Implementation**:
     - **Development**: Use static code analysis tools during development to identify security vulnerabilities in code.
     - **UAT**: Conduct penetration testing on the UAT environment before deployment to production to uncover potential security issues.
     - **Production**: Implement a regular vulnerability scanning and patch management process, ensuring all components are updated and any identified vulnerabilities are remediated promptly.

## 4. **Monitoring and Incident Response**
   - **Requirement**: Establish a monitoring system to detect and respond to security incidents in real-time.
   - **Implementation**:
     - **Development**: Basic monitoring for critical issues in development environments.
     - **UAT**: Enhanced monitoring to track user behavior and system performance under testing conditions.
     - **Production**: Utilize Azure Application Insights and Azure Security Center to monitor application health, detect anomalies, and enable incident response protocols.

## 5. **Backup and Recovery**
   - **Requirement**: Implement regular data backups and provide recovery options in case of data loss or security breaches.
   - **Implementation**:
     - **Development**: Regularly back up test data to prevent loss during development.
     - **UAT**: Maintain backups of test configurations and data to ensure a recovery point during user acceptance testing.
     - **Production**: Establish a robust backup strategy, including automated daily backups and tested recovery procedures to minimize downtime in case of data loss or incidents.



