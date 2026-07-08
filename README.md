Loan Management System (Java OOP POC)
Project Overview

The Loan Management System is a Core Java console application developed to demonstrate Object-Oriented Programming concepts such as Inheritance, Interfaces, Method Reuse, Regular Expressions, Business Logic, and User Input Handling.

The application validates customer details, checks loan eligibility based on predefined business rules, calculates the Rate of Interest (ROI), and displays customer address information.

This project is intended as a Proof of Concept (POC) for Java interview preparation.

Technologies Used
Java 17/21
Eclipse IDE
OOP Concepts
Scanner Class
Regular Expressions (Regex)
Method Reusability
Inheritance
Interface
Conditional Statements
Project Structure
com.oops.inheritance

│
├── Loan.java                // Interface
├── LoanImpl.java            // Common implementation
├── HomeLoan.java            // Home Loan Module
└── PersonalLoan.java        // Personal Loan Module
OOP Concepts Covered
1. Interface
Loan.java

Acts as the Software Requirement Specification (SRS).

Contains all common service declarations.

String getAddressDetails();

boolean isPhoneValid();

boolean isAadharValid();

boolean isPANValid();

double getCustomerSalary();

int getCibiScore();

int ageInfo();

double getROI();

Concept:

Abstraction
Loose Coupling
Contract Based Programming
2. Inheritance
HomeLoan extends LoanImpl

PersonalLoan extends LoanImpl

Both loan modules inherit all common methods from LoanImpl.

Advantages

Code Reusability
Less Code Duplication
Easy Maintenance
3. Common Parent Class
LoanImpl

Contains reusable methods

Phone Validation
PAN Validation
Aadhaar Validation
Salary
Age
CIBIL Score
Address
Default ROI

Shared by multiple loan modules.

4. Business Logic

Each loan type has different eligibility rules.

Home Loan

Age

18 - 75

Minimum Salary

30000

ROI depends on

CIBIL Score
Personal Loan

Age

22 - 60

Minimum Salary

50000

ROI depends on

CIBIL Score
Validation Using Regex
Phone Number
[6-9][0-9]{9}

Example

9876543210
Aadhaar
[0-9]{12}

Example

123412341234
PAN
[A-Z]{5}[0-9]{4}[A-Z]

Example

ABCDE1234F
Business Flow
Start

↓

Validate Phone

↓

Validate Aadhaar

↓

Validate PAN

↓

Enter Salary

↓

Enter CIBIL Score

↓

Enter Age

↓

Check Eligibility

↓

Calculate ROI

↓

Collect Address

↓

Display Loan Details

↓

End
Concepts Demonstrated

✔ Interface

✔ Inheritance

✔ IS-A Relationship

✔ Method Reusability

✔ Business Logic

✔ Regex Validation

✔ Scanner Class

✔ Conditional Statements

✔ Nested if-else

✔ Method Calling

✔ Code Reusability

Sample Output
Welcome to Vcube Home Loan Banking

Enter Phone Number
9876543210

Enter Aadhaar
123412341234

Enter PAN
ABCDE1234F

Enter Salary
65000

Enter CIBIL
785

Enter Age
29

Congratulations!!
You are Eligible for Home Loan

Rate Of Interest : 7.5%

Address:
Flat-102,
KPHB,
Hyderabad,
Telangana,
India
Future Enhancements
JDBC Database Integration
Spring Boot REST APIs
Hibernate/JPA
MySQL
Exception Handling
Logging (SLF4J)
Spring Security + JWT
Unit Testing (JUnit)
Microservices
