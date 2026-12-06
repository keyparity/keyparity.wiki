Your code reads `STRIPE_KEY`. Your `.env.example` forgot it, and so did the repo's GitHub secrets. You find out when the deploy fails.

keyparity catches that before it happens. It scans your code for every environment variable it reads, then checks each name against `.env.example` and your repo's GitHub Actions secrets. Anything missing gets flagged, and so does anything listed that nothing uses any more. It reads secret **names** only. It never sees a value, and it never asks for one.

## Quick start

You need Node 20 or later. From the root of your repo:

```sh
npx keyparity audit
```

To check secrets, keyparity uses the [GitHub CLI](https://cli.github.com), signed in. Don't have it, or just want the local check?

```sh
npx keyparity audit --skip-secrets
```

On a small example project, that prints:

```
Local missing (1)
  API_KEY  src/index.ts:2  missing from .env.example

Unused (1)
  OLD_FLAG  not referenced

Synced, as far as checked (2)
  DB_URL        src/index.ts:1
  DEPLOY_TOKEN  .github/workflows/deploy.yml:5

2 synced, 0 CI missing, 1 local missing, 1 unused
GitHub secrets weren't checked.
```

No `.env.example` yet? `npx keyparity generate-template` prints one built from your code.

## Pages

- [[Install]]: npx, the single-file binaries, and how to verify a download
- [[Usage]]: both commands, every flag, the report, exit codes and `--json`
- [[Use it in CI]]: fail a pull request when something's missing
- [[How it works]]: what it matches in each language, what it skips, and how it keeps to names
- [[FAQ]]: common questions and fixes when something goes wrong
- [[Contributing]]: how to help
- [[Security]]: how to report a vulnerability

The current release is v0.1.3. What's coming next lives in the [milestones](https://github.com/keyparity/keyparity/milestones).
