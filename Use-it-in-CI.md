The cheapest place to catch a missing variable is the pull request that added it. Add `keyparity audit --strict` to CI and the check fails the moment someone reads `process.env.NEW_THING` without listing it.

## The CI-safe version

Save this as `.github/workflows/keyparity.yml`:

```yaml
name: keyparity
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - run: npx --yes keyparity@0.1.3 audit --strict --skip-secrets
```

It checks your code against `.env.example` and fails the job if a name is missing. It needs a `.env.example` (or `.env.template`) in the repo. Without one there's nothing to check against, so the job passes and the log says the local check was skipped. GitHub-hosted Ubuntu runners already have Node, so there's nothing to set up. Pinning `keyparity@0.1.3` means a new release can't change your CI's results without you choosing it.

Why `--skip-secrets`? Read on.

## Why secrets are skipped in CI

To list a repo's secrets, keyparity runs `gh secret list`, and GitHub only answers that for a token allowed to read the repo's secrets. The `GITHUB_TOKEN` that Actions gives every job can't be. Its [permissions](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token) cover contents, issues, pull requests and so on, and there's no permission for secrets to grant it. So without `--skip-secrets`, the job stops with exit code 2, with `gh said: gh: To use GitHub CLI in a GitHub Actions workflow, set the GH_TOKEN environment variable.` gh's hint suggests `github.token`, but that token can't read secrets either.

The local half of the check still earns its place in CI. The secrets half is something you run on your own machine, where `gh` is signed in as you:

```sh
keyparity audit
```

## If you want the secrets check in CI too

You can give the job a token that's allowed to read secret names. That's a bigger decision than it looks: a token stored in your repo, with access to your repo's secrets settings. If you go ahead:

1. Create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new) limited to this one repo, with the **Secrets** repository permission set to **Read-only**.
2. Save it as a repo secret, for example `KEYPARITY_TOKEN`.
3. Hand it to `gh` through `GH_TOKEN`, and drop `--skip-secrets`:

```yaml
      - run: npx --yes keyparity@0.1.3 audit --strict --repo "$GITHUB_REPOSITORY"
        env:
          GH_TOKEN: ${{ secrets.KEYPARITY_TOKEN }}
```

`gh` is already installed on GitHub-hosted runners. keyparity still only asks for names: `gh secret list --json name`, nothing else.

Pull requests from forks don't get your repo's secrets, so on those the token is empty and the job exits 2. If you take forks, keep the CI-safe version for `pull_request` and run the secrets check on `push` to `main` only.

## Reading the result

- Exit 0: nothing missing, or there was no `.env.example` to check against.
- Exit 1: something's missing. The report in the job log says what and where.
- Exit 2: keyparity couldn't run. The log says why. See [[FAQ]].

Unused names never fail the job. They show in the report so you can tidy up when it suits you.

Want something a script can read? Add `--json`. The exit code works the same. The shape is on [[Usage]].
