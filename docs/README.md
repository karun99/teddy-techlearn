# Documentation

- [Architecture](./ARCHITECTURE.md) — components, request flow, trust boundaries.
- [Deployment](../DEPLOY.md) — Vercel setup, environment variables, verification.
- [README](../README.md) — features, repository layout, local development.

## Local verification

```bash
npm install
node scripts/verify.mjs   # 32 in-process checks
node scripts/serve.mjs    # static site + API on http://localhost:8787
```

`scripts/verify.mjs` is the same suite CI runs. It needs no API keys: the
zero-key path is exercised explicitly, alongside the provider router and
learner-erasure checks.
