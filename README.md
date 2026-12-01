# advanced-secure-real-estate-auction
A Java-based Advanced Secure E-Auction Real Estate Portal featuring buyer and seller registration, role-based dashboards, property management, admin approval, auction scheduling, and secure online bidding using JSP, Servlets, JDBC, and MySQL.
# Advanced Secure E-Auction Based Real Estate Portal

**Project Name:** Advanced Secure E-Auction Based Real Estate Portal
**Course:** Software Engineering  
 
**Project Type:** Java-Based Web Application  
**Deliverable:** Working Software and Source Code

# TEAM DETAILS
**TEAM NAME:** KBM SQUAD 
**MEMBER'S NAME**
BINISH FATIMA
KALSOOM NAME
MARIA SOOMRO
## 1. Project Overview

The Advanced Secure E-Auction Based Real Estate Portal (EstateBid) is a web-based application designed to facilitate online real estate property listings and auctions.

The system provides a platform where sellers can submit properties, administrators can review and approve property listings, and buyers can browse available properties and participate in online auctions by placing bids.

The application aims to organize the property selling and auction process through a centralized system with role-based access and database management.

## 2. Project Objectives

- Provide an online platform for real estate property listings.
- Allow buyers and sellers to register and log in.
- Provide separate dashboards according to user roles.
- Enable sellers to submit property details.
- Allow administrators to approve or reject property submissions.
- Provide property searching and filtering functionality.
- Allow auctions to be scheduled for approved properties.
- Enable buyers to participate in auctions through online bidding.
- Validate bids on the server side and maintain the current highest bid.

## 3. Key Features

### User Management
- Buyer and seller registration.
- Secure login and logout.
- Role-based dashboards.
- Administrator access.

### Property Management
- Seller property submission.
- Property listing management.
- Administrator approval and rejection.
- Property browsing and searching.
- Keyword and location-based filters.

### Auction Management
- Auction scheduling for approved properties.
- Starting price management.
- Auction start and end time management.
- Auction listing and details.

### Bidding System
- Buyer bid submission.
- Server-side bid validation.
- Database transaction handling.
- Current highest bid display.

### Administration
- Review pending property submissions.
- Approve or reject properties.
- Manage the property approval workflow.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Backend development |
| JSP | Dynamic web pages |
| Jakarta Servlets 6 | Request handling and application logic |
| JDBC | Database connectivity |
| MySQL 8 | Database management |
| HTML | Web page structure |
| CSS | User interface styling |
| Apache Maven | Project build management |
| Apache Tomcat 10.1 | Web application deployment |
| Visual Studio Code | Development environment |

## 5. Project Structure

```text
RealEstateEAuction/
│
├── database/
│   └── schema.sql
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/eauction/
│       │       ├── servlet/
│       │       └── util/
│       │
│       └── webapp/
│           ├── assets/
│           ├── WEB-INF/
│           │   └── views/
│           └──
│
├── pom.xml
├── README.md
└── .gitignore
```

## 6. Database Design

The application uses MySQL as its relational database management system.

The database name is:

`real_estate_auction`

The main database tables include:

- **users:** Stores user information, login credentials, and roles.
- **properties:** Stores property details and approval status.
- **auctions:** Stores auction information, starting prices, and schedules.
- **bids:** Stores buyer bids and their corresponding auction information.

The database schema is available in:

`database/schema.sql`

## 7. System Requirements

Before running the application, install:

- JDK 17
- Apache Maven
- MySQL Server 8
- MySQL Workbench
- Apache Tomcat 10.1
- Visual Studio Code

Recommended VS Code extensions:

- Extension Pack for Java
- Community Server Connectors

## 8. Installation and Setup

### Step 1: Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/YOUR-USERNAME/advanced-secure-real-estate-eauction.git
```

### Step 2: Open the Project

Open the downloaded `RealEstateEAuction` folder in Visual Studio Code.

### Step 3: Create the Database

1. Start MySQL Server.
2. Open MySQL Workbench.
3. Open the `database/schema.sql` file.
4. Execute the SQL script.

This will create the required database and tables.

### Step 4: Configure Database Connection

Open:

`src/main/java/com/eauction/util/DB.java`

The application uses the following database configuration:

- Database: `real_estate_auction`
- Host: `localhost`
- Port: `3306`
- Username: `root`
- Password: Read from the `DB_PASSWORD` environment variable.

On Windows PowerShell, set your local database password before starting Tomcat:

```powershell
$env:DB_PASSWORD="YOUR_LOCAL_MYSQL_PASSWORD"
```

Use your own MySQL password. Never publish your actual password in the repository.

### Step 5: Build the Application

Open the terminal inside the `RealEstateEAuction` folder and execute:

```bash
mvn clean package
```

After a successful build, Maven generates:

`target/real-estate-eauction.war`

### Step 6: Deploy on Apache Tomcat

1. Copy the generated WAR file.
2. Paste it into the Tomcat `webapps` folder.
3. Start the Tomcat server.
4. Open the application in your browser.

Application URL:

`http://localhost:8080/real-estate-eauction/`

## 9. Administrator Account Setup

To create an administrator account:

1. Register a normal user through the application.
2. Open MySQL Workbench.
3. Execute the following SQL query after replacing the email address:

```sql
UPDATE users
SET role = 'ADMIN'
WHERE email = 'admin@example.com';
```

4. Log out and log in again.

The administrator dashboard will provide the available administrative options.

## 10. Suggested System Demonstration

The following workflow can be used to demonstrate the application:

1. Register a seller account.
2. Log in as a seller.
3. Submit a property.
4. Log in using an administrator account.
5. Approve or reject the submitted property.
6. Schedule an auction for an approved property.
7. Register or log in as a buyer.
8. Browse available properties and auctions.
9. Place a valid bid.
10. Verify the current highest bid.

## 11. Project Limitations

The current academic implementation focuses on the main property management and auction workflows.

The following features are not implemented in the current version:

- Online payment processing.
- Legal document verification.
- Email and SMS delivery.
- Property image uploading.
- Full notification delivery.

The application is intended for academic demonstration and has not been independently security-audited.

## 12. Team Members

**Team Name:** KBN Squad

| Team Member | Student ID |
|---|---|
| Kalsoom Naz | 023-25-0526 |
| Binish Fatima | 023-24-0205 |
| Maria Soomro | 023-25-0220 |

All three members contributed to project development, documentation, testing, and presentation, with responsibilities distributed equally.

## 13. Project Documentation

The complete project package includes:

- Software Requirements and Design Documentation.
- Working Application Source Code.
- Database Schema.
- Project Presentation.
- Individual Contribution Statement.
- README Installation and Execution Guide.

## 14. Conclusion

EstateBid provides a centralized web-based platform for managing real estate property listings and online auctions. By combining Java, JSP, Servlets, JDBC, and MySQL, the project demonstrates the practical implementation of software engineering concepts, database connectivity, role-based access, property management, and auction-based bidding.

---

**Project:** Advanced Secure E-Auction Based Real Estate Portal  
**Team:** KBN Squad  
**Course:** Software Engineering
