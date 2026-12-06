An audit gathers names from up to four places, then compares them:

1. Your code, by matching the usual ways each language reads an environment variable.
2. Your workflows, every `${{ secrets.NAME }}` in `.github/workflows/*.yml` and `*.yaml`.
3. Your template, `.env.example`, or `.env.template` if there's no `.env.example`.
4. Your GitHub secrets, by name, through the GitHub CLI.

No step runs your code, and nothing is sent anywhere except the one `gh` call in step 4.

## What it matches in your code

Only names written as a literal, in upper case: letters, digits and underscores, not starting with a digit. So `DB_URL` and `API_KEY_2` match, and `dbUrl` doesn't.

| Language | Files | Matches |
| --- | --- | --- |
| JavaScript, TypeScript | `.js` `.mjs` `.cjs` `.jsx` `.ts` `.tsx` | `process.env.NAME`, `process.env["NAME"]`, `Bun.env.NAME`, `Bun.env["NAME"]`, `import.meta.env.NAME` |
| Python | `.py` | `os.environ["NAME"]`, `os.environ.get("NAME")`, `os.getenv("NAME")` |
| Go | `.go` | `os.Getenv("NAME")`, `os.LookupEnv("NAME")` |
| Rust | `.rs` | `env::var("NAME")`, `env::var_os("NAME")`, including `std::env::var("NAME")` |
| Ruby | `.rb` | `ENV["NAME"]`, `ENV.fetch("NAME")` |

The bracket forms accept single quotes, double quotes or backticks, with spaces inside the brackets. Python and Ruby calls accept single or double quotes. Go and Rust need double quotes, the way those languages write strings.

What never matches is a name built while the program runs:

```ts
const key = "API_" + "KEY";
process.env[key];            // not found
process.env[`${prefix}_URL`]; // not found
```

keyparity reads your source as text. It can't know what `key` will hold, so rather than guess, it leaves it out. If a name you rely on is built like that, write it out in `.env.example` yourself, and it'll show as unused in the report.

Other languages aren't scanned yet. PHP is planned in [#19](https://github.com/keyparity/keyparity/issues/19).

## What it reads from workflows

Every `${{ secrets.NAME }}` in `.yml` and `.yaml` files directly inside `.github/workflows`, under the folder you audit. `GITHUB_TOKEN` is left out, because GitHub provides it in every run and nobody has to set it.

That's only when the secret is the whole expression. `${{ secrets.A || secrets.B }}`, `format(..., secrets.A)` and `secrets['A']` aren't found yet ([#37](https://github.com/keyparity/keyparity/issues/37)), and a lower-case `secrets.deploy_key` is treated as a different name from `DEPLOY_KEY` ([#38](https://github.com/keyparity/keyparity/issues/38)).

## What it skips

Some folders never hold config your app reads, so they're never scanned:

- `node_modules` and `dist`, anywhere in the tree
- hidden files and folders, anything starting with a dot, like `.git` or `.venv` (workflows are read separately, as above)

Test files and fixtures mention env var names as data, not as config. They're skipped unless you pass `--include-tests`:

- `**/*.test.*` and `**/*.spec.*`
- anything under `__tests__`, `fixtures` or `testdata`

You can skip more with `--ignore`. See [[Usage]].

## What it reads from the template

Every line shaped like `NAME=value`, with or without `export` in front. Comments and blank lines are ignored. Only the names are kept: whatever's after the `=` is never stored or printed.

## Names only, never values

This is the promise keyparity is built around, and here's how it keeps it.

To list your secrets, it runs exactly one command:

```sh
gh secret list --json name
```

with `--repo owner/repo` added if you passed `--repo`. GitHub's API for this never returns secret values, to anyone. keyparity asks only for the `name` field on top of that. The command is run with an argument list, not through a shell, so nothing in your input can turn into a different command.

Your template is read the same way: names in, values dropped on the spot. And `generate-template` writes names with empty values, so there's nothing in its output you'd regret committing.

The upshot: the report and the JSON can't contain a secret value, because keyparity never had one to print. The tests check this too.

See also: [[FAQ]] for what to do when the results look wrong.
