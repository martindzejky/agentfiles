---
name: web-verification
description: Verify web application changes in a browser. Use after implementing or fixing UI, layout, styling, routing, client state, or rendered data, or when asked to test a web flow end to end.
---

# Web verification

Before completing a web application change, open the running app with the available browser tools. Exercise the changed flow through real user interactions and confirm the resulting state. A screenshot can verify appearance. To verify behavior, interact with the app and observe the result.

- Check every page and route that shares the changed state, data, or components. If you changed how state is written or derived, verify the surfaces that read it.
- Exercise nearby flows for regressions and cover the affected empty states, error states, route variants, and feature flags.
- For layout or styling changes, consider both desktop and mobile viewports.
- Fix issues found during verification and repeat the affected checks.

If browser tools are unavailable, use the closest available substitute, such as tests, HTTP requests to the dev server, or rendering scripts. Report what you verified and what still needs a browser check.

Before sharing or committing screenshots, recordings, traces, or logs, inspect them for credentials and private data. Redact sensitive content or use synthetic data. Keep raw authentication state and traces private.
