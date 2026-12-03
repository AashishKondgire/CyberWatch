# CyberWatch -- Web Application Attack Detection and Prevention System

CyberWatch is a Java 21 and Spring Boot web application that monitors
HTTP requests, applies configurable attack-detection rules, records
security events, and provides dashboard views for reviewing attack
activity and security metrics.

The project includes detector components for common web-application
attack patterns, request-monitoring and rate-limiting filters,
IP-blocking services, REST endpoints, WebSocket configuration, and a
Thymeleaf-based dashboard.

> **Project status:** This README is based on the source files in the
> supplied `CyberWatch.zip`. It documents components present in the
> code; it does not independently certify that every detector or
> prevention feature has been fully tested or is suitable for production
> use.

## Features

-   HTTP request monitoring through a Spring servlet filter.
-   Rule-based attack detector components for:
    -   SQL Injection
    -   Cross-Site Scripting (XSS)
    -   Brute Force
    -   Command Injection
    -   Cross-Site Request Forgery (CSRF)
    -   Distributed Denial of Service (DDoS)-related activity
    -   File Upload attacks
    -   LDAP Injection
    -   Log Injection
    -   Server-Side Request Forgery (SSRF)
    -   XML External Entity (XXE)
-   Request-rate limiting filter (configured in code for 100 requests
    per client IP per minute).
-   IP and IP/User-Agent blocking services.
-   Attack log and security-metrics persistence using Spring Data JPA.
-   Dashboard pages for overview, attack activity, analytics, and
    settings.
-   WebSocket configuration for live dashboard communication.
-   REST endpoints for alerts, metrics, blocked IPs, system status, and
    administration.
-   OpenAPI / Swagger UI documentation.
-   Caffeine caching and Resilience4j components.

**Important runtime configuration:** The checked-in configuration sets
`security.detection.enable-real-blocking=false` by default. The
monitoring filter therefore runs in testing mode and does not enforce
the configured IP blocks as real request blocks. Review and test this
behavior before describing the application as actively blocking traffic.

## Technology Stack

  Area                                    Technology
  --------------------------------------- --------------------------------
  Language                                Java 21
  Backend framework                       Spring Boot 3.5.3
  Web layer                               Spring MVC
  Server-rendered UI                      Thymeleaf
  UI styling                              Tailwind CSS (loaded from CDN)
  Charts                                  ApexCharts (loaded from CDN)
  Icons                                   Font Awesome (loaded from CDN)
  Persistence                             Spring Data JPA / Hibernate
  Configured database                     MySQL
  Additional database driver dependency   PostgreSQL
  API documentation                       Springdoc OpenAPI / Swagger UI
  Real-time communication                 Spring WebSocket
  Monitoring                              Spring Boot Actuator
  Caching                                 Caffeine
  Resilience components                   Resilience4j
  Build tool                              Maven

## Project Structure

``` text
CyberWatch/
├── pom.xml
├── mvnw
├── mvnw.cmd
├── .mvn/
│   └── wrapper/
│       └── maven-wrapper.properties
└── src/
    ├── main/
    │   ├── java/org/cyberwatch/
    │   │   ├── CyberWatchApplication.java
    │   │   ├── config/        # Security, cache, detection, OpenAPI and WebSocket config
    │   │   ├── controller/    # Dashboard and REST controllers
    │   │   ├── detector/      # Attack detector implementations
    │   │   ├── filter/        # Request monitoring and rate limiting
    │   │   ├── model/         # AttackLog and SecurityMetrics entities
    │   │   ├── repository/    # Spring Data repositories
    │   │   ├── service/       # Detection, IP blocking, alert and metrics services
    │   │   └── util/          # Health indicator utilities
    │   └── resources/
    │       ├── application.properties
    │       ├── static/
    │       └── templates/
    │           ├── dashboard/
    │           └── error/
    └── test/
        └── java/org/cyberwatch/
```

## Prerequisites

-   JDK 21
-   MySQL Server
-   Maven (if you are not using the included Maven Wrapper)
-   Git (to clone the repository)

## Setup and Run

### 1. Clone the repository

``` bash
git clone https://github.com/AashishKondgire/CyberWatch.git
cd CyberWatch
```

### 2. Create the MySQL database

The supplied `application.properties` configures the application to
connect to a MySQL database named `BE_Project` on `localhost:3306`.

Create that database in MySQL, or change the JDBC URL to use a database
name of your choice.

### 3. Configure database credentials

Open:

``` text
src/main/resources/application.properties
```

Set the datasource URL, username, and password to match your local MySQL
installation.

**Security note:** Do not commit real database passwords or other
secrets. The supplied ZIP contains a local development username/password
in `application.properties`; replace these with environment-variable
placeholders or an untracked local configuration before publishing or
deploying the project. If any committed value is a real credential,
rotate it.

