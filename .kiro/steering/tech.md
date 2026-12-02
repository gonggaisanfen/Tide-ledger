# Technical steering

- Ship as a static, single-file web app.
- Use semantic HTML, CSS, and dependency-free JavaScript.
- Persist state in `localStorage` under a versioned key.
- Treat ISO dates as the join key between mood records and ledger days.
- Keep all calculations deterministic and client-side.
- Do not add authentication, analytics, or remote persistence.
- Preserve import/export so users retain ownership of their data.
- Deployment target: Vercel static hosting.
