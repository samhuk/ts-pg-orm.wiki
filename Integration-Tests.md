This section details the integration tests of ts-pg-orm.

ts-pg-orm has a suite of integration tests that are ran automatically on every change. These integration tests test the setup and usage the ts-pg-orm, and also the performance of various functionality compared to controls (manually constructing SQL and executing it directly with `pg`'s `Client`).

Integration tests are at `/src/integrationTests/tests`.