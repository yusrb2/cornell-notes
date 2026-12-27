# cornell-notes

Just a single HTML file for jotting things down with the Cornell method. No accounts, no backend, no build step—just open it and write.

I made this because my brain forgets things easily, and full-blown note apps make me spend more time tweaking themes than actually taking notes. It saves straight to `localStorage` and spits out plain Markdown that plays nicely with my `k()` shell function.

## how it works

- **Cue / Notes / Summary** in one clean sheet, with optional spots for analogies and links when you actually feel like adding them.
- **Auto-saves as you type.** Comes with two sample notes so you are not staring at a blank screen.
- **Quick actions** tucked inside a single menu: search, jump to a random note, copy/download `.md`, or delete.
- Press `Ctrl+Enter` (`Cmd+Enter` on Mac) to peek at the raw Markdown.

## hosting

Pushes to `main` trigger `.github/workflows/deploy.yml` and ship straight to GitHub Pages.
If you fork this, just flip **Settings -> Pages -> Source** to **GitHub Actions**.

## one-click launcher (artix / linux)

Drop this in `~/.local/share/applications/cornell-notes.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=Cornell Notes
Comment=Open Cornell Notes in browser
Exec=xdg-open https://yusrb2.github.io/cornell-notes/
Terminal=false
Categories=Office;Utility;
```

Then refresh your desktop database:

```bash
update-desktop-database ~/.local/share/applications 2>/dev/null || true
```

## license

GPL-3.0. Do whatever you want with it as long as you keep it open. See [LICENSE](LICENSE).
