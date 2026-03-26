# Java Projects Portfolio

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![OOP](https://img.shields.io/badge/OOP-Principles-blue?style=for-the-badge) ![Projects](https://img.shields.io/badge/Projects-12-green?style=for-the-badge)

A comprehensive collection of 12 Java applications demonstrating various OOP principles, design patterns, and software engineering practices across different domains including finance, management, entertainment, and infrastructure.

## Table of Contents

- [Project Overview](#project-overview)
- [Projects by Category](#projects-by-category)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Project Details](#project-details)
- [About the Author](#about-the-author)
- [Contributing](#contributing)
- [License](#license)

## Project Overview

This repository contains 12 individual Java projects, each focusing on different aspects of software development:

| Category | Number of Projects | Examples |
|----------|-------------------|----------|
| Financial Applications | 5 | Banking, Mortgage Calculator, Personal Finance Manager |
| Management Systems | 4 | Task Management, Student Database, Email App, Vehicle App |
| Entertainment & Utilities | 2 | Song Playlist, Pizza Bill Generator |
| Infrastructure | 1 | Telephone System |

## Projects by Category

### Financial Applications
- **Banking Application**: Desktop banking system with GUI for account management, transactions, and database integration.
- **Currency Converter**: Web-based currency conversion with real-time rates and CI/CD support.
- **Mortgage Calculator**: Advanced calculator with amortization schedules and loan comparisons.
- **Personal Finance Manager**: Transaction tracking with validation and category management.
- **School Management System**: Educational finance tracking for students and teachers.

### Management Systems
- **Task Management System**: Comprehensive task tracking with priorities, due dates, and filtering.
- **Student Database App**: Student enrollment and tuition management system.
- **Email Application**: Company email generator with department-based customization.
- **Vehicle Application**: Fleet management with speed and direction controls.

### Entertainment & Utilities
- **Song Playlist Application**: Music management with albums, playlists, and playback controls.
- **Pizza Bill Generator**: OOP demonstration with customizable pizza orders and billing.

### Infrastructure
- **Telephone System**: Polymorphic phone system simulator with mobile and desk phone implementations.

## Technologies Used

### Core Technologies
- **Java**: JDK 8-17+ (primary language)
- **Build Tools**: Maven, Gradle
- **Version Control**: Git

### Frameworks & Libraries
- **GUI**: Swing, JOptionPane
- **Web**: JSP, Servlets, Apache Tomcat
- **Database**: JDBC, SQL
- **Utilities**: Apache Commons Math, Jackson (JSON), JUnit
- **Collections**: ArrayList, LinkedList, HashMap

### Development Practices
- Object-Oriented Programming (OOP)
- Design Patterns (Factory, Strategy, Observer)
- Data Structures and Algorithms
- Error Handling and Validation
- Unit Testing

## Getting Started

### Prerequisites
- **Java JDK**: 8 or higher (JDK 17 recommended)
- **Build Tools**: Maven or Gradle (for applicable projects)
- **Web Server**: Apache Tomcat 9+ (for web applications)
- **Database**: MySQL or similar (for database projects)
- **IDE**: VS Code, IntelliJ IDEA, or Eclipse

### Running Individual Projects

Each project folder contains its own README.md with specific setup instructions. Here are general guidelines by project type:

#### Console Applications (Command-Line Interface)
Most projects fall into this category. Setup steps:
1. Navigate to the project directory
2. Compile Java files: `javac *.java`
3. Run the main class: `java Main` (replace `Main` with the actual main class name)

**Example for Email Application:**
```bash
cd "Email Application"
javac Email.java EmailApp.java
java EmailApp
```

#### GUI Applications (Swing-based)
Projects with graphical interfaces require display support:
1. Ensure you have a desktop environment
2. Compile and run as above
3. The GUI window will open automatically

**Example for Banking Application:**
```bash
cd "Banking Application"
javac BankAccount.java BankAccountGUI.java
java BankAccountGUI
```

#### Web Applications (JSP/Servlets)
Require Tomcat server setup:
1. Install Apache Tomcat
2. Build the project: `mvn clean package` (if Maven-based)
3. Deploy the generated .war file to Tomcat's webapps directory
4. Start Tomcat server
5. Access via browser: `http://localhost:8080/project-name`

**Example for Currency Converter:**
```bash
cd "Currency Converter"
mvn clean package
# Copy target/*.war to Tomcat webapps
# Start Tomcat and visit http://localhost:8080/currency-converter
```

#### Database Projects
Additional setup required:
1. Set up a database (MySQL/PostgreSQL)
2. Run provided SQL scripts to create tables
3. Update database connection strings in code
4. Ensure JDBC drivers are in classpath

**Example for Banking Application (with database):**
```bash
# Set up MySQL database
mysql -u root -p < DatabaseConnectivity/tables.sql
# Update connection details in DatabaseConnection.java
javac *.java
java BankAccountGUI
```

## Project Details

### 1. Banking Application
![Intermediate](https://img.shields.io/badge/Level-Intermediate-yellow)  
**Location**: `Banking Application/`  
**Main Classes**: `BankAccount.java`, `BankAccountGUI.java`  
**Features**: Account management, transactions, database connectivity  
**Tech**: Swing GUI, JDBC

### 2. Currency Converter
![Intermediate](https://img.shields.io/badge/Level-Intermediate-yellow)  
**Location**: `Currency Converter/`  
**Main Files**: `index.jsp`, `pom.xml`  
**Features**: Real-time currency conversion, web interface  
**Tech**: JSP, Maven, Tomcat

### 3. Email Application
![Beginner](https://img.shields.io/badge/Level-Beginner-green)  
**Location**: `Email Application/`  
**Main Classes**: `Email.java`, `EmailApp.java`  
**Features**: Automated email generation, department selection  
**Tech**: Core Java, OOP

### 4. Mortgage Calculator
![Intermediate](https://img.shields.io/badge/Level-Intermediate-yellow)  
**Location**: `Mortgage Calculator/`  
**Main File**: `mortgageCalculator.java`  
**Features**: Payment calculation, amortization schedules  
**Tech**: Java, Maven, Apache Commons Math

### 5. Personal Finance Manager
![Intermediate](https://img.shields.io/badge/Level-Intermediate-yellow)  
**Location**: `Personal Finance Manager/`  
**Main Classes**: `FinanceApp.java`, `TransactionManager.java`  
**Features**: Transaction tracking, validation, summaries  
**Tech**: Collections Framework, OOP

### 6. Pizza Bill Generator
![Beginner](https://img.shields.io/badge/Level-Beginner-green)  
**Location**: `Pizza Bill Generator/`  
**Main Classes**: `Pizza.java`, `DeluxPizza.java`  
**Features**: Customizable pizza orders, inheritance demo  
**Tech**: OOP, Enums

### 7. School Management System
![Intermediate](https://img.shields.io/badge/Level-Intermediate-yellow)  
**Location**: `School Management System/`  
**Main Classes**: `School.java`, `Student.java`, `Teacher.java`  
**Features**: Fee tracking, salary management  
**Tech**: Collections, OOP

### 8. Song Playlist Application
![Intermediate](https://img.shields.io/badge/Level-Intermediate-yellow)  
**Location**: `Songplaylist Application/`  
**Main Classes**: `Album.java`, `Song.java`  
**Features**: Album management, playlist navigation  
**Tech**: Collections, Stream API

### 9. Student Database App
![Beginner](https://img.shields.io/badge/Level-Beginner-green)  
**Location**: `Student Database App/`  
**Main Classes**: `Student.java`, `StudentDatabaseApp.java`  
**Features**: Enrollment, tuition payment tracking  
**Tech**: Collections, Validation

### 10. Task Management System
![Intermediate](https://img.shields.io/badge/Level-Intermediate-yellow)  
**Location**: `Task Management System/`  
**Main Classes**: `Task.java`, `TaskManager.java`  
**Features**: CRUD operations, filtering, priorities  
**Tech**: Collections, OOP

### 11. Telephone System
![Intermediate](https://img.shields.io/badge/Level-Intermediate-yellow)  
**Location**: `Telephone System/`  
**Main Classes**: `Telephone.java`, `MobilePhone.java`  
**Features**: Polymorphic phone operations  
**Tech**: Interfaces, Polymorphism

### 12. Vehicle Application
![Beginner](https://img.shields.io/badge/Level-Beginner-green)  
**Location**: `Vehicle App/`  
**Main Classes**: `Vehicle.java`, `Car.java`  
**Features**: Vehicle control, fleet management  
**Tech**: OOP, Inheritance

## Learning Outcomes

These projects demonstrate:
- ✅ Java fundamentals and advanced concepts
- ✅ Software architecture and design patterns
- ✅ Database integration and SQL
- ✅ GUI development with Swing
- ✅ Web applications with JSP/Servlets
- ✅ Testing and debugging techniques
- ✅ Clean code principles and documentation

## About the Author

This Java Projects Portfolio showcases a comprehensive collection of applications built to demonstrate proficiency in Java development, object-oriented programming, and software engineering best practices. Each project represents hands-on experience with different aspects of Java programming, from basic console applications to complex GUI systems and web applications.

The portfolio covers essential Java concepts including:
- Core Java fundamentals
- Object-oriented design patterns
- Data structures and algorithms
- GUI development with Swing
- Web development with JSP/Servlets
- Database integration
- Unit testing and validation

These projects serve as both learning exercises and practical examples of Java application development across various domains.

## Contributing

This is a portfolio collection. Each project is self-contained and can be improved independently. If you'd like to contribute improvements or additional features to any project:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

Please ensure any contributions maintain the educational value and code quality of the original projects.

## License

Each project may have its own license. Check individual project folders for license information.