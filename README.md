# window-layout-saver

Remember where every window was and put it back after a dock, a driver update or a resolution change.

## What it does

- Captures title, class, monitor, and rectangle for all visible top-level windows.
- Restores by matching process name first, window title second; unmatched windows are skipped.
- Layouts are plain JSON in `%APPDATA%\window-layout\layouts\`.
- CLI: `window-layout.exe save work`, `window-layout.exe load work`.

## Usage

1. Arrange your windows the way you like.
2. `window-layout.exe save desk` (or tray → Save layout).
3. After the dock re-plugs: `window-layout.exe load desk`.

## Notes

- .NET 8, x64, 980 KB single file.
- Administrator windows are not moved unless the tool runs elevated.
- Skips minimized windows and windows without a title.

## License

MIT
