# ProductStoreTN-Backend

## MakeLifeEasy Product Store — Python Handoff Pack

This directory contains the handoff requirements for implementing and deploying the Product Store Python API with PostgreSQL.

## Documents

1. [Backend API contract](./ProductStore_Backend_API_Handoff.md) — routes, roles, payload conventions, integration points, milestones, and API acceptance checks.
2. [PostgreSQL schema reference](./MakeLifeEasy_All_Database_Tables_Detailed.md) — table definitions, constraints, indexes, extensions, and Tamil Nadu district seed data.
3. [Environment and deployment handoff](./ProductStore_Python_Environment_Deployment_Handoff.md) — environment variable contract, PostgreSQL access, secret handling, encryption-key scope, and deployment checklist.

## Configuration summary

- `API_BASE_URL` is supplied independently and may be exposed to the browser as a public endpoint setting.
- PostgreSQL connection details, including `DATABASE_PASSWORD`, are supplied independently through protected deployment configuration.
- `APP_ENCRYPTION_KEY` is a separate key reserved only for explicit application field encryption. It must never be used to encrypt the database password or user login passwords.
- Actual credentials and keys are provided out-of-band by the project operator. No live values belong in these handoff documents or the repository.

The API routes and business policies in the API contract are requirements/proposals for implementation review, not claims that a working backend has already been built.
