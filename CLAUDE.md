# studio-link

The redirect page for session links. Public repo, served by GitHub Pages: anything committed is on the web. Rules for the whole workspace (gates, where files go) are in `../CLAUDE.md`; the design is `../presentations/project-docs/session-links.md`.

## Rules
- 1 file is served, `index.html`. It loads nothing: no script, style, font or picture from anywhere, no analytics, no cookie, no storage.
- No deck content, no client name, no facilitator's name, no setup file. Ever.
- The page goes to 2 addresses only: `lifelabs-studio://session?ref=<ref>` and `lifelabs-studio://open`. Nothing from the query is ever a destination. A ref is 1 to 64 ASCII letters, digits, dots, hyphens and underscores, the rule `StudioLink.isRef` holds in `../studio/Sources/StudioLink.swift`; change both together.
- The ref is drawn with `textContent` only. No `innerHTML`, no `document.write`.
- The content security policy stays: `default-src 'none'`, the script and the style by hash. After a change to either block, recompute its hash (README.md).
- The page shares its origin, `lifelabslearning.github.io`, with the worksheets and polls sites, so a browser's "Always allow" covers all 3. The app's own rules must hold with no prompt at all; nothing here is a safeguard.
- After any change: `node ../studio/security-tests/17-link-page.mjs`.
- Commit and push wait for Ian's yes; a push publishes.
