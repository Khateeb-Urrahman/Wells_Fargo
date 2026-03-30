# WELLS FORGO - Spring Boot JPA Project

This is a simple Spring Boot project made to understand how JPA works in real applications. It shows how to create entities, connect them with relationships, and use validations properly.


## 📋 Features

* Uses JPA and Hibernate to manage database data
* Shows how different entities are connected
* Includes validation like email checking and required fields
* Uses H2 in-memory database for easy testing
* Spring Boot handles most configuration automatically

---

## 🏗️ Project Structure

```
WELLS FORGO/
├── src/main/java/
│   ├── com/example/wellsforgo/
│   │   └── WellsForgoApplication.java
│   └── entity/
│       ├── User.java
│       ├── Order.java
│       └── Product.java
├── src/main/resources/
│   └── application.properties
└── pom.xml
```


## Entities

### User

* Contains: id, name, email
* One user can have many orders
* Email must be valid and unique

### Order

* Contains: id, orderDate, user
* Each order belongs to one user
* One order can have multiple products

### Product

* Contains: id, name, price
* A product can be in many orders


## How to Run

### Requirements

* Java 11 or higher
* Maven installed

### Steps

1. Clone the project

   ```bash
   git clone <repository-url>
   cd "WELLS FORGO"
   ```

2. Install dependencies

   ```bash
   mvn clean install
   ```

3. Run the project

   ```bash
   mvn spring-boot:run
   ```

4. Open H2 database

   * Go to: http://localhost:8080/h2-console
   * JDBC URL: `jdbc:h2:mem:testdb`
   * Username: `sa`
   * Password: (leave empty)


## Configuration

* Database: H2 (temporary, resets every time)
* Tables are created automatically
* SQL queries are shown in console
* Runs on port 8080


## Database Tables

* USERS → stores user info
* PRODUCTS → stores product info
* ORDERS → stores order info
* ORDER_PRODUCT → connects orders and products


## What I Followed (Best Practices)

* Used proper JPA annotations like `@Entity`
* Connected tables using relationships
* Used lazy loading for better performance
* Added validation like required fields and email
* Wrote clean and readable code
* Avoided setting ID manually
* Structured project properly


## Technologies Used

* Java
* Spring Boot
* Spring Data JPA
* Hibernate
* H2 Database
* Maven


## Notes

* Data is not saved permanently (because H2 is in-memory)
* Tables are auto-created from code
* Good project to learn JPA basics


##  Author

This project is made for learning and practice of Spring Boot and JPA concepts.


## License

This project is only for educational use.
