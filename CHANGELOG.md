# Changelog

What this fork ([varzager/triplec](https://github.com/varzager/triplec), branch
`sidebar-end-live-config-screens`) adds to
[MichaelNusair/triplec](https://github.com/MichaelNusair/triplec). Newest first. Changes
merged in from upstream are not listed: they are in its own history.

Every change to the fork adds an entry here, in the same commit.

## 2026-12-31

### Added

- **Sessions can be starred.** The ☆ on a session's row lists it under **Starred**, first in
  the sidebar, and it also stays in its project or group. Stars are kept on the server, in
  `groups.json`, so every device shows the same ones. One that has ended stays listed, and
  opening it carries the conversation on. (`appendStars` in `chat-service/public/mux.js`,
  `chat-service/groups.js`)

### Changed

- **Settings opens over the Mux, and going back is immediate.** It was a page of its own,
  so coming back loaded the Mux and every terminal again. It is now a layer that stays
  loaded once opened; Back, Escape and the browser's Back close it. The first load shows
  the shape of the page. Leaving Settings after an update loads the new version.
  (`openBox` in `chat-service/public/mux.js`, `chat-service/public/admin.js`)
- **Typing works while a terminal is still loading.** It was thrown away; it now goes in
  the message box, as with no connection, and Enter sends it once the session is there.
  With a server that is only slow, typed letters stay on screen until it answers, where
  they used to disappear after at most four seconds. (`offline` in
  `chat-service/public/term.js`, `silent` in `chat-service/public/predict.js`)

### Fixed

- **"Waiting for the server" no longer covers the input.** It shows at the top, as other
  messages do, and so do the browser page's. (`chat-service/public/mux.css`)
- **Scrolling slowly no longer shakes the text.** Each time the hand paused, the text went
  to the nearest whole row, which for a slow hand was back where it came from. It now
  stays exactly where it was left. It also no longer jumps a row or two a moment after
  stopping, when Claude had not followed the page's last small correction, nor slides far
  into empty space at the start of the history. (`chat-service/public/glide.js`)

## 2026-12-30

### Added

- **A terminal can be typed in with no connection.** What is typed goes in the message box;
  Enter keeps the message, shown above the box with Send and Edit, and it is sent once the
  session is back. By itself only to Claude's own prompt: at a menu, or in a shell, it
  waits for Send. A network that dies silently is noticed within about ten seconds, where
  it could take minutes, and what was typed at Claude in that time is kept as a draft.
  (`settleOutbox` in `chat-service/public/term.js`; `ping` in `chat-service/terminal.js`)

### Changed

- **Nothing lies over what you type.** Loading and Reconnecting are said in the pane's
  header (the bar, for a terminal on its own) instead of over the terminal's last row, and
  messages show at the top of the window. (`showStatus` in `chat-service/public/term.js`)

### Fixed

- **Scrolling up while Claude writes no longer moves the text about.** Claude, busy
  writing, draws a scroll later than the page waited for it, so the page took it for
  nothing: it asked again, found a false end of the history, or let go too soon and showed
  the rest as a jump. It now waits for what it asked for, lands on the row the wheel asked
  for, also after a fast flick, and a flick to the bottom stays with the newest line
  instead of being pulled back up. (`chat-service/public/glide.js`)

## 2026-12-29

### Added

- **A link opens any tmux session in the Mux**: `/chat/mux?tmux=<name>`, so another page can
  point at one. It joins, never starts; one that has ended is said.
  (`arrive` in `chat-service/public/mux.js`)

### Fixed

- **Letters no longer shift as you type.** What is drawn ahead of the echo sat on the cell
  grid, while the terminal's own letters drift off it, about a pixel by column 50, so each
  one jumped when its echo came. It now starts where the terminal's letters end and is
  spaced as they are. The rows the wheel slides had the same small jump.
  (`edge` in `chat-service/public/predict.js`; `chat-service/public/glide.js`)

## 2026-12-28

### Added

- **Tabs for a session's tmux windows**, under the pane's header, when it has more than one:
  a session named after its Claude could be showing a shell, with only `Ctrl+B 0` to get
  back. A Claude's tab says Claude, or its title when there are several. Switching is
  tmux's own, so it shows everywhere the session is open.
  (`paintWindows` in `chat-service/public/mux.js`; `/api/tasks/window`, `showWindow` in
  `chat-service/tasks.js`)
- **Scrolling a terminal is smooth, however far away the box is.** The text follows the
  wheel at once, by the pixel, where it used to answer a round trip later in jumps. The
  rows seen are kept in the page and slid over the terminal, while the real screen is
  driven slightly ahead to fetch the next ones. It works for Claude and for a shell's
  history. Split tmux panes, and programs that do not scroll by rows, scroll as before.
  (`chat-service/public/glide.js`; the `scrolled` answer in `chat-service/terminal.js`)

### Fixed

- **The Mux stopped loading with a pane open from last time** and the sidebar listing
  sessions: the window tabs read the session list before it had arrived.
  (`paintWindows` in `chat-service/public/mux.js`)

### Changed

- **The sessions on screen stand out in the sidebar**: a coloured bar and a tint, stronger
  for the pane that has the keyboard.
  (`.on-screen` and `.in-focus` in `chat-service/public/mux.css`)
- **Removing a custom group is an × that always asks first**, in a dialog of the page's own;
  it was a − that asked only when the group had sessions in it. They keep running either
  way. (`askFirst` in `chat-service/public/mux.js`)

## 2026-12-27

### Added

- **Switching back to a session is instant.** A terminal you switch away from in a pane
  stays connected, hidden, so returning to it shows it as it is now, with no black screen
  and no reconnect. Ten are kept at most, two on a phone, and the ones left longest ago go
  first. A hidden terminal never resizes its tmux session.
  (`leaveFrame` and `useKept` in `chat-service/public/mux.js`)
- **The first opening of a session shows its last screen at once**, with a "Loading…" bar
  over the last row until the live session arrives. Keys typed before that are not sent,
  because the picture may be old. The Mux reads all the screens every three seconds, and
  they are kept in memory only.
  (`GET /api/term/screens`; `terminalScreens` in `chat-service/terminal.js`; `drawPicture`
  in `chat-service/public/term.js`)
- **Terminal pages are loaded ahead of need**, so opening a session costs no page load.
  (`keepSpares` in `chat-service/public/mux.js`)
- **Custom groups in the sidebar.** Sessions are dragged between groups and Other, and
  groups are added, renamed, reordered and removed. They are kept in `groups.json`, beside
  `projects.json`, by conversation id or tmux name and never by directory; patterns such
  as `merge-*` work too. A project's own terminals stay with the project. Projects,
  features and custom groups each have their own icon. Dragging needs a mouse for now.
  (`chat-service/groups.js`, `POST /api/groups`; see "Arranging the sidebar" in
  [docs/HOST.md](docs/HOST.md))
- **An x on a session's row ends it**, after asking, and says so if it is working. It
  works for tmux sessions made by hand too.
  (`any` on `POST /api/admin/kill`, which must match a listed session's name exactly)

### Fixed

- **Text drawn ahead of its echo no longer shows over the terminal's own.** It now covers
  its row to the end, so a late echo or a suggestion does not show beside it, and it comes
  off a row that new output has taken until the input line is found again.
  (`draw` and `gone` in `chat-service/public/predict.js`)

### Changed

- **Edits to `projects.json` and `groups.json` show within seconds, with no restart**, so
  Claude can rearrange the sidebar by editing a file. A mistake in either is reported, and
  the last good list stays in use.
  (`GET /api/projects/version`)
- A pane's ✕ is now a _ (Minimize): it takes the session off screen and never stopped it,
  unlike the x in the sidebar.
- The arrow that opens and closes a sidebar heading is bigger.
- `GET /api/projects` also returns the custom groups, as `groups`.
