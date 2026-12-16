
A) start.sh
Creates the Docker network and persistent volume, starts PostgreSQL, checks database readiness, builds the application image and executes the requested SIS command.

B) stop.sh
Stops and removes the application and database containers. Removes the Docker network while preserving the database volume.

C) status.sh
Displays the current status of containers, the Docker network and persistent storage.

D) reset.sh
Removes containers, the network and the active database volume after receiving user confirmation.

E) push.sh
Builds, tags and publishes the application image to Docker Hub using the v1.0 and latest tags.

F) test.sh
Creates an isolated testing environment and executes automated unit and integration tests.

G) Error Handling
Bash scripts use strict execution settings, error handling and cleanup mechanisms to improve reliability.

H) Code Quality
ShellCheck is used through GitHub Actions to identify Bash scripting errors and potential problems.

All container management operations are performed without Docker Compose.