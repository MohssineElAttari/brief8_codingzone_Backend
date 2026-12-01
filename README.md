# Coding Zone — online technical tests (Java EE)

Web platform where staff create technical tests and question banks, assign them to students, and students take the tests online and get their score and report.

![Java EE](https://img.shields.io/badge/Java%20EE-Servlets%20%2F%20JSP-orange) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-JDBC-4169E1)

Case study: https://m-elattari.com/en/projects/tech-tests/ · Front end: [brief9_codingzone_FrontEnd](https://github.com/MohssineElAttari/brief9_codingzone_FrontEnd)

## Features

- Staff: manage questions and tests, assign a test to students, dashboard and reports
- Students: start a test, answer, see the score
- Email notifications (JavaMail)

## Architecture

DAO pattern (`DaoFactory`, `*DaoImpl`) over JDBC, Servlets as controllers, JSP views.

## Configuration

Mail credentials are read from `MAIL_USERNAME` and `MAIL_PASSWORD` environment variables.

## Author

**Mohssine Elattari** — Full Stack Java (Spring Boot) & Angular developer, Casablanca.
[Portfolio](https://m-elattari.com/en/) · [LinkedIn](https://www.linkedin.com/in/mohssine-elattari-6b3876231/) · contact@m-elattari.com
