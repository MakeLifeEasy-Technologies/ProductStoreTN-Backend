# MakeLifeEasy Product Store — Python Environment and Deployment Handoff

**Audience:** Python API and deployment teams  
**Scope:** runtime configuration, PostgreSQL connectivity, secret handling, and deployment checklist for this project.  
**Related handoffs:** [Backend API](./ProductStore_Backend_API_Handoff.md) and [PostgreSQL schema](./MakeLifeEasy_All_Database_Tables_Detailed.md).

## 1. Configuration contract

The operator supplies environment values separately for each deployment. Put production secrets in the platform’s secret manager and inject them into the API process at runtime. Do not put real values in this document, source files, container images, frontend configuration, or version control.

| Variable | Required | Meaning |
| --- | --- | --- |
| `API_BASE_URL` | Yes | Public API origin and version prefix, such as `https://api.example.com/api/v1`. This is frontend-visible configuration and must not contain credentials. |
| `DATABASE_HOST` | Yes | PostgreSQL server hostname. |
| `DATABASE_PORT` | Yes | PostgreSQL port, normally `5432`. |
| `DATABASE_NAME` | Yes | Application database name. |
| `DATABASE_USER` | Yes | Dedicated application database role. |
| `DATABASE_PASSWORD` | Yes | Password for that role, supplied through a secret manager or protected environment injection. |
| `APP_ENCRYPTION_KEY` | When field encryption is enabled | Dedicated cryptographic key for application data fields explicitly designated for encryption. It is not the database password, password hash key, signing key, or a general-purpose secret. |
| `FRONTEND_ORIGINS` | Yes | Exact allowed browser origins, e.g. `https://shop.example.com`; use a comma-separated allowlist for multiple origins. |
| `APP_ENV` | Yes | Environment name such as `development`, `staging`, or `production`. |
| `LOG_LEVEL` | Recommended | Application log level. Never enable request/body or secret-bearing debug logs in production. |

The API constructs its database connection from the individual database variables. A deployment may instead inject a single `DATABASE_URL`, but it must be built/stored as a secret and must never be printed or placed in frontend configuration. Do not set both forms ambiguously: document which source is active for each deployment.

## 2. PostgreSQL requirements

- Use PostgreSQL as the sole application relational database, following [MakeLifeEasy_All_Database_Tables_Detailed.md](./MakeLifeEasy_All_Database_Tables_Detailed.md).
- Provision a dedicated non-superuser application role. Grant only the schema/table/sequence permissions needed by the API and migrations.
- Use TLS for connections to remote PostgreSQL. Validate certificates where supported; do not disable certificate verification to work around deployment errors.
- Enable the schema’s required extensions (`pgcrypto`, `citext`) through an appropriately privileged migration/provisioning step.
- Keep schema migrations in the backend deployment process. Apply them once per release, with backups and a rollback plan for destructive changes.
- Use connection pooling with a bounded pool sized for the database’s connection limit. Set connection and statement timeouts.
- Back up production data, encrypt backups, restrict restore access, and periodically verify that backups can be restored.

## 3. Encryption key use and handling

`APP_ENCRYPTION_KEY` exists only for the specific purpose of encrypting/decrypting selected application data fields. Document the field names, algorithm/library, ciphertext format/version, nonce handling, and key version in the backend implementation. Use a vetted authenticated-encryption scheme; do not invent a cipher or use encryption without integrity protection.

Keep this key independent from `DATABASE_PASSWORD` and all signing/session/payment-provider secrets. Never store the key in PostgreSQL, logs, code, the repository, frontend assets, or backups alongside encrypted values. Restrict access to the API runtime and the authorized key administrator. Have a key rotation and re-encryption procedure before production use; retain old key versions only as long as records require decryption.

User login passwords are verified from one-way password hashes (Argon2id or bcrypt); do not encrypt or reversibly store them. The database password is a connection credential and should be stored and injected by the deployment secret manager, not encrypted by `APP_ENCRYPTION_KEY`.

## 4. Frontend/API boundary

- Inject `API_BASE_URL` in the Node app runtime configuration as `/runtime-config.js`, as described in the [API handoff](./ProductStore_Backend_API_Handoff.md#current-frontend-integration).
- Only publish the API base URL and other non-secret public settings to the browser. Never expose `DATABASE_*`, `DATABASE_URL`, `APP_ENCRYPTION_KEY`, or service credentials through runtime config, HTML, JavaScript bundles, source maps, or error responses.
- Configure CORS for the exact values in `FRONTEND_ORIGINS`. If cookie authentication is selected, allow credentials only with explicit origins and implement CSRF protections.
- Use HTTPS for frontend and API traffic in production. Redirect or reject plaintext requests at the edge.

## 5. Local development template

Create a local `.env` from this template and keep that file ignored by version control. The values below are deliberately empty/placeholders; obtain real values from the project operator. Do not commit filled-in files.

```dotenv
APP_ENV=development
LOG_LEVEL=INFO
API_BASE_URL=
FRONTEND_ORIGINS=http://localhost:3000

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=
DATABASE_USER=
DATABASE_PASSWORD=

# Supply through a secret manager when field encryption is implemented.
APP_ENCRYPTION_KEY=
```

If the backend uses `DATABASE_URL` instead, remove the component variables from local configuration and source the URL securely. Do not check in an example URL containing a real username/password.

## 6. Deployment handoff checklist

- [ ] Operator has supplied the API base URL and PostgreSQL connection values through the deployment’s configuration/secret manager.
- [ ] `APP_ENCRYPTION_KEY` is independently provisioned only if the backend has an implemented field-encryption use case.
- [ ] PostgreSQL is reachable from the API runtime over TLS and the application role has least privilege.
- [ ] Required extensions and migrations are applied; database backup and restore procedures are documented.
- [ ] Frontend origin allowlist, HTTPS, CORS, and cookie/CSRF settings match the selected authentication model.
- [ ] Health/readiness checks verify API startup and database connectivity without disclosing connection details.
- [ ] Logs and monitoring redact credentials, access tokens, encryption keys, and sensitive request fields.
- [ ] Secret rotation procedure has been agreed for the database password and encryption key.
- [ ] Production artifact and browser bundle inspection confirms that no server-side secret was packaged or exposed.

