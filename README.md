# 🛡️ CyberWatch – Web Application Attack Detection and Prevention System

## 📌 Project Overview

CyberWatch is a Java-based web application security system designed to detect, prevent, and monitor common web application attacks in real time.

The system analyzes incoming HTTP requests using rule-based detection techniques and pattern matching to identify potentially malicious activities. It provides security mechanisms such as IP blocking, request filtering, and attack monitoring to help protect web applications against common security threats.

CyberWatch aims to provide a lightweight, affordable, and easy-to-integrate security solution for web applications.

## 🎯 Objectives

- Detect common web application attacks in real time.
- Analyze incoming HTTP requests, parameters, headers, and query strings.
- Identify malicious patterns using rule-based detection and regular expressions.
- Prevent suspicious requests through request filtering and IP blocking.
- Monitor security events and maintain attack logs.
- Provide a centralized dashboard for security monitoring and analysis.

## ✨ Key Features

- **Real-Time Request Monitoring:** Monitors incoming HTTP requests and analyzes suspicious activities.
- **SQL Injection Detection:** Identifies potentially malicious SQL injection patterns.
- **Cross-Site Scripting (XSS) Detection:** Detects suspicious scripts and injection attempts.
- **Brute Force Detection:** Identifies repeated failed login attempts.
- **Command Injection Detection:** Detects potentially dangerous operating system commands.
- **CSRF Detection:** Identifies suspicious cross-site request forgery patterns.
- **SSRF Detection:** Identifies potentially malicious server-side request patterns.
- **XXE Detection:** Detects suspicious XML external entity payloads.
- **LDAP Injection Detection:** Identifies potentially malicious LDAP query patterns.
- **File Upload Attack Detection:** Checks for suspicious file upload activity.
- **DDoS-Related Request Monitoring:** Identifies suspicious request patterns and excessive request activity.
- **IP Blocking:** Blocks identified malicious client IP addresses.
- **Request Filtering:** Filters suspicious HTTP requests.
- **Attack Logging:** Maintains records of detected security events.
- **Security Dashboard:** Displays attack logs, severity levels, and security analytics.

## 🛠️ Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, Bootstrap |
| Backend | Java |
| Framework | Spring Boot |
| API | REST API |
| Database | MySQL |
| Database Tool | MySQL Workbench |
| IDE | IntelliJ IDEA Community Edition |
| Build Tool | Maven |
| Detection Technique | Rule-Based Detection and Regex Pattern Matching |

## 🏗️ System Architecture

CyberWatch follows a layered architecture consisting of request monitoring, attack detection, prevention, database management, and dashboard visualization.

```text
        Incoming HTTP Requests
                  |
                  v
        Request Monitoring
                  |
                  v
         Attack Detection
                  |
          +-------+-------+
          |               |
          v               v
    Safe Request    Malicious Request
          |               |
          v               v
    Allow Request    Prevention System
                          |
                  +-------+-------+
                  |               |
                  v               v
              IP Blocking    Request Filtering
                  |
                  v
             Attack Logging
                  |
                  v
             MySQL Database
                  |
                  v
           Security Dashboard
```

## 🔍 Supported Attack Types

CyberWatch focuses on detecting the following web application attacks:

1. SQL Injection (SQLi)
2. Cross-Site Scripting (XSS)
3. Brute Force Attacks
4. Command Injection
5. Cross-Site Request Forgery (CSRF)
6. Server-Side Request Forgery (SSRF)
7. Distributed Denial of Service (DDoS)-related activity
8. File Upload Attacks
9. XML External Entity (XXE) Attacks
10. LDAP Injection

## ⚙️ Detection Methodology

CyberWatch uses a rule-based detection approach.

The system analyzes incoming HTTP requests and compares request data against predefined security rules and regular expression patterns.

When suspicious activity is identified:

1. The incoming request is analyzed.
2. Detection rules are applied.
3. Suspicious patterns are identified.
4. A severity level is assigned.
5. Appropriate prevention mechanisms are applied.
6. The security event is recorded in the database.
7. Attack information is displayed on the dashboard.

**Note:** CyberWatch uses rule-based detection rather than machine learning.

## 🚀 Installation and Setup

### Prerequisites

Make sure you have installed:

- Java JDK 21
- IntelliJ IDEA
- MySQL Server
- MySQL Workbench
- Maven

### Step 1: Clone the Repository

```bash
git clone https://github.com/AashishKondgire/CyberWatch.git
```

### Step 2: Open the Project

Open the cloned project folder in IntelliJ IDEA.

### Step 3: Configure MySQL Database

1. Start your MySQL Server.
2. Create the required database.
3. Update the database connection settings in your application's configuration file.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/your_database
spring.datasource.username=your_username
spring.datasource.password=your_password
```

Replace the database name and credentials with your actual configuration.

### Step 4: Build the Project

Open the terminal inside the project directory and execute:

```bash
mvn clean install
```

### Step 5: Run the Application

Run the Spring Boot main application class from IntelliJ IDEA or use:

```bash
mvn spring-boot:run
```

### Step 6: Access the Application

Open your browser and navigate to:

```text
http://localhost:8080
```

The application will be available if the server starts successfully and the configured routes are accessible.

## 📂 Project Structure

The project is organized into frontend, backend, detection, security, and database-related components.

```text
CyberWatch/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── ... (Java source code)
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
├── .gitignore
└── README.md
```

*The actual package and folder structure may differ depending on the implementation.*

## ⚠️ Limitations

- Rule-based detection may not identify unknown or zero-day attacks.
- Sophisticated attacks may bypass predefined detection patterns.
- False positives and false negatives may occur.
- Detection accuracy depends on the quality and coverage of predefined security rules.
- The system focuses on web application attacks rather than complete network-wide security monitoring.

## 🔮 Future Enhancements

- Integration of machine learning techniques for advanced attack detection.
- Improved detection accuracy with adaptive security rules.
- Advanced IP reputation and threat intelligence integration.
- Enhanced real-time monitoring and alert notifications.
- Detailed security reports and analytics.
- Integration with additional web application security tools.

## 👨‍💻 Developer

**Aashish Baburao Kondgire**

Project: CyberWatch – Web Application Attack Detection and Prevention System

Technology: Java Full Stack Development

## 📄 License

This project is developed for academic and educational purposes.