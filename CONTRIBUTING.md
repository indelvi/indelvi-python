# Contribute a change

For a bug, [open an issue](https://github.com/indelvi/indelvi-python/issues/new/choose) or go straight to a pull request.
For a feature or a change to a public API, open an issue first and wait until a maintainer agrees. For a security problem,
follow the [security policy](SECURITY.md) instead.

## Set up

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), and Git 2.30 or later, which can read commit IDs
of 64 characters. CI runs these:

| Command | What it does |
| --- | --- |
| `uv run ruff check` | Checks the code. Add `--fix` to correct what it can. |
| `uv run ruff format` | Corrects the format |
| `pnpm install`, then `pnpm lint` | Checks Markdown and spelling. This needs Node.js 26 and [pnpm](https://pnpm.io/installation). |

## Rules

- **Data about people.** Never commit it, even if it has no names. Make up the data for a test.
- **Errors.** A message says where a problem is. It can name a column but never contains the data, which can be personal.
- **Dependencies.** A package needs as few as it can. A data frame library goes in an extra.
- **Types.** Every public function has type hints, and `mypy --strict` passes.
- **Tests.** A bug fix needs a test that fails without it.
- **Commits and pull requests.** Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), with the
  package as the scope. Mark a breaking change with `!` and explain it in the body. If AI wrote any of a pull request, say
  so in its description.

`docs/agents`, the skills and some files at the root are copies from
[axiotypic/standards](https://github.com/axiotypic/standards), which a check in CI protects. Change them there.

### Observations in a data frame

A value means the same here as in [indelvi-dotnet](https://github.com/indelvi/indelvi-dotnet), so that an analysis in
either language gives the same answer:

- **A missing answer is not a value.** Keep it apart from zero, No and Never, and keep the reason, such as declined or not
  applicable.
- **Ratings have an order.** Use an ordered category that has every level, even one that nobody chose.
- **Attempts stay separate.** One child can have several rows for a measure. The person who does the analysis decides which
  to use.
- **Numbers have a unit.** Say what it is where a reader of the data frame can find it.
- **Data frame libraries.** pandas, Polars and Arrow should all work.

## Add a package

1. Copy `pyproject.toml` from
   [a package in axiotypic-python](https://github.com/axiotypic/axiotypic-python/tree/main/packages), and change the names.
   Put it in `packages/<name>`, with a copy of `LICENSE`. Put the code in `src/indelvi/<name>`, with an empty `py.typed`.
   Do not add `src/indelvi/__init__.py`, because every package shares that namespace.
2. Add the package to `dev`, `tool.uv.sources` and `tool.mypy` in the root `pyproject.toml`, and to
   [README.md](README.md).
3. For the first package, also add `mypy`, `uv build` and a job for the tests to `.github/workflows/ci.yml`. Copy them
   from axiotypic-python.
4. Write its `README.md`, then run `uv lock`.

Every package shares one version, which follows [Semantic Versioning](https://semver.org). Before 1.0.0, a breaking change
or a feature raises the second number, and a fix raises the third.