For example, you can change the datasource settings to use environment
variables:

``` properties
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/BE_Project?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Set `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` in your environment
before starting the application.

### 4. Build the project

Using Maven:

``` bash
mvn clean package
```

On Windows, the Maven Wrapper script is also included:

``` powershell
.\mvnw.cmd clean package
```

### 5. Run the application

Using Maven:

``` bash
mvn spring-boot:run
```

On Windows:

``` powershell
.\mvnw.cmd spring-boot:run
```

When the application starts, open:

-   Dashboard: `http://localhost:8080/dashboard`
-   Swagger UI: `http://localhost:8080/swagger-ui/index.html`
-   Actuator health: `http://localhost:8080/actuator/health`

The root URL (`http://localhost:8080/`) redirects to the dashboard.

## Main Application Pages

  Page                 Route
  -------------------- ------------------------
  Dashboard overview   `/dashboard`
  Attack analysis      `/dashboard/attacks`
  Security analytics   `/dashboard/analytics`
  Settings             `/dashboard/settings`

## API Endpoint Overview

The following routes are declared by the controllers in the supplied
source:

  ------------------------------------------------------------------------------------------
  Method                  Endpoint                                   Purpose
  ----------------------- ------------------------------------------ -----------------------
  GET                     `/api/attack/detect?payload=...`           Submit a payload to the
                                                                     attack detection
                                                                     endpoint

  GET                     `/api/attack/stream`                       Server-Sent Events
                                                                     attack stream

  GET                     `/api/attack/metrics`                      Attack metrics endpoint

  GET                     `/api/security/alerts`                     Retrieve recent
                                                                     security alerts

  GET                     `/api/security/alerts/type/{attackType}`   Filter alerts by attack
                                                                     type

  GET                     `/api/security/alerts/ip/{sourceIp}`       Filter alerts by source
                                                                     IP

  GET                     `/api/security/metrics`                    Retrieve security
                                                                     metrics

  GET                     `/api/security/metrics/hourly`             Hourly statistics

  GET                     `/api/security/metrics/severity`           Statistics grouped by
                                                                     severity

  GET                     `/api/security/trends`                     Attack trends

  GET                     `/api/security/status`                     System status

  GET                     `/api/security/blocked-ips`                Retrieve blocked IP
                                                                     information

  GET                     `/api/admin/blocking-status`               Read blocking status

  GET                     `/api/admin/system-info`                   Retrieve system
                                                                     information

  GET                     `/api/admin/stats`                         Retrieve administration
                                                                     statistics
  ------------------------------------------------------------------------------------------

Additional endpoints are available in the controller classes and are
documented in Swagger UI where exposed.

## Configuration and Security Considerations

This repository is an academic/development project and should not be
deployed directly to the public internet without a security review.

-   The supplied Spring Security configuration currently permits all
    requests (`anyRequest().permitAll()`), including the admin API route
    group.
-   CSRF protection is disabled in the supplied security configuration.
-   CORS is configured with a wildcard origin pattern.
-   Actuator endpoints are permitted by the supplied security
    configuration.
-   Real IP blocking is disabled by default through
    `security.detection.enable-real-blocking=false`.
-   The supplied JPA setting is
    `spring.jpa.hibernate.ddl-auto=create-drop`. This can create and
    drop database tables as the application starts and stops. Do not use
    this setting where database data must be retained; use a suitable
    development setting or managed schema migrations after reviewing the
    database.
-   Keep credentials, API keys, and environment-specific settings out of
    Git.

These settings should be reviewed and hardened before any real-world
deployment.

## Limitations

-   Rule-based and pattern-based detection depends on the rules
    implemented in the detector classes and may miss novel or obfuscated
    attacks.
-   False positives and false negatives are possible.
-   A detector class being present does not by itself demonstrate
    detection accuracy; validate each detector with controlled tests.
-   The default configuration runs IP blocking in testing mode.
-   The project is focused on web-application request monitoring, not
    comprehensive network-wide threat detection.

## Future Enhancements

-   Expand automated unit and integration tests for each detector.
-   Improve detection rules and add configurable thresholds.
-   Add authenticated and role-based access to dashboard and
    administrative APIs.
-   Harden CORS, CSRF, Actuator, and API security settings.
-   Add persistent schema migrations and safer database configuration.
-   Add alert integrations and exportable security reports.
-   Evaluate detection quality against a documented set of safe test
    cases.

## Developer

**Aashish Baburao Kondgire**

**Project:** CyberWatch -- Web Application Attack Detection and
Prevention System

------------------------------------------------------------------------

This project was developed for academic and learning purposes.
