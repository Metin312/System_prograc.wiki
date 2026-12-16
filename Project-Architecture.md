 System Architecture

A) Application Layer
The Student Information System is implemented in C++17. The command-line interface supports adding, listing, updating and deleting student records.

B) Database Layer
PostgreSQL stores student information. The C++ application communicates with the database through the libpqxx library using parameterized SQL queries and transactions.

C) Container Layer
The system uses two Docker containers:

- sis_app: Executes the C++ application.
- sis_postgres: Runs the PostgreSQL database.

Both containers communicate through the private sis_network Docker bridge network.
The sis_data_v19 named volume provides persistent database storage.

D) Automation Layer
Bash scripts manage container startup, shutdown, status inspection, database reset, automated testing and Docker Hub publishing.

E) Continuous Integration
GitHub Actions automatically validates Bash scripts using ShellCheck, builds the application and executes unit and integration tests.

F) Design Decisions

The application separates student representation, database operations, input validation and command-line processing into independent C++ components.
Docker Compose is not used. Container orchestration is implemented directly through Bash and Docker commands.