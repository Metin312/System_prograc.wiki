Docker and Networking
A) Docker Configuration
The application uses a custom Docker image based on Ubuntu 22.04. The Dockerfile installs the C++ compiler, CMake and libpqxx dependencies required to build the application.
B) Containers
The system consists of two containers:
- sis_app: Runs the C++ application.
- sis_postgres: Runs the PostgreSQL database using postgres:latest.
C) Docker Networking
A private bridge network named sis_network enables communication between the application and database containers.

The application connects to PostgreSQL using the database container name as its hostname.
D) Persistent Storage
The sis_data_v19 named volume preserves database records independently of the container lifecycle.
E) Container Initialization
The database schema is initialized using database/init.sql.

The pg_isready command verifies database readiness before starting the application.
F) Container Management
All containers, networks and volumes are managed through Bash scripts and Docker commands without using Docker Compose.