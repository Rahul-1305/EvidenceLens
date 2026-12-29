# Security policy

EvidenceLens 2.0 is a local portfolio application. It is intended for localhost or an explicitly trusted, limited workspace. It has not undergone a production security audit and does not provide per-user authorization, strong tenant isolation, sandboxed document parsing, comprehensive rate limiting or guaranteed prompt-injection prevention.

## Safe use

- Keep API keys in environment variables or a local .env file, never in Git.
- Do not upload confidential documents to a third-party provider without permission.
- Keep the local server bound to loopback unless appropriate authentication, TLS, authorization and upload safeguards are implemented.
- Treat logical deletion as distinct from forensic data erasure.
- Use the synthetic sample files for demonstrations.

## Reporting issues

Do not post credentials, private source documents or detailed sensitive data in public issues. Use GitHub's private vulnerability reporting feature if the repository owner enables it, or contact the owner privately through an appropriate channel. Include a minimal synthetic reproduction, affected version and expected behavior.

No response-time SLA or security certification is claimed.
