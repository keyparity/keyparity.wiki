keyparity has two commands. `audit` tells you what's out of step. `generate-template` writes the `.env.example` you've been meaning to write.

The examples on this page run against a small project with this in it:

```
.env.example                  DB_URL= and OLD_FLAG=
src/index.ts                  reads process.env.DB_URL and process.env.API_KEY
.github/workflows/deploy.yml  reads ${{ secrets.DEPLOY_TOKEN }}
```

## audit

```sh
keyparity audit [options]
```

Rows marked *Next release* are merged on `main` but not yet in the version on npm (0.1.3). They arrive with v0.2.0.

| Flag | What it does |
| --- | --- |
| `--path <dir>` | The folder to audit. Defaults to `.`, the folder you're in. |
| `--repo <owner/repo>` | The repo whose secrets to check. Defaults to the repo you're in, as `gh` sees it. |
| `--skip-secrets` | Don't check GitHub secrets. keyparity won't call `gh` at all. |
| `--org` | Also count the org secrets this repo can use. *Next release.* |
| `--env <name...>` | Also count these deployment environments' secrets. *Next release.* |
| `--ignore <glob...>` | Skip files matching these globs, relative to `--path`. Takes more than one: `--ignore "scripts/**" "examples/**"` |
| `--ignore-name <name...>` | Leave these exact names out of the audit, wherever they turn up. *Next release.* |
| `--include-tests` | Also scan test files and fixtures, which are skipped by default. See [[How it works]] for the list. |
| `--no-include-tests` | Skip test files and fixtures even when `keyparity.json` turns them on. *Next release.* |
| `--strict` | Exit 1 if anything is missing. This is the one for CI. |
| `--json` | Print JSON instead of the report. |
| `--format github` | Print GitHub Actions annotations, so each missing name shows up on the line that reads it. Missing from CI is an error, missing locally a warning, unused a notice. `--json` wins if you pass both. *Next release.* |

A heads-up on `--path`: it decides which folder gets scanned, including which `.github/workflows` folder and which `.env.example`. It doesn't decide which repo's secrets get checked. That's still the repo `gh` finds from where you run the command, so pass `--repo` if they differ.

### Config file

*Next release.* Tired of typing the same flags? Put them in a `keyparity.json` in the folder you pass to `--path`:

```json
{
  "ignore": ["scripts/**"],
  "ignoreNames": ["NODE_ENV"],
  "includeTests": false,
  "repo": "acme/app"
}
```

Every key is optional. `ignore` and `ignoreNames` are lists of strings, `includeTests` is `true` or `false`, and `repo` is `owner/repo`. A flag on the command line beats the same setting in the file. An unknown key, a value of the wrong type or broken JSON stops the audit with exit 2, so a typo can't quietly switch a setting off.

One caution for CI. If your workflow checks out pull requests from forks, the file comes from the pull request too, and its `repo` decides whose secret names get listed with your workflow's credentials. Pass `--repo` explicitly there, and the file can't change it.

### The report

Here's the example project, with a repo that has two secrets set, `DB_URL` and `OLD_DEPLOY_KEY`:

```
CI missing (2)
  API_KEY       src/index.ts:2  missing from .env.example and GitHub secrets
  DEPLOY_TOKEN  .github/workflows/deploy.yml:5  missing from GitHub secrets

Unused (2)
  OLD_DEPLOY_KEY  not referenced
  OLD_FLAG        not referenced

Synced (1)
  DB_URL  src/index.ts:1

1 synced, 2 CI missing, 0 local missing, 2 unused
```

Names are grouped worst first, because a missing secret breaks a deploy and an unused one only clutters. Each name gets one status:

| Status | Means |
| --- | --- |
| CI missing | Your code or a workflow reads it, and it isn't a GitHub secret. |
| Local missing | Your code reads it, and it isn't in `.env.example`. |
| Unused | It's in `.env.example` or GitHub secrets, and nothing reads it. |
| Synced | Everything that was checked has it. |

