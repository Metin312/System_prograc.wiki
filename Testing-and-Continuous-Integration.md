A) Unit Testing
Seven unit tests verify the Student class, student ID validation, email validation and text validation.

B) Integration Testing
Seven integration tests verify database connectivity, CRUD operations, duplicate student rejection and transaction integrity.

C) Testing Environment
The test.sh script creates an isolated Docker network and PostgreSQL container to execute tests without affecting the main database.
Temporary testing resources are removed through a cleanup mechanism.

D) Continuous Integration
GitHub Actions automatically executes the following operations:
Repository checkout.
Docker availability verification.
ShellCheck installation.
Bash script validation.
Application compilation.
Unit and integration testing.

E) Test Results
All seven unit tests and seven integration tests passed successfully during local PostgreSQL 19 compatibility testing.

F) Build Configuration
CMake and CTest are used to compile the application and execute automated tests.

G) Workflow Configuration
The continuous integration workflow is defined in .github/workflows/ci.yml and supports the main, develop and feature branches.