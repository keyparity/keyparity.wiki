There are two ways in. If you have Node, use npm. If you'd rather not, grab a single-file binary.

## With Node

keyparity needs Node 20 or later. Run it without installing anything:

```sh
npx keyparity audit
```

Or install it globally, so `keyparity` is on your path:

```sh
npm install -g keyparity
```

From 0.1.3 on, every npm version is built and published by keyparity's own GitHub Actions workflow, with a provenance statement, and it installs no dependencies. To check the copy you installed, run this in the project that installed it:

```sh
npm audit signatures
```

You want to see `1 package has a verified attestation`.

## As a binary

Every [release](https://github.com/keyparity/keyparity/releases/latest) has a self-contained binary for each system. No Node, no Bun, nothing else to install.

| System | File |
| --- | --- |
| macOS, Apple Silicon | `keyparity-darwin-arm64` |
| macOS, Intel | `keyparity-darwin-x64` |
| Linux, x64 | `keyparity-linux-x64` |
| Linux, arm64 | `keyparity-linux-arm64` |
| Windows, x64 | `keyparity-windows-x64.exe` |

On an Apple Silicon Mac, for example:

```sh
curl -fsSLo keyparity https://github.com/keyparity/keyparity/releases/download/v0.1.3/keyparity-darwin-arm64
gh attestation verify keyparity --repo keyparity/keyparity \
  --signer-workflow keyparity/keyparity/.github/workflows/release.yml &&
  chmod +x keyparity && sudo mv keyparity /usr/local/bin/
keyparity --version
```

Swap the file name for your system. On Linux the steps are the same. On Windows, download the `.exe` from the release page and run it from PowerShell or a terminal.

## Check what you downloaded

Each release comes with two ways to check a binary hasn't been tampered with. Use either, or both.

### Build attestation

Every binary is built by the [release workflow](https://github.com/keyparity/keyparity/blob/main/.github/workflows/release.yml) on GitHub Actions, which signs a build provenance attestation for it. With the GitHub CLI:

```sh
gh attestation verify keyparity-darwin-arm64 --repo keyparity/keyparity
```

It exits 0 when the file is exactly what that workflow built, and fails otherwise. This is the stronger check: it ties the file to the repo and the workflow, not just to a hash.

### SHA256SUMS

Download `SHA256SUMS` from the same release, into the same folder as the binary. The check goes by file name, so run it before you rename the binary. If you used the `curl -o keyparity` line above, download the file again under its release name. Then:

```sh
# macOS
shasum -a 256 --ignore-missing -c SHA256SUMS

# Linux
sha256sum --ignore-missing -c SHA256SUMS
```

You want to see `keyparity-darwin-arm64: OK` (or your file's name). `--ignore-missing` skips the binaries you didn't download.

On Windows, in PowerShell:

```powershell
(Get-FileHash .\keyparity-windows-x64.exe -Algorithm SHA256).Hash.ToLower()
```

Compare that with the `keyparity-windows-x64.exe` line in `SHA256SUMS`.

## The GitHub CLI

keyparity reads secret names through the [GitHub CLI](https://cli.github.com) (`gh`). You need it installed and signed in to check GitHub secrets:

```sh
gh auth login
```

You don't need it for anything else. With `--skip-secrets`, keyparity checks your code against `.env.example` and never calls `gh`. `generate-template` never calls it either.

Next: [[Usage]].