A name missing from both places, like `API_KEY` above, shows up once, under CI missing, and the line says both.

Each line shows where the name is first read, as `file:line`. If it's read in more places, you'll see a count, like `src/x.js:1 +2`.

A name only a workflow reads, like `DEPLOY_TOKEN`, never needs to be in `.env.example`. It's CI's business, not your laptop's.

When a check doesn't run, the report says so at the bottom, and Synced becomes "Synced, as far as checked":

```
Synced, as far as checked (2)
  DB_URL        src/index.ts:1
  DEPLOY_TOKEN  .github/workflows/deploy.yml:5

2 synced, 0 CI missing, 1 local missing, 1 unused
GitHub secrets weren't checked.
```

With no `.env.example` or `.env.template` in the folder, you'll see `No .env.example or .env.template found, so the local check was skipped.`

The report is in color when your terminal supports it. Set `NO_COLOR=1` to turn that off.

### Exit codes

| Code | When |
| --- | --- |
| 0 | The audit ran. Without `--strict`, that's 0 even when things are missing. |
| 1 | `--strict` is on and at least one name is CI missing or local missing. Unused names don't count. Also a mistyped flag, and `generate-template --write` when the file exists. |
| 2 | The audit couldn't run: `gh` isn't installed or signed in, the secrets couldn't be listed, the folder couldn't be read, or (from the next release) `keyparity.json` is invalid. The reason goes to stderr. |

### JSON output

`--json` prints the whole result:

```sh
keyparity audit --skip-secrets --json
```

```json
{
  "entries": [
    {
      "name": "API_KEY",
      "status": "local-missing",
      "missingFrom": ["template"],
      "refs": [{ "name": "API_KEY", "file": "src/index.ts", "line": 2 }]
    },
    {
      "name": "OLD_FLAG",
      "status": "unused",
      "missingFrom": [],
      "refs": []
    }
  ],
  "template": ".env.example",
  "secretsChecked": false
}
```

(Trimmed to two entries. The real output is pretty-printed, one field per line.)

| Field | Type | Means |
| --- | --- | --- |
| `entries` | array | One entry per name, sorted by name. |
| `entries[].name` | string | The variable name. |
| `entries[].status` | `"synced"`, `"local-missing"`, `"ci-missing"` or `"unused"` | Same as the report's groups. |
| `entries[].missingFrom` | array of `"template"` and `"secrets"` | Where it's missing. Empty when nothing is. |
| `entries[].refs` | array of `{ name, file, line }` | Every place it's read. `file` is relative to `--path`. Empty for unused names. |
| `template` | string or `null` | The template file used, `.env.example` or `.env.template`. `null` if there wasn't one. |
| `secretsChecked` | boolean | `false` with `--skip-secrets`. |

Secret values never appear, because keyparity never has them.

`--strict` works with `--json` too: you get the JSON and the exit code.

## generate-template

```sh
keyparity generate-template [options]
```

| Flag | What it does |
| --- | --- |
| `--path <dir>` | The folder to scan. Defaults to `.`. |
| `--write` | Write `.env.example` into that folder instead of printing it. Never overwrites. |

It lists every name your code reads, sorted, each with an empty value:

```
$ keyparity generate-template
# Generated by keyparity. Fill in values locally, and never commit them.
API_KEY=
DB_URL=
```

Notice what's not there: `DEPLOY_TOKEN`. Names that only workflows read are left out, for the same reason the audit doesn't expect them in `.env.example`. Test files and fixtures are skipped, as in `audit`.

With `--write`, keyparity creates the file and prints `Wrote ./.env.example`. If there's already one, it leaves it alone and exits 1:

```
./.env.example already exists. keyparity won't overwrite it. Run without --write to see the output.
```

## Everything else

```sh
keyparity --version
keyparity --help
keyparity audit --help
```

Next: [[Use it in CI]].
