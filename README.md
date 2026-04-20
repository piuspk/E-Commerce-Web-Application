# E-Commerce Web Application

A full-stack e-commerce platform built with Java Spring Boot, featuring product management, customer handling, and a dedicated admin dashboard.

## What I Built
- Configured Hibernate ORM so database and tables auto-create on project startup
- Structured codebase into reusable Service and DAO layers for clean separation of logic
- Fixed bugs related to product image rendering and security configuration
- Ensured compatibility with both IntelliJ IDEA and Eclipse IDEs

## Getting Started

1. Clone the repository
2. Open in IntelliJ IDEA (recommended) or Eclipse as a Maven project
3. Navigate to the `JtProject` directory
4. Set up your database credentials in `application.properties`:

```properties
db.url=jdbc:mysql://localhost:3306/ecommjava?createDatabaseIfNotExist=true
db.username=your_username
db.password=your_password
```

5. Run `JtSpringProjectApplication.java`
6. Open `http://localhost:8080/` in your browser

**Default credentials after running `basedata.sql`:**
- Admin → username: `admin` / password: `123`
- User → username: `lisa` / password: `765`

## Project Structure

- **Controller** — Handles endpoints and passes data to views via `ModelAndView`
- **Service** — Contains reusable business logic shared across the project
- **DAO** — Manages all direct database interactions

## Endpoints

| Route | Description |
|-------|-------------|
| `/` | Home page |
| `/register` | User registration |
| `/admin/products` | Manage products |
| `/admin/customers` | Manage customers |
| `/admin/categories` | Manage categories |
| `/admin/Dashboard` | Admin dashboard |

## Tech Stack

Java · Spring Boot · Spring MVC · Hibernate · MySQL · JSP · Maven
