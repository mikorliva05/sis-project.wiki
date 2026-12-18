[Back to progress reports](https://github.com/mikorliva05/sis-project/wiki/Home#progress-reports)

## Completed work

- Added commands to add, list, update, and delete student records.
- Validated student IDs and email addresses before database operations.
- Used parameterized SQL and transactions for changes to student records.
- Added operation and error logs. A failed database connection returns exit code `1`.

## Testing and CI

- CTest ran 11 checks covering student ID and email validation.
- The Docker integration suite passed all 10 checks using a temporary PostgreSQL container.
- GitHub Actions runs ShellCheck, the CMake build, CTest, and the Docker integration suite.
- The shared validation header was moved to `include/`. CMake and the Docker build were updated to use the new layout.

## Release and distribution

- Added `reset.sh` to remove project resources and `push.sh` to publish the application image.
- Completed `README.md`, `INSTALL.md`, and `MANUAL.md`.
- Published the application image on Docker Hub with the `v1.0` and `latest` tags.
- Merged the submission changes into `main` and published the GitHub `v1.0` release.
- Verified that the submission ZIP contains `include/validation.hpp`.

## Next steps

- Prepare the slides and demo script for the December 28 presentation.
- Rehearse starting the system and demonstrating a full add, list, update, and delete cycle.
- Prepare to explain the Docker network, PostgreSQL data volume, and automated tests during the Q&A.