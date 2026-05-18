# Security

## Status

Planned

Security controls must be reviewed again when Firebase application code is added.

## Requirements

- Do not commit Firebase admin credentials, private keys, `.env` files, or customer data.
- Keep admin SDK credentials server-side only.
- Enforce Firestore security rules.
- Verify protected route access on the server.
- Scope organization data by authenticated user and role.
- Review AI provider calls for private data exposure.

## Reporting

Report security concerns privately to the maintainer before public disclosure.
