## System Overview

The Student Information System consists of a C++ application, a PostgreSQL database and a Docker environment.

## Main Components

- C++: Student management operations.
- PostgreSQL: Student data storage.
- libpqxx: Database connection.
- Docker: Container management.
- Bash: System automation.
- CMake: Application compilation.

## System Communication

The application communicates with PostgreSQL through a Docker network. Student records are stored in a persistent Docker volume.

Environment variables are used to configure the database connection.

This structure makes the application easier to manage, maintain and test.