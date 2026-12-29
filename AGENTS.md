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

- **`src/modules/ROOT/nav.adoc`** — The Antora navigation file. A flat,
  alphabetical list of every page, which drives each page's breadcrumb trail.

- **`src/modules/ROOT/pages/`** — One `.adoc` file per category, in a flat
  directory. Some pages are _hubs_ — broad categories that link out to
  narrower pages with `xref:`, rather than (or as well as) listing bookmarks.

- **`src/modules/ROOT/pages/index.adoc`** — The landing page. It lists the
  top-level hubs, followed by an A–Z listing of every page.

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- Pages MUST live directly under `src/modules/ROOT/pages/`. Subdirectories
  MUST NOT be used to group pages — use hub pages instead.

- Filenames MUST be kebab-case and match the page title, omitting any
  parenthetical, eg. `= Infrastructure as code (IaC)` lives in
  `infrastructure-as-code.adoc`.

- Page titles MUST be self-describing, because a page's title no longer
  inherits context from a parent directory. Prefer `= Java libraries` to
  `= Libraries`.

- Every page MUST be listed in both `nav.adoc` and the A–Z listing in
  `index.adoc`, in alphabetical order by title. A page added to, removed
  from, or renamed in one MUST be changed in the other too.

- Every page other than `index.adoc` SHOULD be linked from at least one hub
  page, so it can be reached by browsing. A page MAY be linked from more than
  one hub.

- New bookmark entries MUST be added as a valid AsciiDoc bullet in the format
  `* https://.../[Label]`.

- Bookmark entries MAY be replicated across multiple pages, where applicable.

- If a description mentions a non-existent, non-public, or otherwise
  unreachable URL as example text — eg. `http://localhost:4566` — wrap it
  in `` `pass:[...]` ``, not plain backticks, to stop auto-linking. AsciiDoc
  auto-links bare URLs, even inside monospace text.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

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

- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
- [**TS-28: AsciiDoc**](https://kieranpotts.com/standards/028/AGENTS.md)
- [**TS-61: AI Tools**](https://kieranpotts.com/standards/061/AGENTS.md)
