 Week 2 — Docker and Bash Automation
A) Docker Configuration
A custom Dockerfile was created for the C++ application, including the required compiler, CMake and libpqxx dependencies.

B) Container Networking
A private Docker bridge network named sis_network was established to enable communication between the application and PostgreSQL containers.

C) Persistent Storage
A named Docker volume was configured to preserve database records after container removal and recreation.

D) Bash Automation
The following management scripts were implemented:

- start.sh — Initializes and starts the system.
- stop.sh — Stops and removes containers.
- status.sh — Displays system resource information.
- reset.sh — Resets database storage after confirmation.
- push.sh — Publishes the application image to Docker Hub.

E) Environment Configuration
Database credentials were separated from the source code using a local .env file. An .env.example template was provided for installation.

F) Challenges and Solutions
Docker image downloads initially failed because of DNS configuration problems inside the virtual machine. Network troubleshooting resolved the connectivity issue.

Database readiness checks were implemented using pg_isready.
G) Outcome
The containerized infrastructure and Bash automation were established without using Docker Compose.

Documentation Note
This entry is a retrospective summary of the second development phase, documented on December 16, 2026.