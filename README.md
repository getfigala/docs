# Figala docs

The English documentation of [Figala](https://figala.dev), the European app platform. It is served at
[figala.dev/docs](https://figala.dev/docs); every page is also Markdown at the same address with `.md`, and the whole
documentation is one file at [figala.dev/llms-full.txt](https://figala.dev/llms-full.txt).

Facts only: every command and number here was run or measured on Figala, and the date is next to the measurement.

## Layout

| Path | What |
|---|---|
| `index.md` | Deploy your first app (`/docs`) |
| `agents.md`, `claim.md` | Connecting an agent; deploying before sign-in |
| `frameworks/` | One guide per framework, with the tested configuration |
| `databases.md`, `variables.md`, `domains.md`, `email.md`, `storage.md`, `previews.md`, `fix-failed-deploys.md`, `sites.md` | Guides |
| `secrets.md`, `security.md` | How secrets are handled; reporting a vulnerability |
| `limits.md` | Every limit in one place |
| `cli.md`, `mcp.md`, `api.md`, `figala-toml.md`, `errors.md` | References, **generated from the code** (do not edit them here) |
| `nav.json` | The order of the pages in the navigation |
| `i18n/<language>/` | Machine translations into Hungarian, German, French, Spanish, Italian, Polish, Dutch, Portuguese and Romanian (`/docs/<language>/…`); `i18n/glossary.json` and `i18n/languages.json` steer them, `i18n/ui.en.json` holds the site's own strings |

A page starts with a short front matter (`description`, `updated`). Links between pages are relative (`databases.md`),
so they work here and on the site. Four HTML comments mark blocks that the site renders specially and GitHub shows as
plain Markdown: `<!-- tabs -->` (code blocks under `####` headings become tabs), `<!-- box: fit -->` (two `###` columns),
`<!-- next -->` (a list of links becomes cards), and `<!-- prompt -->` (a quoted request to an agent).

## Translations

Every translated page carries the hash of its English source (`source_hash`). When the English page changes, the
translation is redone by the translation chain (`apps/panel/scripts/docs-forditas.mjs` in the Figala repository); until then
the site shows the English page with a note. A translation changes only the prose: code blocks, inline code, links and the
structure of the headings stay exactly as in English, so a command never differs between languages. Until a reviewer
has checked a language, every page says it is a machine translation and links the English original. The references
generated from the code stay in English.

## Contributing

Corrections are welcome as issues or pull requests. A change to a command or a number needs a source: the output of the
command, or the measurement with its date.

## License

MIT, see [LICENSE](LICENSE).
