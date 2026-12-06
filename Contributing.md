Help is welcome, whether that's a new language for the scanner, a bug fix, or a sharper error message.

The rules live in [CONTRIBUTING.md](https://github.com/keyparity/keyparity/blob/main/CONTRIBUTING.md). The short version:

- Comment on an issue to claim it, so two people don't build the same thing.
- For anything big, open an issue first and agree on the shape.
- New behaviour comes with tests. Run `bun test` and `bun run typecheck` before you push.
- Sign off every commit with `git commit -s`.

You'll need [Bun](https://bun.sh) to work on it:

```sh
git clone https://github.com/keyparity/keyparity.git
cd keyparity
bun install
bun test
```

## Where to start

- [Good first issues](https://github.com/keyparity/keyparity/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) are small and well described.
- The [milestones](https://github.com/keyparity/keyparity/milestones) show what's planned next.
- Got a question or an idea that isn't an issue yet? Ask in [Discussions](https://github.com/keyparity/keyparity/discussions).

Adding a language is a good way in. The patterns are a short list in [`src/scanner.ts`](https://github.com/keyparity/keyparity/blob/main/src/scanner.ts), with tests next to it in `src/scanner.test.ts`.
