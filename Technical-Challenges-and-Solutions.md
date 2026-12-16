A) GitHub Authentication
GitHub initially rejected repository pushes because of insufficient Personal Access Token permissions.
The issue was resolved by configuring the required repository and workflow permissions.

B) Virtual Machine Connectivity
Network and DNS configuration problems prevented Docker image downloads.
Connectivity was restored through network troubleshooting and DNS configuration.

C) Database Schema Compatibility
The initial database schema was revised to support all required student attributes and unique student identifiers.

D) Database Readiness
The application could potentially start before PostgreSQL was ready to accept connections.
A readiness loop using pg_isready was implemented with a maximum retry limit.

E) C++ Build Configuration
Compilation and dependency configuration problems were resolved by correcting CMakeLists.txt and installing the required libpqxx development package.

F) PostgreSQL Version Compatibility
The project was upgraded from PostgreSQL 14 to PostgreSQL 19 using postgres:latest.
The persistent storage configuration was updated, and the previous database volume was preserved to prevent data loss.

G) Branch Standardization
The Developing branch was renamed to develop. GitHub Actions and project documentation were updated accordingly.

H) Verification
All 14 automated tests passed following the PostgreSQL compatibility changes. Application startup and database connectivity were also verified successfully.