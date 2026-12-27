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
| `agencies.md`, `agencies/` | Figala for Agencies: clients, documents, launch |
| `secrets.md`, `security.md` | How secrets are handled; reporting a vulnerability |
| `limits.md` | Every limit in one place |
| `cli.md`, `mcp.md`, `api.md`, `figala-toml.md`, `errors.md` | References, **generated from the code** (do not edit them here) |
| `nav.json` | The order of the pages in the navigation |
| `ui.json` | The site's own strings (search, copy button, table of contents) |

A page starts with a short front matter (`description`, `updated`). Links between pages are relative (`databases.md`),
so they work here and on the site. Four HTML comments mark blocks that the site renders specially and GitHub shows as
plain Markdown: `<!-- tabs -->` (code blocks under `####` headings become tabs), `<!-- box: fit -->` (two `###` columns),
`<!-- next -->` (a list of links becomes cards), and `<!-- prompt -->` (a quoted request to an agent).

## Contributing

Corrections are welcome as issues or pull requests. A change to a command or a number needs a source: the output of the
command, or the measurement with its date.

## License

MIT, see [LICENSE](LICENSE).
