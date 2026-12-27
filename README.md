# Cornell Notes

A single-file Cornell note-taking page (`index.html`) that saves to `localStorage` and exports Markdown in a shape that fits a `k()` shell note workflow.

## What It Does

- Keeps Cornell notes in one view: cue/question, main notes, optional analogy and reference, and a short summary.
- Auto-saves changes locally and ships with two starter notes so the page is not blank on first open.
- Lets you create, search, jump to a random note, and delete with an inline confirmation.
- Previews, copies, and downloads `.md` files (`Ctrl+Enter` / `Cmd+Enter`).

## GitHub Pages

Pushes to `main` run `.github/workflows/deploy.yml` to publish the repo to GitHub Pages. In `yusrb2/cornell-notes`, set **Settings -> Pages -> Source** to **GitHub Actions**.

## One-Click Launcher (Artix Linux)

Save this as `~/.local/share/applications/cornell-notes.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=Cornell Notes
Comment=Open Cornell Notes in your browser
Exec=xdg-open [https://yusrb2.github.io/cornell-notes/](https://yusrb2.github.io/cornell-notes/)
Terminal=false
Categories=Office;Utility;
```

Refresh the desktop cache if your launcher needs it:

```bash
update-desktop-database ~/.local/share/applications 2>/dev/null || true
```

## License

GNU General Public License v3.0 (GPL-3.0). See [LICENSE](LICENSE).
