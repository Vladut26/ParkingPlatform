# iPark - Parking Reservation Platform

iPark is a professional parking management system designed to streamline the process of finding and booking parking spaces. Built with a focus on stability and security, the platform utilizes the Java Spring Boot ecosystem to provide a seamless user experience.

---

## Technical Specifications

### Architecture and Core Technologies
The application is built on a **Layered Architecture** and follows a modular **monolithic web application** model.

* **Server-Side Rendering (SSR):** The system serves dynamic content directly from the server, ensuring a clear separation of concerns.
* **Presentation Layer (Client):** Built using **HTML5** and **Thymeleaf** for dynamic data injection and component reusability through Fragments.
    * Visual styling is managed via **CSS3** utilizing **Flexbox and Grid** for a responsive, "Mobile-First" approach.
    * Client-side logic and DOM manipulation are handled by lightweight **JavaScript**.
* **Application Layer (Spring Boot):** **Spring MVC Controllers** manage HTTP requests and data transport.
    * **Dependency Injection (IoC)** ensures a loosely coupled and testable codebase.
    * **Session Management** is handled via **HttpSession** to persist user authentication.
* **Data Access and Storage:** **Spring Data JPA** and **Hibernate (ORM)** abstract database interactions.
    * **H2 Database (In-Memory)** is used for rapid development and data persistence during server runtime.
* **Integrations:**
    * **Stripe API** for secure, event-driven payment processing.
    * **Webhooks** are utilized for asynchronous transaction confirmation and signature verification.

---

### Design Patterns
The project implements several industry-standard design patterns to ensure maintainability and scalability:

1. **Specification Pattern:** Used to decouple business rules from database queries, allowing for dynamic filtering (e.g., finding zones with available spaces).
2. **Repository Pattern:** Creates an abstraction layer between the business logic and the data source, reducing repetitive SQL code.
3. **Singleton Pattern:** Managed by the Spring Container to ensure that services and controllers are instantiated only once, optimizing resource usage.
4. **Builder Pattern:** Employed for complex object configuration, specifically when initiating Stripe payment sessions.
5. **Model-View-Controller (MVC):** The fundamental architecture that separates data (Model), presentation (View), and logic (Controller).

---