---
name: bookmark
description: >-
  Add a web resource to the bookmarks collection, filing it under the
  best-fit category page. Use when the user says something like "add
  bookmark", "add this to my bookmarks", or supplies a URL to be filed
  away. Do not use it to reorganize existing categories, or to publish the
  site.
compatibility: >-
  requires Read, Edit, Write, Glob, Grep, WebFetch
license: CC0-1.0
---

# Bookmark

Follow a URL supplied by the user, analyze the resource, and add a link to it
under the most appropriate category of the bookmarks collection. Do not commit
the change, unless the user expressly asks you to.

## Parameters

Determine the following information from the surrounding context and
environment, if possible. If you're uncertain about the required parameters,
prompt the user for clarification.

- **URL — REQUIRED.** A single web resource to be added to the bookmarks. Take
  it from the user's prompt, or from the resource under discussion in the
  surrounding context.

- **Label — OPTIONAL.** The link text. Derive it from the page's own title or
  product name when the user does not supply one.

- **Category — OPTIONAL.** The page the bookmark is filed under, given as a
  page title or a filename in `src/modules/ROOT/pages/`. Discover it by
  browsing the hubs when the user does not name one.

## Success criteria

- Exactly one `.adoc` file in `src/modules/ROOT/pages/` MUST carry a new bullet
  of the form `* https://host/path[Label]` with the supplied URL.

- Re-reading the modified file MUST show the URL present and the bullet
  well-formed, so the change is confirmed rather than assumed.

- Where a new category page was created, it MUST be linked from at least one
  hub page, and listed in both `src/modules/ROOT/nav.adoc` and the A–Z listing
  in `src/modules/ROOT/pages/index.adoc`, in alphabetical order by title.
  Where no page was created, `nav.adoc` and `index.adoc` MUST be left
  untouched.

- Files outside `src/modules/ROOT/` MUST NOT be modified, and the change MUST
  be left uncommitted in the working tree — no commit, push, or pull request.

- Your final report MUST name the file path written to and the line added, so
  the user can review the placement without searching for it.

## Instructions

1.  Fetch and read the supplied URL. Extract the page title and enough of the
    content to judge what the resource is for.

2.  Choose a link label. Prefer the site or product name alone, adding a brief
    qualifier only where the name by itself is ambiguous.

3.  Find the most appropriate category for the resource. All pages live flat in
    `src/modules/ROOT/pages/`, and are organized by hub pages that link to
    narrower pages with `xref:`. Start at the hubs listed at the top of
    `src/modules/ROOT/pages/index.adoc`, and follow the best-matching `xref:`
    from each hub to the next, narrower page. The A–Z listing further down
    `index.adoc` is a quick way to spot candidates by title. Read candidate
    pages until the best fit is clear.

    Prefer the narrowest matching page over the hubs that link to it. But where
    the resource fits a hub and none of its narrower pages, use the hub. Where
    it fits neither, you MAY create a new category page:

    - Give it a self-describing title, eg. `= Rust web frameworks` rather than
      `= Web frameworks` if it's specific to Rust.
    - Name the file after the title, in kebab-case, omitting any
      parenthetical, eg. `rust-web-frameworks.adoc`.
    - Link to it from the hub (or hubs) it belongs under, matching the format
      of the surrounding entries.

4.  Where you have low confidence in the chosen category, or two or more
    candidates are equally good, prompt the user to make the final decision
    rather than guessing.

5.  Add the bookmark as a new bullet, using AsciiDoc link syntax:

    ```adoc
    * https://example.com/[Example]
    ```

    Place the entry in a sensible position within the list — usually
    alphabetically, or grouped with similar items — following the pattern of
    the surrounding file.

6.  Update `src/modules/ROOT/nav.adoc` and `src/modules/ROOT/pages/index.adoc`
    only if you created a new page. Add an `xref:` entry to each, in
    alphabetical order by title, matching the surrounding entries. Most
    additions land on an existing page, in which case neither file needs to
    change.

7.  Verify the change by reading the modified page back. Report the exact file
    path and the line added.

## Rules

- You MUST file each bookmark on the narrowest page that matches the
  resource. A link parked on a broad hub page is effectively lost among
  broader entries.

- You MUST use AsciiDoc link syntax of the form `* https://host/path[Label]`,
  because the published site renders these pages through Antora and a bare URL
  produces no label.

- You SHOULD add only a single bookmark per invocation, unless the user
  supplies several URLs at once.

- You MUST NOT reorder, reword, or reformat existing entries. Adding a
  bookmark is an insertion, and unrelated churn makes the change hard to
  review.

## Edge cases

- The URL is unreachable, or returns an error status. Stop and report the
  failure. Do not file a bookmark for a page you could not read.

- The same URL is already listed somewhere in the collection. Stop and report
  the existing entry and its file path, rather than duplicating it.

- The target page is divided into sub-sections. Place the bookmark in the
  section that best matches the resource. Where no section is clearly
  appropriate, add it to the top-level list at the start of the page.

## Examples

- The user says: "Add bookmark: https://caddyserver.com/". You fetch the page,
  identify Caddy as a web server, and add `* https://caddyserver.com/[Caddy]`
  to `src/modules/ROOT/pages/web-http-servers.adoc`.
