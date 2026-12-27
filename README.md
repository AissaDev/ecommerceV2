# ecommerceV2

A legacy Java web application prototype for e-commerce administration. The source includes Spring MVC controllers for the home page, login, product administration and category administration, together with JPA/Hibernate entities for products, categories, users, customers, carts and orders.

## Technology

- Java source/target 1.6 as configured in the Maven project
- Maven WAR packaging
- Spring Framework 3.2.2, including Spring MVC
- Hibernate 3.6 and JPA
- JSP, Servlet API 2.5 and JSTL
- MySQL Connector/J 5.1.6
- Spring Security 3.2

## Main areas

- `/adminCat`: category listing, creation, update, deletion and category-photo handling
- `/adminProd`: product listing, creation, update, deletion and product-photo handling
- `/login`: login view route
- `net.sid.eco.entities`: domain entities for catalogue, users, cart and order concepts

## Build

The Maven project is nested under `ecommerceV2/`:

```bash
cd ecommerceV2
mvn package
```

The POM targets Java 6 and uses older framework and library versions. A compatible legacy JDK/toolchain may be required; successful builds on current JDKs have not been verified.

## Security and maintenance note

This is a historical prototype, not a production-ready e-commerce platform. Its dependencies are significantly outdated and should be upgraded and security-reviewed before any deployment or exposure to untrusted users. The README documents the existing code; it does not imply that checkout, payment processing or a complete authentication flow is implemented.
