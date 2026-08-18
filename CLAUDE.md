# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this project is

A single-page memorial website for Miriam Ngozi Tasker (May 3, 1956 – March 4, 2026),
built by her family. Visitors can leave a condolence message, upload a photo, and RSVP
to one of two services (Los Angeles memorial, Lithia Springs GA graveside).

This is a personal, grief-adjacent project. Copy changes affect a real family's memorial
page — treat wording, names, dates, and service details as facts to preserve exactly,
never as placeholder text to "improve." Do not invent biographical details, quotes,
dates, or venue information. If something is unknown, the page says
"To be confirmed" — leave it that way unless the user supplies the real value.

## Repository layout

```
index.html              # The live page. Supabase-backed. This is what ships.
condolence_miriam.html  # Earlier prototype. Formspree + localStorage. Not wired up.
README.md               # One line, title only.
```

There is no build system, no package.json, no dependencies to install, and no tests.
Every file is a standalone, self-contained HTML document: markup, CSS in a single
`<style>` block, and JS in a single `<script>` block at the end of `<body>`.

### `index.html` — the current page

The only file to edit unless the user explicitly asks about the prototype.

- **Backend:** Supabase, loaded from CDN (`@supabase/supabase-js@2`), initialized inline
  with a hardcoded project URL and anon key.
- **Structure:** full-viewport hero → one `.section` containing a three-tab interface
  (Leave a Message / Share a Photo / RSVP to Service) → footer.
- **Tabs** are plain `onclick="switchTab(name, this)"` handlers toggling an `.active`
  class on `.tab-panel` / `.tab-btn`. Switching to a tab re-fetches its data.

### `condolence_miriam.html` — the prototype

Same visual design, expanded/pretty-printed CSS. Differs functionally:

- Submits to **Formspree**, with unreplaced placeholders
  (`REPLACE_WITH_FORMSPREE_ENDPOINT`, `REPLACE_WITH_FORMSPREE_RSVP_ENDPOINT`).
- Photo sharing is just an outbound link to a Google Drive folder
  (`REPLACE_WITH_GOOGLE_DRIVE_FOLDER_LINK`), also unreplaced.
- Message wall is `localStorage`-only, so messages are visible only to their author.
- On a failed `fetch` it silently shows the success message anyway (a demo fallback).
- Calls the GA service "Atlanta Graveside Service"; `index.html` says
  "Lithia Springs Graveside." `index.html` is authoritative.

Keep this file as the historical prototype. Do not port `index.html` changes into it,
and do not delete it, without being asked.

## Supabase data model

Inferred from the queries in `index.html` — there are no migrations in this repo, so the
real schema lives in the Supabase dashboard. Verify before assuming.

**Table `memories`** — backs both the message wall and the photo gallery.

| column | notes |
|---|---|
| `name` | first + last joined with a space, trimmed |
| `message` | condolence text (max 1000 chars), or the photo caption, or the literal `'Shared a photo'` when no caption is given |
| `show_on_page` | boolean opt-in; message wall filters on `= true`. Photo rows are inserted with `true` regardless. |
| `photo_url` | public storage URL; `null` for text-only messages |
| `created_at` | timestamp, used for `order(... ascending: false)` |

**Table `rsvps`**: `name`, `email`, `attending` (`'Los Angeles Memorial'`,
`'Lithia Springs Graveside'`, or `'Not specified'`), `guest_count` (int; the "5+" option
has `value="6"`).

**Storage bucket `memorial-photos`**: public bucket. Filenames are
`Date.now() + '_' + random + '.' + ext`. `upsert: false`, `cacheControl: '3600'`.

Reads and writes go straight from the browser with the anon key, so **Row Level Security
policies are the only access control**. Any change that adds a table, a column, or a new
query needs matching RLS policies in the Supabase dashboard — flag this to the user
rather than assuming it is handled.

## Conventions to follow

- **Never introduce a build step, framework, bundler, or npm dependency.** The page is
  meant to be droppable on any static host. New third-party code goes in via CDN
  `<script>` tag, and only if the user asks for it.
- **Style stays inline** in the existing `<style>` block. `index.html`'s CSS is written
  one-rule-per-line with no spaces after colons; match that density when editing it.
  `condolence_miriam.html` uses expanded formatting — match whichever file you are in.
- **Use the CSS custom properties** in `:root` (`--cream`, `--ivory`, `--gold`,
  `--gold-light`, `--deep`, `--brown`, `--sage`, `--muted`, `--border`, `--white`).
  Do not hardcode new hex values; the palette is deliberate.
- **Typography:** `Cormorant Garamond` (serif, italic accents) for display text,
  `Jost` (300/400/500) for body and UI. Both from Google Fonts. Labels and buttons are
  uppercase with wide letter-spacing.
- **Escape all user content** before inserting it into the DOM. Both files define a
  textNode-based escaper — `esc()` in `index.html`, `escapeHtml()` in
  `condolence_miriam.html`. Every interpolation of a name, message, caption, or URL
  must go through it. Never hand-build HTML from Supabase data without it.
- **Vanilla JS only**: `async/await` on the Supabase client, `getElementById`,
  `addEventListener` for form submits, inline `onclick`/`oninput` for tabs and cards.
  No modules, no `class`, no framework idioms.
- **Form submit pattern:** `preventDefault()` → disable the button and swap its label to
  a progress verb → await the insert → on error `alert()` the message and re-enable the
  button → on success hide the form and reveal the matching `.success-msg` div.
  Keep this shape for any new form.
- **Animation:** an `IntersectionObserver` adds `.visible` to `.reveal` elements once and
  unobserves. Add `class="reveal"` to new sections rather than writing new observers.
- **Responsive:** grids collapse to one column at `max-width: 600px`. Test narrow
  widths — most visitors arrive on a phone from a shared link.

## Working on this repo

- **Verify changes by opening the file in a browser.** There is nothing to run or lint.
  Form submissions and the message wall need network access to Supabase; without it the
  page still renders and the wall shows "Be the first to leave a message."
- **The Supabase anon key in `index.html` is public by design** (it is what the browser
  ships). Do not treat finding it as a leak to fix, do not rotate or scrub it
  unprompted, and never add a service-role key to any file in this repo.
- **Do not collect more personal data** than the existing forms do, and do not add
  analytics, tracking pixels, or third-party embeds.
- **Git:** work on the branch the task assigns, commit with a clear message, and push
  with `git push -u origin <branch>`. Open a pull request only when asked.
