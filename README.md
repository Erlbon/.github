# Erlbon defaults

The default community files for every repository of [Erlbon](https://github.com/Erlbon). GitHub shows
`SUPPORT.md`, `SECURITY.md` and `CONTRIBUTING.md` from here on any Erlbon repository that has no file of its own.

The programs: [erlbon.github.io](https://erlbon.github.io/). How to get in touch:
[erlbon.github.io/contact](https://erlbon.github.io/contact/).

The text of `SUPPORT.md` and `SECURITY.md` is copied from the master in the erlbon brand repository; edit it there,
not here.

## The shared writing style

| File | What it is |
|---|---|
| `STYLE.md` | how we write the text of every Erlbon repository: the rules, and each repository's own part |
| `styles/Erlbon/` | the Vale rules for `STYLE.md`. A repository gets them with the `Packages` line of its `.vale.ini` |
| `.github/workflows/docs-style.yml` | the shared **Docs style** check. A repository calls it from its own workflow |

The rules are released as tags: `style-v1`, `style-v2` and so on. See "Changing the rules" in `STYLE.md`.
