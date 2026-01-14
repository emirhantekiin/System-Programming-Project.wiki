**Week 2 – Docker Compose & PostgreSQL**

**Objective**

The main objective of Week 2 was to integrate Docker Compose and PostgreSQL into the project in order to build a multi-container system. This week focused on setting up a database container and preparing the infrastructure required for communication between the application and the database.

**Activities Performed**

Docker Compose configuration was created to manage multiple containers within a single environment.

A PostgreSQL container was added as the database layer of the system.

Environment variables such as database name, username, and password were defined securely in the Docker Compose file.

Port mapping was configured to allow external access to the PostgreSQL service when necessary.

Volume mapping was implemented to ensure data persistence, preventing data loss when containers are stopped or restarted.

Container dependency management was handled using the depends_on directive.

**Team Contribution Analysis**

During Week 2, Emirhan Tekin handled GitHub updates and task tracking, Hasan Yiğit Kılınç focused on Docker Compose and PostgreSQL container setup, and Şevin Yağcı prepared the C++ application for database integration.

**Outcome**

At the end of this week, the PostgreSQL database was successfully running inside a Docker container and managed via Docker Compose. The system architecture was prepared for the next phase, where the C++ application will establish a connection to the database and perform database operations.

**Conclusion**

Week 2 established a solid backend foundation for the project. By containerizing PostgreSQL and orchestrating services with Docker Compose, the project became more modular, scalable, and closer to a real-world distributed system architecture.