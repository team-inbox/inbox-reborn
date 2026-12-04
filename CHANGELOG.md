# Changelog

All notable changes to the Inbox Reborn theme for Gmail™, grouped by release era.
PR numbers reference [pull requests on GitHub](https://github.com/team-inbox/inbox-reborn/pulls).

## 2.6.2 — December 2026

- In dark mode, text you copy from an email and paste into a reply no
  longer sends as black text on a dark gray block. Copied text now keeps
  light mode's colors, the same as with dark mode off.

## 2.6.1 — November 2026

- On wide screens with the reading pane on the right, the top toolbar
  (select all, refresh, paging) now fills the area instead of floating in
  the middle as the window grows, and the select-all box lines up over
  the rows' checkboxes.
- The selected row stands out in light and dark mode: a tinted fill and a
  thicker blue bar, so it no longer looks like a read or unread row
  (#146).

## 2.6.0 — November 2026

- A trash can beside the "Mark all as done" check mark, on each date
  heading and on each bundle when you hover it. It deletes the whole group
  or bundle instead of archiving it. Pinned emails stay, and Gmail's Undo
  brings the rest back. Turn **Trash button** off in the settings if you
  don't want it (#144).

## 2.5.1 — November 2026

- Inbox stays at the top of the left menu. On some accounts Gmail puts the
  Inbox row in the same list as Sent and Drafts, and it dropped to the
  bottom, under All Mail (#142).

## 2.5.0 — November 2026

- An arrow beside each section title in the left menu (Bundled in the
  inbox, Unbundled) folds that section up and out again; the title toggles
  too, and the arrow takes Enter and Space. The titles keep their place and
  font: the arrow sits in the gutter left of the text. Each fold is kept in
  the extension's storage, so every Gmail tab follows it; a label can still
  be dragged onto a folded title. The arrows are drawn in the title's own
  color, so they read in light and dark mode alike.
- The Purchases, Travel and Finance bundles form with the rest of the inbox
  on a reload instead of a couple of seconds after it, during which their
  mail sat loose in the list. The page script remembers the thread ids of
  its last answer (ids only, per account slot, in the page's local storage)
  and hands them over at once; the fresh search follows and corrects what
  changed, and it now starts as soon as Gmail's first sync request is seen
  rather than half a second after it answers.
- The Travel bundle takes in the travel labels the Travel row already lists
  (labels with trip, travel, cruise, flight, vacation or hotel in the name):
  its search is now `in:inbox {category:travel label:Cruise}` instead of
  `in:inbox category:travel`, so a Cruise email moved to the inbox bundles
  under Travel, and clicking the bundle opens the same search. The search is
  sent again when a travel label is made or renamed. Google offers no way to
  file mail under Travel by hand, so this is the way in; the manual's bundle
  pages say so.
- The Travel and Finance rows in the left menu come back when every category
  is hidden from the label list in Gmail's settings (Labels, "Show in label
  list"). They were copies of one of Gmail's category rows, so with none drawn
  they went too; now they are copied from a system row (Sent, Drafts, Inbox
  or Snoozed) instead, and with the label sections off they go to the top of
  the label list since there is no category group.
- The page title over the Gmail logo (Inbox, Snoozed, Done, Social...) comes
  from the extension's own messages file (`_locales`) in the user's language
  instead of English strings fixed in the stylesheet. English is the first
  locale; translations are a messages file each.
- In dark mode the compose window is styled by class, like the inline reply,
  instead of being inverted as a whole: pictures and emoji keep their colors,
  the Send row stays where Gmail puts it, and the standard dark menus and
  icons apply inside it. Message bodies keep their inversion, since they are
  the sender's HTML and would otherwise render white.
- Robustness and performance pass, from a review of the whole extension:
  - The options are read once per page load instead of being asked of the
    service worker four times a second, and a tab left open across an
    extension update stops its timers quietly instead of throwing
    "Extension context invalidated" four times a second until reloaded.
  - A label name with a double quote in it no longer breaks the list pass
    (bundle lookups now escape the name), and a row Gmail takes out mid-pass
    no longer aborts the pass with an `insertBefore` error.
  - Two leaks are closed: a `hashchange` listener added every time the Done
    row was rebuilt, and a new `ResizeObserver` on every side-panel click.
  - The idle label-list and label-icon rewrites (twice a second, a needless
    style invalidation) are gone.
  - The Purchases/Travel/Finance searches time out instead of hanging
    category refreshes for good, re-run when a list loads mid-refresh, and
    back off after failures instead of retrying on every list load.
  - The settings popup keeps its controls inert until the stored settings
    are shown, so a slow answer from the service worker can no longer be
    saved over the real settings as blank defaults, and "Saved" now waits
    for the write to land.
  - `src/style.css` lost 590 lines of rules that a later rule with the same
    selector always overrode (five stacked rewrites of the theme-picker
    dialog among them), nine empty blocks, unused custom properties and
    no-op scrollbar transitions. Verified against computed-style snapshots
    of the inbox, a bundle, an open conversation, compose and the theme
    picker in both light and dark mode: no element's style changed.
  - Chrome injects on `https://mail.google.com/mail/*` like Firefox (so the
    sync-request patch stays off chat), declares the Chrome version that
    understands main-world content scripts, and Firefox drops four host
    permissions it never needed. The build skips dotfiles, reports the zip
    only once it is written, and rewrites the stylesheet's URL scheme for
    Firefox, which let 72 Firefox-only copies of Chrome rules go.
  - The sidebar's styling is keyed on a `data-inbox-nav` attribute the
    content script sets from what each row links to, instead of 109
    selectors on English tooltips, so the icons hold in other Gmail
    languages.
  - The universal font rule no longer reaches into message bodies, and its
    `font-size: 99.1%` is gone - a percentage on every element compounded
    with nesting depth, so the same text came out anywhere from 14px to
    12.3px. Text in Gmail's chrome is at its intended size again.
  - The stylesheet's dark-mode rules all sit in one DARK MODE section, in
    the order they were written, with the Firefox-only blocks made of them.
    The sidebar category palette, the one set of rules written to win over
    them, is the last section, for both themes. Every pair of rules that
    could tie was checked to keep its order, or shown never to meet in the
    live Gmail DOM, and the computed-style snapshots agree. The repeated
    colors (`#e8eaed`, the two near-identical icon grays) are tokens.
  - 36 selector lists that appeared twice are one rule each (stylelint's
    `no-duplicate-selectors` is back on), and a Firefox block for the
    Forums icon that the URL-scheme rewrite made a no-op is gone.
  - `npm run check:css` (part of `npm run lint` and CI) fails on a
    declaration a later rule with the same selector always overrides, so
    the dead rules this pass removed cannot creep back.
  - The content script is thirteen files under `src/content/`, one per
    concern, loaded in manifest order into one shared scope (no bundler).
    ESLint treats each file's bindings as globals for the others, and a
    test checks that both manifests agree, the set loads, no binding is
    declared twice, and none is unused across the set.
  - `docs/computed-style-check.js` is the computed-style snapshot helper
    this pass was verified with, for the next stylesheet change.
  - Gmail's loading page rewrites itself with `document.open()`, and Chrome
    then injects the content script a second time while the first copy's
    timers live on, so every periodic pass ran twice per tab (the selector
    health check logged twice). Each copy now stamps the document with a
    token and the older copy retires when it sees a newer one.
- An open email's message headers show Inbox's pin instead of Gmail's star,
  in both themes: gray until pinned, then the color of the star type in use,
  as on the list rows. Dark mode drew a star there; light mode left Gmail's.
- In dark mode, the emoji-react button on a message Gmail won't let you
  react to (lists and notifications) is dimmed the way light mode dims it,
  instead of reading as a live button.
- An online manual, with screenshots, at https://team-inbox.github.io/inbox-reborn/
  (source in `website/`, built with Docusaurus and published by GitHub Pages on every
  push to master). The settings popup's footer links to it.
- Each email sits in one bundle, as in Inbox. A conversation that Gmail chipped
  with both Updates and Forums (it sorts every message on its own) used to show
  up in both bundles and be counted twice; now a label of your own wins over the
  categories, and between categories Inbox's order decides, so it bundles under
  Updates only.
- The left menu's labels are split the way Inbox split them: **Bundled in
  the inbox** (Travel, Purchases, Finance, Social, Updates, Forums,
  Promotions, then every label that bundles) and **Unbundled**. Drag a label
  up into Bundled in the inbox to bundle its emails, and back down to show
  them one by one. The label's mail goes with it: dragged down, its inbox
  mail is archived and remembered; dragged up, you're asked, then exactly
  those conversations come back to the inbox. With nothing remembered,
  you're shown the archived mail and asked before all of it moves in - all
  through Gmail's own list, a page at a time, so Gmail's Undo still works.
  The categories drag too, mail and all: Promotions dragged to Unbundled
  stops bundling and its emails show as ordinary rows, until it is dragged
  back. As in Inbox, every label starts out in Unbundled, so **label bundles
  from earlier versions come back once you drag those labels up**; the
  categories start out bundled. The choices are saved per account. A nested label goes with the label it is nested under, and labels
  nested under an `Unbundled` label stay unbundled as they always did. Shown
  while bundling is on.
- Your own labels always get Inbox's stacked-envelopes bundle icon, in the
  left menu and on their bundles. A label called Cruise or Taxes no longer
  borrows the Travel plane or the Finance chart - those belong to the
  categories. Travel-named labels still show up under Travel.
- The Pinned switch in the header is drawn as Inbox drew it: off is a
  lighter-blue thumb with a white pin leaning right on a dark track; on
  lights the thumb up white with a blue pin. Same in dark mode on the darker
  header blue.
- The settings popup is redesigned: Stock Inbox up front as the recommended
  choice, then Dark mode, Reminders and Gravatar photos; everything else sits
  under Customize (Bundles, Email list, Left menu), which opens by itself when
  Stock Inbox is off. Settings read as what they show ("Dates on emails",
  "Show in the left menu") instead of six "Hide" switches, Reminders is a
  three-way choice, Gravatar waits for Avatars, and the popup no longer
  flashes light before dark mode applies. Existing settings carry over.
- A new dark-mode empty-inbox moon, drawn to match Google's sun: a two-tone
  gray crescent with a thin light outline, stars, and the sun's cloud and
  long shadow, at the sun's exact size (the old one was taller than its
  frame and got clipped).
- A new Stock Inbox switch, on for new installs, sets everything to Inbox's
  own behavior at once: bundles (Purchases, Travel and Finance included),
  avatars, no dates in the list and Inbox's left menu. Turning it on also
  turns on Gravatar photos; new installs start with Gravatar off. Changing one of those
  settings turns it off; existing installs keep their settings.
- Purchases, Travel and Finance bundles show as soon as Gmail loads, even
  before Gmail has loaded another list - no need to open those pages first.
- The compose speed dial fills itself from your newest sent mail each time
  Gmail loads - no need to open Sent first, in any browser.
- Opening Sent or a label page no longer empties the Purchases, Travel and
  Finance bundles until Gmail loads the inbox again.
- Hovering an email shows Inbox's actions in Inbox's order: Pin, Snooze,
  Trash, Done, and a new ⋮ that opens the same menu as right-clicking the
  email. Mark as read / unread moved into that menu. Closing the Snooze
  picker by clicking elsewhere no longer leaves that email's actions (and a
  pressed Snooze) showing - Gmail never cleared them.
- Trash uses Inbox's solid trash can: in the left menu, on hover, on the
  toolbar's Delete (an open email, or selected emails), on the "In Trash"
  marker beside each email in Trash, and on Discard draft in the compose
  window and in replies.
- Hovering the compose button shows "Compose", and the reminder button
  "Reminder", like the speed-dial contacts' names.
- The reminder button stays hidden until you hover the compose button,
  then fans out with the recent contacts, like Inbox's speed dial.
- The Hide settings can hide the Travel and Finance rows in the left menu.
- A new Hide setting removes the date and time from emails in the list, as
  Inbox did - the date groups carry it. Subjects and snippets run on to
  where bundle senders end. Open emails still show their date and time.
- Purchases, Travel and Finance bundles are back: turn them on under Email
  Bundling. Gmail has no chip for these, so the extension runs Gmail's own
  Purchases, Travel and Finance searches for your inbox and bundles what they
  find, like those pages in the left menu list. An email Gmail files under
  both Updates and Finance goes to the Finance bundle only.
- Hovering a bundle shows a sweep, which marks the whole bundle done
  (pinned emails stay), and a ⋮ menu with Gmail's actions - Delete, Mark
  as read, Snooze, Move to, Labels and the rest - for every email in it.
- Bundles sit in the date group of their newest email, like Inbox. The
  "Move bundles to top of inbox" setting is replaced by "Show bundles in
  Today", which puts every bundle at the top of Today instead of above
  the date groups.
- Compose windows sit flush on the bottom edge with square corners, with
  the Send row down at the bottom, and the rightmost one no longer butts up
  against the compose button.
- The Send button is the same blue as the inbox's top bar, in light and
  dark mode.

- With an email open from a label (or on a label's second page), the top
  bar showed part of the email's id or "p2" instead of the label's name.
- Opening a compose window no longer makes the inbox's bundles disappear
  (or the Pinned switch, the Done and Reminders highlights and the page
  title act as if you'd left the page). Gmail adds "?compose=…" to the
  address while composing, and that was read as a different page.

- In dark mode, the Remove label button (in the toolbar on a label's page
  once emails are selected) showed as a white square. It's now the same
  light gray icon as the buttons next to it.

- Bundle rows are built without `innerHTML`, so a sender's display name or a
  label name is always shown as text and never read as HTML. The Firefox
  manifest declares its data use (sender domains and Gravatar hashes from
  the page, sent only for avatars), so Mozilla's linter reports no warnings.
- Each label's ⋮ menu in the left menu (Label color, Show/Hide, Edit,
  Remove label) can be reached again. It sat past the edge of the menu,
  and in dark mode it was black on black.

- The options' hide switches now share one "Hide" section: Priority Inbox
  headings, AI Inbox, and a new All Mail switch.
- The left menu has a Reminders row, with Inbox's pointing-finger icon. It
  opens your starred inbox mail plus emails to yourself with "reminder" in
  the subject.
- The menu now reads Drafts, Sent, Reminders, Trash, Spam, then All Mail.
  The old reorder had stopped working when Gmail changed its menu markup.
  The new one uses CSS, because moving Gmail's rows made it draw All Mail
  twice. The divider under the group follows the last row shown.

- The Archive check mark didn't match the icons next to it, in the toolbar
  and in the buttons that appear when you hover an email: it was a lighter
  gray, Gmail dims it to 43% in the toolbar and (on search pages such as
  Travel or an open bundle) on hover, and in dark mode the toolbar one
  vanished on those pages. It's now the same color and strength
  as its neighbors in both themes.
- In dark mode, category bundles (a "Cruise" bundle's plane, Finance's chart,
  and so on) keep their colors instead of all turning light gray.

- Dragging emails onto Social, Updates, Forums or Promotions in the left menu
  now files them there the way Inbox did: they stay in the inbox and change
  category, with Gmail's "Undo" toast. Gmail's own drop there archived the
  email, so it never showed up under that category. Purchases can't take
  drops; Gmail sorts it itself and offers no way to assign it by hand.
- Labels in the left menu use Inbox's icons instead of Gmail's label tag:
  the stacked envelopes, or the same travel, purchases, finance or category
  icon the label's bundle shows in the inbox (a "Taxes" label gets the green
  finance chart). Labels you've colored keep their color. Labels with a
  travel word in the name (trip, travel, cruise, flight, vacation, hotel) get
  the plane, in the menu and on their bundle.
- The left menu's categories now read like Inbox's: Travel, Purchases,
  Finance, Social, Updates, Forums, Promotions. Gmail still sorts mail into
  Travel and Finance but never listed them (and won't let you create a
  "Travel" label - it's reserved). Travel opens Gmail's hidden Travel page,
  plus the mail in any of your labels with a travel word in the name (a
  "Cruise" or "Flights" label); Finance opens a search for that category.
  Both get Inbox's icons and their own colored top bar.

## 2.4.2 — October 2026

- The top bar title read "Inbox" on Spam, Trash, Sent, Drafts and the other
  built-in pages. Gmail added a hidden copy of its logo link to the header,
  and the extension was renaming the hidden one; it now renames the one you see.
- The top bar on Social, Updates, Forums and Promotions now takes the same
  color as that category's icon in the left menu (a darker shade in dark
  mode). Purchases, which showed a gray bar titled "Inbox", gets its own
  brown bar and title.
- In dark mode, the Manage subscriptions, Manage labels and Create new label
  icons in the left menu were faint dark-gray glyphs; they now use the same
  light gray as Sent, Drafts and the rest of the menu.
- In dark mode, the New label dialog's name field and the new-message Insert
  link boxes showed a gray bar inside their outline; they're now single clean
  fields, and the Insert link popup no longer sits on a square box behind its
  rounded card.
- In dark mode, the Quick settings panel's "Theme" heading was nearly
  invisible, and its section dividers and "See all settings" outline were
  glaring white; all now match the rest of the dark palette. Its unselected
  radio buttons, close (X) and help (?) icons were black on the dark panel and
  are now light gray, the Conversation view checkbox is a clean blue box
  instead of a washed-out one, its scrollbar is a visible gray instead of
  near-black, and the selected option's label no longer sits out of line.
- In dark mode, the Google apps menu (the 9-dot "Your favorites" grid) opened
  bright white. It's a Google-hosted frame the stylesheet can't reach, so the
  extension now asks Google for its own dark version of it.
- In dark mode, the advanced search panel (the sliders button in the search
  bar) had bright white fields, dim labels, near-invisible checkboxes and black
  icons. The fields are now dark underlined inputs like Gmail's, labels,
  checkboxes and icons are readable, and the date picker it opens is dark too.
- In dark mode, the search box's suggestion list had near-black icons (recent
  searches, emails, attachment paperclips, "All search results") and bright
  white separator lines. The icons are now light and the lines muted, and a
  selected filter chip's tick is a light blue instead of near-invisible dark
  blue.
- In dark mode, the new-message formatting dropdowns (text alignment and the
  overflow formatting menu) showed faint, washed-out icons, and the font and
  text size menus' check mark was black; both are now light and readable.
- In dark mode, more of the new-message toolbar's popups now read properly:
  the emoji picker's top section is dark instead of white, the Drive and
  Insert photo pickers dim Gmail behind them instead of washing it out (the
  pickers themselves stay light, since they're Google's own pages), the
  confidential mode dialog's headings, options, date and help icon are
  readable, and the signature and ⋮ menus no longer show a black check mark
  or bright divider lines.
- In dark mode, replying in a conversation looked off: the More options
  (⋮) dots, the Send button's arrow, the reply-type arrow and the pop-out
  icon were dark and faint, and pressed buttons (Help me write, an open ⋮
  menu) showed a pale white-blue patch. The icons are now light and pressed
  buttons get a dark blue tint.
- In dark mode, the submenu arrows beside "Move to" and "Label as" in an
  email's right-click menu were black; they're now light like the menu icons.
- In dark mode, empty folders (e.g. Drafts) showed Gmail's "You don't have
  any saved drafts…" text over the moon picture; it's hidden again, as in
  light mode.
- In dark mode, the trash-can marker on each row in Trash was black; it's
  now light gray.
- In dark mode, the icon beside Scheduled's "Messages in Scheduled will be
  sent at their scheduled time." notice was black; it's now light gray.

## 2.4.1 — October 2026

- Collapsing the left menu (☰) left two stray divider lines behind; the menu now
  disappears completely, like Inbox's drawer.

## 2.4.0 — October 2026

### Inbox features (`feat/inbox-features-2.4.0`)

- **Sweep** — a ✓ button on each date heading marks the whole group done
  (archives it), leaving pinned emails in place. It presses Gmail's own
  Archive, so Gmail's Undo brings everything back; a bundle in the group is
  swept with it
- **Pinned switch** in the header, after Inbox's pin toggle — shows pinned
  (starred) inbox mail plus reminders (following the Reminders option), with
  a "Pinned" title; it tracks the view however you get there
- **Speed dial** — hovering the compose button fans out your three most
  recent recipients above the reminder button, newest nearest compose; a
  label with name and address shows instantly on hover, and a click starts
  an email to them. Contacts are learned at Send and from the Sent list
  (open Sent once on a fresh install), and stay in local storage
- **Sender pictures** on avatars — in the thread list, open conversations
  (replacing Gmail's letter circles) and the speed dial. First found wins:
  a Google profile photo Gmail has already shown, the brand's BIMI logo,
  Gravatar (new opt-in option), then the company site's icon. Results are
  remembered across reloads and lookups are queued, so pictures appear
  immediately after the first load
- **Hide AI Inbox** option removes Gmail's AI Inbox row from the menu
- Inbox-style menu: Starred removed from the top group (Inbox, Snoozed,
  Done), Purchases / Social / Updates / Forums / Promotions in their Inbox
  colors, Roboto 14px text with a bold selected row, Material grey icons,
  and the menu offset below the header like Inbox's

### Fixes

- Toolbar: Gmail's new inline-SVG mark-as-unread icon and the remove-label
  icon are light in dark mode; compose title bar minimize / full screen /
  close no longer draw two overlapping glyphs in light mode
- Unstarred pin matches the other row actions in dark mode; the "View Pull
  Request" style quick-action arrow is a blue glyph instead of a black sprite
- Starred detection updated for Gmail's markup (starred rows lost
  `.T-KT-Jp`), so starred mail stays out of bundles again
- Bundles could form in Sent (and other views) while switching views; the
  inbox is now detected from the URL, foreign rows are never bundled, and
  stray bundles are removed
- Reminders kept their icon after leaving and revisiting a view
- Dark mode: unread rows get their own divider line, so a run of unread mail
  no longer merges into one block
- Sidebar icons no longer show Gmail's sprite through the mask as a second
  tone; the open-conversation toolbar strip matches the page background
- Slow Gmail loads no longer disable features (waits up to 30s)
- Site-icon avatars fill the circle with their edge trimmed, so baked-in
  rings and soft edges don't show as a halo

### Tooling (`chore/ci-checks`, #117)

- CI runs Mozilla's addons-linter on the Firefox package, unit tests for the
  date headings, a version check across all four version files, and a
  missing-image check; `npm run verify` runs the same locally

## 2.3.0 — October 2026

### Thread list (`fix/dark-mode-polish-2026-10`)

- New "This week" date group between Yesterday and This month (weeks start
  on Sunday; the group is skipped when it would be empty)
- Yesterday now works across month and year boundaries - on the 1st,
  yesterday's mail no longer lands under last month's name (or "Last year"
  on January 1st)
- Date groups no longer collapse into a single list after a Gmail refresh:
  Gmail keeps other views' lists hidden in the DOM, and dates were being
  compared across them, so the visible inbox read as snoozed and fell under
  one label. Each list is now grouped on its own, and stale group headers
  left behind by shifted rows are removed
- Starred pins take the color of the star picked in Settings > Stars (all
  six stars and six badges, colors sampled from the Settings icons), in both
  themes; replaces the six per-color pin PNGs
- User-assigned label colors now show on sidebar label icons in both themes

### Dark mode polish (`fix/dark-mode-polish-2026-10`)

- HTML emails render through an invert filter instead of having their
  backgrounds and borders stripped, so buttons, borders, and dividers survive
  (photos are re-inverted to their true colors)
- Settings: the title/tab header is dark and full width, native buttons
  (Save Changes, Cancel, Export, Create new label, ...) are themed, and the
  outlined Workspace button and span links regain their accent color
- Icons brightened: menu checkboxes, search and snooze glyphs; the
  per-message More menu; Reply/Forward pills; compose titlebar buttons;
  Newer/Older chevrons (including disabled ones); the side panel "+" and
  hide arrow; the sidebar More chevron, Labels "+", and nested-label arrows;
  and the row checkbox shown when hovering an avatar
- AI Inbox icon sized, aligned, and colored to match the other sidebar icons
- Reading pane dividers and top edge toned down; attachment filename strip
  and dog-ear fixed; "View messages" / "delete forever" links in the
  deleted-messages notice use the link color; pager counter legible

## 2.2.0 — July 2026

### Dark mode live-testing polish (`fix/gmail-2026-wiz-churn`)

- Thread list contrast pass: row separators no longer glow (the light-mode
  card edge leaked into dark mode), and row text moved off pure white onto
  a gray ladder that keeps read/unread hierarchy visible
- Compose color-picker headings, the add-reaction button, and the
  formatting-toolbar dropdown arrows are now legible in dark mode
- Avatar circles are muted on dark rows (30% saturation, 80% brightness)
  and the three loudest palette fills were softened in both themes
- Avatar/checkbox hover swap no longer reflows the row: the checkbox
  overlays the avatar slot and the two trade visibility, hardening rows
  against hover stutter when other Gmail extensions are installed (#112)
- Six dark-mode defects from the DOM-dump audit: reply pills, the
  emoji-react button, the band under the thread list, the compose titlebar,
  the header search field, and Quick Settings selection borders

### Gmail mid-2026 DOM churn fixes (`fix/gmail-2026-wiz-churn`)

- Restored all sidebar icons after Gmail replaced its icon divs with inline
  SVGs: a normalizer re-tags the new markup so every existing icon rule keeps
  painting (structure-based, resilient to Gmail's hashed class renames)
- New spark icon for Gmail's AI Inbox row; restored the Purchases sidebar
  icon on Chrome (its rule was accidentally Firefox-only)
- Dark mode now also covers Gmail's rebuilt reply pills, message 3-dot
  button, action menus, and side panel (new markup styled alongside the old)
- Floating compose/reminder buttons re-anchored to the side panel's stable
  landmark markup, with width-based open/close detection
- Header retitling, compose To-field autofill, and the label-color observer
  re-anchored with stable-selector fallback chains
- Selector health check: the extension now verifies its Gmail hooks after
  load and names any broken ones in the console; a standalone DevTools
  checklist lives in `docs/selector-health-check.js`, and a full selector
  risk audit in `docs/gmail-selector-audit-2026-07.md`

### Standalone dark mode & options polish (`feat/dark-mode-and-options-polish`)

- Dark mode no longer depends on Gmail's own dark theme — the extension now themes
  menus, dialogs, the search overlay, toolbars, and the reading pane itself,
  using a palette inspired by Outlook Web's dark mode
- Fixed dark mode randomly turning off after a page refresh
- Replaced Gmail's sprite-based toolbar icons (archive, delete, report spam,
  mark read/unread, snooze, move to, labels, refresh, more, back arrow) with
  Google Material Symbols in a consistent light fill
- Replaced row hover action icons and the list-toolbar controls (select
  checkbox, dropdown arrows, pagination, split-pane toggle) with Material
  Symbols masks
- Fixed the message header star, Reply/Reply all/Forward pills, "Label as"
  menu text, and right-click context menu icons in dark mode
- Sidebar polish: monochrome Purchases icon in both themes, consistent icons
  for Manage subscriptions / Manage labels / Create new label
- Options now apply instantly — changing any option auto-refreshes Gmail
  (dark mode applies live without a refresh)
- Restored the missing bundle avatar images and fixed bundle icon colors for
  labels using Gmail's default chip color
- Documented how to recreate Inbox's default bundles in the README

### Tooling & CI (`chore/tooling-and-ci`)

- Added ESLint, Stylelint, and Prettier with an `npm run lint` entry point
- Added a GitHub Actions CI workflow
- npm scripts for zipped and unpacked Chrome/Firefox builds
- Slimmed the store zip and removed dead code

## 2.x — 2025

- **Dark Mode Avatar Email Fix** (#107) — fixed avatars in dark mode
- **BIMI avatars** (#106) — show senders' verified brand logos as avatars
- **Avatar fixes** (#100, #102, #104) — alignment, icon colors, and selector updates
- **Dark Mode Beta** (#98) — first built-in dark theme
- **Bundles to top** (#97) — option to move bundles to the top of the inbox
- **Unified Chrome + Firefox repo** (#95, #96) — single codebase with a build
  script (`build.js`) producing either browser's package
- **Color updates** (#92, #93) — top bar colors, label/bundle color fixes that
  respect user-defined label colors, old Inbox styling restored

## 1.x — 2024

- **Manifest V3** (#88) — migrated the extension off the deprecated MV2 platform
- Scoped the extension to the mail UI only (no more leaking into Chat/Meet pages)
- Toolbar centering and layout fixes for ultra-wide viewports
- Bundle and avatar selector fixes after Gmail class changes
- Option to hide Priority Inbox section headings (now off by default)

## 0.5.x–0.6.x — 2021–2023

- Returned to the Chrome Web Store (2021) and Firefox Add-ons (2023)
- Survived several rounds of Gmail DOM changes: email address selectors,
  bundle wrapper classes, compose button variants (#75, #76, and many hotfixes)
- Styled the new Gmail Mail/Chat/Spaces sidebar instead of hiding it
- Label/bundle color overhaul; finance-related label icons (`bank`, etc.)
- Reminders feature fixed repeatedly as Gmail changed underneath it
- Floating compose button made to coexist with the add-ons side panel
- "Bundle if only one email" option (2020)

## 0.4.x–0.5.x — 2019 (the foundation)

- **Email bundling linked to labels** (#37/#68) — the signature Inbox feature
- **Category bundle icons and colors** (#70) — colored icons for Purchases,
  Social, Updates, Forums, Promotions, Finance, Trips
- **Colored letter avatars** (#22) and avatar/checkbox alignment work
- **Options popup** (#76) — settings via the toolbar icon
- **Floating compose button** (#29), collapsible left menu
- **Dynamic header color/title per page** (#10)
- **Multiple inbox tabs support** (#83)
- Renamed to **Inbox Reborn** (v0.5.0, May 2019)
- First Chrome Web Store release (#82)

## 0.1–0.4 — 2018–2019 (inbox-in-gmail)

- Initial release (November 2018): group emails by date (Today, Yesterday,
  This month, …), reminders from self-sent emails, clean Inbox-style layout
- Calendar event cards with inline RSVP
- Reminder treatment options
