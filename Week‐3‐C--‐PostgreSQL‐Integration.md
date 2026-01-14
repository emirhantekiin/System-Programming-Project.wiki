**Week 3 – C++ PostgreSQL Integration**

**Objective**

The objective of Week 3 was to integrate the C++ application with the PostgreSQL database running inside a Docker container. This week focused on establishing a database connection from the application layer and preparing the system for database-driven operations.

**Activities Performed**

PostgreSQL client library support was added to the C++ environment.

Database connection parameters (host, port, database name, username, and password) were configured to match the Docker Compose setup.

A basic C++ database connection logic was implemented to verify successful communication with the PostgreSQL container.

Connection testing was performed to ensure the application could access the database service correctly.

Error handling mechanisms were added to detect and report connection failures.

Container startup order was validated to ensure the database service was available before the application attempted to connect.

**Team Contribution Analysis**

During Week 3, Emirhan Tekin managed GitHub updates and documentation, Hasan Yiğit Kılınç supported Docker-related configuration and container coordination, and Şevin Yağcı implemented and tested the C++–PostgreSQL database connection.

**Outcome**

By the end of Week 3, the C++ application was able to successfully establish a connection to the PostgreSQL database. This confirmed that the application and database containers could communicate reliably within the Docker environment.

**Conclusion**

Week 3 marked a critical milestone in the project by bridging the application and database layers. With a stable C++–PostgreSQL connection in place, the project was ready for implementing full CRUD operations in the final phase.