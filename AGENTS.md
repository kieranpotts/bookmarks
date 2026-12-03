# Bookmarks

A curated collection of interesting destinations on the web, organized as
an AsciiDoc/Antora content module and published via the `website` repo to
<https://kieranpotts.com/bookmarks>.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **AsciiDoc** content, structured as an [**Antora**](https://antora.org/)
  module.

- The **pre-commit** framework is used for commit validation.

## Project structure

- **`src/antora.yml`** — Antora component descriptor for this module.

- **`src/modules/ROOT/nav.adoc`** — The page hierarchy. Antora uses it to
  compute each page's breadcrumb ancestry when the site is built.

- **`src/modules/ROOT/pages/`** — One `index.adoc` per category, nested by topic.

## Rules

- New bookmark entries MUST be added as a valid AsciiDoc bullet in the format
  `* https://.../[Label]`.

- Bookmark entries MAY be replicated across multiple pages, where applicable.

- If a description mentions a non-existent, non-public, or otherwise
  unreachable URL as example text — eg. `http://localhost:4566` — wrap it
  in `` `pass:[...]` ``, not plain backticks, to stop auto-linking. AsciiDoc
  auto-links bare URLs, even inside monospace text.

## Skills

The [`.agents/skills/`](./.agents/skills/) directory provides on-demand skills
for managing this repository. See the [`README`](./.agents/skills/README.md) in
that directory for descriptions of the available skills and the situations
when you should use them.

`.claude/skills` is a symlink to `.agents/skills` for auto-discovery by
Claude Code.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-9: Version Control**](https://kieranpotts.com/standards/009)
- [**TS-28: AsciiDoc**](https://kieranpotts.com/standards/028)
- [**TS-61: AI Tools**](https://kieranpotts.com/standards/061)
