# Bookmark

Files a single web resource into the bookmarks collection.

Given a URL, the agent fetches the page, works out what the resource is,
browses the hub pages in `src/modules/ROOT/pages/` to find the best-fit page,
and inserts an AsciiDoc bullet into that page.

## Interactivity

This skill is interactive and not intended for away-from-keyboard use cases.

Where the agent has low confidence in the category it has chosen, or two or more
categories are equally good candidates to place the bookmark, the agent is
instructed to stop and ask the user to make the call.

The agent may also ask for the URL itself, if that is not clear from the
conversation.

## How to invoke

> Bookmark https://example.com/

> Add this to my bookmarks.

You can steer the placement by naming a category in the prompt, eg.
"add https://example.com/ under Web/HTTP servers".

## Outcomes

One category page gains a new bullet linking to the resource. The agent updates
`src/modules/ROOT/nav.adoc` and the A–Z listing in
`src/modules/ROOT/pages/index.adoc` only in the rarer case that it had to create
a new category page.

The agent reports the file it changed and the line it added. It leaves the
change uncommitted in the working tree.

## Recommended models

A fast, cheap utility model is sufficient. Nothing here calls for extended
reasoning.
