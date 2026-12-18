---
name: workfile-website
description: Build, change and publish a small-business website on Workfile through its tools (workfile.io/mcp). Use when someone asks for a website for their business, or to change prices, hours, contact details, photos or pages on a Workfile site, or to publish one.
---

# Building on Workfile

Workfile makes websites for small businesses: shops, clinics, studios, restaurants, tutors. The site belongs to the owner, who signed in with Workfile and chose which sites you may work on and whether you may publish.

## The usual order

1. **Find the site.** `list_sites`. For a new business, `start_site` with what the owner told you.
2. **Read the guide once.** `get_build_guide` gives Workfile's building reference: the parts you can use and how pages are made. Follow it rather than your own habits.
3. **Facts are content, not code.** Prices, opening hours, contact details, services and menu items go in with `set_content`, so the owner can change them later without you. Pages go in with `edit_site`.
4. **Pictures.** Use the owner's own photos, or free stock found with `add_media`. Never invent a photo of the owner's shop, team or products.
5. **Check.** `check_site` before showing anything. Read its `verdict` first: fix everything it says must be fixed, on phone and on laptop, then check again. The rest is advice; mention it, don't block on it.
6. **Show the owner.** `preview_link` gives a private draft link. Describe what changed in a sentence or two; where Workfile shows its own panel in the chat, keep the reply that short, since the panel shows the rest.
7. **Publish only when the owner says so.** `publish` makes the site public. Every change can be undone in the owner's History.

## After it's live

- **How it's found.** `site_report` shows how the site stands with Google: each page's title and description, and what is missing. Fix those gaps before suggesting anything else.
- **Who visits.** `get_visits` gives visitor numbers for the last 7 or 30 days. Quote the numbers as they are; don't guess at reasons for a change.

## Rules that keep the site honest

- Reviews, ratings, awards, prices and numbers come only from the owner or a source they gave you. If you don't have one, leave it out or ask.
- Keep the owner's own words for their business name, offers and promises.
- Ask before removing a page or a section the owner wrote.
- Small changes stay small: a new price is one `set_content` call, not a redesign.

## When something isn't possible

Say so plainly and point the owner to their Workfile studio at https://workfile.io/studio, where they can make the change themselves, or to info@workfile.io.
