# Security

## Reporting

If the repository's **Security** tab offers "Report a vulnerability", use it. If it does not,
open an issue that only says you have a security report, with no details, and a private channel
will be arranged.

This is maintained by one person, with no response-time commitment. Fixes land on `main`.

## Scope

The service is built to run locally. It has **no authentication, no authorization and no rate
limiting**, and Compose publishes port 8000: do not expose it to an untrusted network. Run
records are kept in memory, the last 128 only.

The default path calls no model and no network. Setting `AGENTIC_RAG_URL` sends task text to that
address. In scope: anything that reaches the network without that opt-in, renders task text as
markup, or gets past the handoff and retry budgets.
