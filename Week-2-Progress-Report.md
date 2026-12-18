[Back to progress reports](https://github.com/mikorliva05/sis-project/wiki#progress-reports)

## Completed work

- Started PostgreSQL in Docker and configured a named volume for persistent data.
- Connected PostgreSQL and the C++ application through the `sis-network` bridge network.
- Built the application image with CMake and libpqxx and verified database access with `db-check`.

## Container lifecycle

`start.sh` creates or reuses the project network and database volume. It
starts PostgreSQL, waits for `pg_isready`, builds the application image,
and runs the connection check. `stop.sh` removes the project containers
and network while preserving the database volume. `status.sh` reports
which resources are present.

## Verification

- A test row remained readable after the PostgreSQL container was removed and recreated with the same volume.
- The C++ application connected to PostgreSQL by container name and returned `connection_ok: 1`.
- The startup script succeeded twice in succession. After shutdown, the database volume was still present and startup succeeded again.
- ShellCheck passed for the startup, shutdown, and status scripts.

## Next week

- Implement the C++ commands to add, list, update, and delete student records.
- Add input validation and operation logging.
- Run unit and integration tests and automate them with GitHub Actions.
- Complete the installation and user guides and prepare the `v1.0` release.