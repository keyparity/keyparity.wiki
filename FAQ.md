## When something goes wrong

### "keyparity reads secret names through the GitHub CLI, and it isn't installed"

keyparity couldn't find `gh` on your path, so it stopped with exit code 2. Install it from [cli.github.com](https://cli.github.com) and sign in, or skip the secrets check:

```sh
keyparity audit --skip-secrets
```

### "The GitHub CLI isn't signed in. Run: gh auth login"

`gh` is there, but it doesn't know who you are. Run `gh auth login`, then try again. `gh auth status` shows which account it's using.

### "Couldn't list the secrets of ..."

`gh` ran, and GitHub said no. The end of the message is what `gh` said, word for word, and it usually tells you which of these it is:

- You don't have access to the repo's secrets. Open the repo's Settings, then Secrets and variables, then Actions. If you can't see that page, `gh` can't list it either. Ask someone who runs the repo.
- It's checking the wrong repo. Without `--repo`, `gh` picks the repo from the folder you're in, not from `--path`. Pass it outright: `keyparity audit --repo owner/repo`.
- A 404. The repo name is misspelled, or your account can't see the repo at all.
- You're in GitHub Actions. The built-in `GITHUB_TOKEN` can't list secrets. See [[Use it in CI]].

### An error about a folder, like `ENOENT: no such file or directory`

The folder you passed to `--path` doesn't exist, or keyparity can't read it. Check the path. For `audit` this exits 2. (`generate-template` exits 1 with a stack trace for now, [#55](https://github.com/keyparity/keyparity/issues/55).)

### My CI job exits 2

Same causes as above, read from the job log. In Actions it's almost always the token. Use `--skip-secrets`, or follow the token steps in [[Use it in CI]].

## When the results look wrong

### keyparity missed a variable my code reads

Most likely the name is built while the program runs:

```py
os.environ[f"{service}_URL"]   # never matches
```

keyparity reads source as text and only matches names written out as literals. It won't guess. Other reasons it can miss one:

- The name isn't upper case. `process.env.dbUrl` doesn't match.
- It's in a file keyparity skips: a test, a fixture, a hidden folder, `node_modules` or `dist`. Try `--include-tests` if it's in a test.
- The language isn't covered yet. [[How it works]] has the full list.
- It's destructured, `const { PORT } = process.env`, or read with `process.env?.PORT`. Neither is found yet ([#40](https://github.com/keyparity/keyparity/issues/40)).
- It's read some other way, through a config library, say, rather than `process.env` or `os.getenv`.

### A name shows as CI missing, but it's set

A few ways that happens:

- It's an organization or environment secret. keyparity only lists the repo's own Actions secrets today. Org and environment secrets are planned in [#20](https://github.com/keyparity/keyparity/issues/20).
- It's a GitHub Actions variable, not a secret. keyparity doesn't read variables.
- It isn't a secret at all. Something like `NODE_ENV` or `PORT`, which your code reads but nobody stores in GitHub. When secrets are checked, every name your code reads is expected there. There's no way to exclude a single name yet. `--ignore` skips whole files, not names.

### A name shows as unused, but it's needed

Unused means nothing keyparity can see reads it. That covers names your code builds at run time, names read by a tool or library rather than your own code, and names in a template that aren't upper case. Unused names never fail `--strict`, so they're safe to leave in the report.

### It ignored my `.env.example`

keyparity looks for `.env.example` in the folder you audit, and falls back to `.env.template` if there isn't one. Anything else, like `.env.sample`, isn't read. If neither is found, the report says `No .env.example or .env.template found, so the local check was skipped.`

### It didn't read my workflows

Workflows are read from `.github/workflows` inside the `--path` folder. Audit a subfolder of a bigger repo and that's the subfolder's `.github/workflows`, which usually doesn't exist. Run from the repo root to include them.

## Other questions

### Does keyparity read my `.env` file?

No. It reads `.env.example` or `.env.template`, and only the names in it. Your `.env`, with the real values, is never opened.

### Does it send anything anywhere?

The only network call is `gh secret list --json name`, made by the GitHub CLI to GitHub, and only when you check secrets. [[How it works]] has the details.

### Which version am I running?

```sh
keyparity --version
```

### Where do I suggest a feature or report a bug?

Bugs go in [issues](https://github.com/keyparity/keyparity/issues). Ideas and questions are welcome in [Discussions](https://github.com/keyparity/keyparity/discussions). Security problems go to [[Security]], never a public issue.
