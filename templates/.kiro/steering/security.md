---
inclusion: always
---

# Security rules

A public hackathon repo is visible to everyone, and leaked keys get abused within minutes.

- **Never hard-code API keys, passwords or tokens.** Read every secret from environment variables.
- **Keep a `.env.example`** listing every variable the app needs, with dummy values and a comment for each. The real `.env` is never committed.
- **Never print secrets** in logs, error messages or the browser.
- **Validate all user input** on the server side, even if the UI already checks it.
- **Use parameterised queries** for any database. Never build SQL by joining strings.
- **Never disable authentication, HTTPS checks or CORS "just for testing"** without telling me, and add a TODO to turn it back on.
- **Check every new package exists and is widely used** before installing it.
