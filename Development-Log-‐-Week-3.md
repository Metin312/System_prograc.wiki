Week 3 — Application Development and Testing
A) C++ Database Integration
The libpqxx library was integrated into the C++ application to establish communication with PostgreSQL.

B) CRUD Operations
Four student management operations were implemented:

- Create — Add new student records.
- Read — List existing student records.
- Update — Modify student information.
- Delete — Remove student records.

Parameterized SQL queries and database transactions were implemented to improve security and data integrity.

 C) Validation and Error Handling
Input validation was implemented for student IDs, names, departments and email addresses.
Exception handling and timestamped logging were added to improve reliability and troubleshooting.

 D) Automated Testing
Seven unit tests and seven integration tests were implemented.
All 14 tests passed during local verification.

E) Continuous Integration
GitHub Actions was configured to build the application, validate Bash scripts using ShellCheck and execute automated tests.

F) Documentation and Distribution
README.md, INSTALL.md and MANUAL.md were prepared.
The application image was published to Docker Hub with v1.0 and latest tags.

G) Final Compatibility Improvements
The development branch was standardized to develop.
PostgreSQL was upgraded from version 14 to version 19 using the postgres:latest image. The previous database volume was preserved, and the updated configuration passed local automated tests.

Documentation Note
This entry is a retrospective summary of the third development phase, documented on December 16, 2026.