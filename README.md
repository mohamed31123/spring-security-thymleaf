# Spring Security + Thymeleaf Demo

This project is a simple web application built with **Spring Boot**, **Spring Security**, and **Thymeleaf**.
It demonstrates how to implement authentication and role-based authorization in a Spring MVC application.

The application provides a secure login system and separates access between **User** and **Admin** roles.

---

## Features

* User authentication using Spring Security
* Role-based access control
* Secure login and logout
* Thymeleaf templates for the user interface
* Protected pages for different roles
* Simple navigation between dashboards

---

## Technologies Used

* Java
* Spring Boot
* Spring Security
* Thymeleaf
* Maven
* HTML / CSS

Spring Security handles authentication and authorization for web applications, protecting routes and controlling access depending on user roles. ([Baeldung on Kotlin][1])

Thymeleaf is a server-side Java template engine commonly used with Spring MVC to generate dynamic HTML pages. ([Wikipédia][2])

---

## Project Structure

```
src
 ├── main
 │   ├── java
 │   │   └── ma.fstg.security.springthymleaf
 │   │        ├── config
 │   │        ├── controller
 │   │        ├── entities
 │   │        └── repositories
 │   │
 │   └── resources
 │        ├── templates
 │        │     ├── login.html
 │        │     ├── home.html
 │        │     ├── user-dashboard.html
 │        │     └── admin-dashboard.html
 │        └── application.properties
```

---


## Video demo : 



Uploading 2026-03-22 23-43-23(1).mp4…


## Application Pages

| Page               | Description                        |
| ------------------ | ---------------------------------- |
| `/login`           | Authentication page                |
| `/home`            | Main page after login              |
| `/user/dashboard`  | Accessible to USER and ADMIN roles |
| `/admin/dashboard` | Accessible only to ADMIN role      |

---

## How to Run the Project

1. Clone the repository

```
git clone https://github.com/mohamed31123/spring-security-thymleaf.git
```

2. Navigate to the project folder

```
cd spring-security-thymleaf
```

3. Run the application

```
mvn spring-boot:run
```

4. Open your browser

```
http://localhost:8080
```

---

## Authentication Flow

1. The user accesses the login page.
2. Credentials are submitted to Spring Security.
3. If authentication succeeds, the user is redirected to the main page.
4. Access to dashboards depends on the assigned role.

---

## Author

**Mohamed Eddinari**

GitHub:
https://github.com/mohamed31123

---

## License

This project is for educational purposes.

## @Auteur : Eddinari mohamed
