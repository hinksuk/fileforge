<p align="center">
  <img src="docs/logo.png" alt="FileForge logo" width="128" height="128">
</p>

<h1 align="center">FileForge</h1>

A fast, keyboard-friendly dual-pane file manager for Windows and Linux. It looks and behaves like Windows 11 Explorer, with the power tools Explorer leaves out.

![FileForge with photo thumbnails on the left, Documents on the right and the terminal panel underneath](docs/screenshots/main.png)

## Download

Get the latest version from the **[Releases page](https://github.com/hinksuk/fileforge/releases/latest)**:

| File | What it is |
| --- | --- |
| `FileForge-Setup.exe` | The installer. Recommended for most people. |
| `FileForge-Portable.zip` | The portable version: no installation, and nothing is written to your user profile. |
| `FileForge_x.y.z_amd64.AppImage` | Linux: runs on most distributions without installing. |
| `FileForge_x.y.z_amd64.deb` | Linux: for Debian, Ubuntu, Mint and similar. |
| `FileForge-x.y.z-1.x86_64.rpm` | Linux: for Fedora, openSUSE and similar. |

Requires Windows 10 or 11 (64-bit), or 64-bit Linux.

### Installing
Run `FileForge-Setup.exe`. FileForge isn't code-signed yet, so Windows may show **"Windows protected your PC"**. Click **More info → Run anyway**.

### Linux
Install the `.deb` or `.rpm` with your package manager, or make the AppImage executable (`chmod +x`) and run it. All three update themselves the same way as on Windows.

### Portable version
Unzip `FileForge-Portable.zip` anywhere, such as a USB stick, and run `FileForge.exe`. Settings, bookmarks and thumbnails are kept in a `FileForge Data` folder next to it. Delete `portable.txt` if you'd rather it used your normal Windows profile.

## Updates
FileForge checks this page for a new release once a day. When one is out, an **Update to x.y.z** button appears in the status bar. Choose **Help → Check for updates** to check straight away.

Every update is signed. FileForge checks each download against a key built into the app and refuses anything that doesn't match. Automatic checking can be turned off in the Updates window.

## Features

**Layout and navigation**
- Two panes side by side or stacked, or a single pane, each with tabs
- Folder tree, bookmark bar with groups, breadcrumbs and a live filter
- Details view, plus icon and thumbnail views in several sizes
- Resizable, reorderable columns: dates created, modified and accessed, attributes, dimensions, date taken, camera, length, artist and album
- Command palette (**Ctrl+Shift+P**): run any command or jump to any folder by typing
- Jump to a folder you use often (**Ctrl+G**): ranked by how often and how recently you go there
- Workspaces: save both panes' tabs and the layout under a name and switch between them from the status bar
- Folders update by themselves when files are added, changed or removed by other programs
- How full each drive is, shown in the folder tree, and a warning before a copy that won't fit
- A Windows 11 look with Windows' own icons, or other themes

<p align="center"><img src="docs/screenshots/light-jump.png" alt="The Windows 11 light theme with the Ctrl+G list of frequent folders open" width="85%"></p>

**Working with files**
- Explorer's own right-click menu and Explorer-style shortcuts
- Find as you type: start typing in any folder to highlight matching names and jump between them
- Quick filters: show only pictures, videos, music, documents or archives, a size range or a date range
- Name searches match words in any order and ignore accents, so "2024 beach" finds "Beach trip 2024"
- Drag-to-select, and a selection bar showing count and total size
- A "file already exists" prompt before copying: replace, skip, keep both or rename, one file at a time or for all of them. Replaced files can go to the Recycle Bin so a replace can be undone.
- Retry: when some files fail to copy (a drive went to sleep, a file was in use), try just those again
- Optional copy verification, which reads every copied file back and compares it
- Undo (**Ctrl+Z**) for copy, move, delete and rename
- Browse and restore the Recycle Bin
- Batch rename with stacked rules: insert, remove, numbering, find & replace (including regex), case and extension. Names can come from photo and music details such as date taken, camera, artist and title. Live preview, saved presets and undo.
- A job queue, folder sync and a duplicate finder

<table>
<tr>
<td width="50%"><img src="docs/screenshots/conflict.png" alt="The Replace or skip dialog comparing two versions of a file"><br><sub>Every file that already exists is shown side by side before anything is overwritten.</sub></td>
<td width="50%"><img src="docs/screenshots/batch-rename.png" alt="Batch rename with a live preview of the new names"><br><sub>Batch rename with a live preview of every new name.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/transfer.png" alt="The transfer window with a live speed graph"><br><sub>The transfer window, with a live speed graph.</sub></td>
<td width="50%"><img src="docs/screenshots/quick-filters.png" alt="The quick filter menu listing kinds of file"><br><sub>Quick filters: just the pictures, videos or documents, a size or a date.</sub></td>
</tr>
</table>

**Viewing**
- A preview pane for images, video, audio, PDF, text and code
- Word, Excel, PowerPoint and Outlook files use the same previews as Explorer
- Photo, music and video details

**Archives and networks**
- Open ZIP, 7z, RAR and TAR files like folders. ZIP files can also be edited.
- Network shares (`\\server`), with sign-in when needed
- FTP, FTPS and SFTP, and phones and cameras (MTP)

**Other**
- Optionally start with Windows: open, minimised on the taskbar, or in the tray only
- A transfer window for copies and moves: current-file and total progress, time remaining, a live speed graph, Skip, Pause and Cancel
- Copy progress on the taskbar button, and a pop-out jobs window that can stay on top
- A tray icon: right-click it to jump straight to any of your favourites, and optionally keep FileForge running there when the window is closed
- Can be set as the default file manager, so folders you open elsewhere open in FileForge
- A built-in terminal panel (**Ctrl+`**) under the panes that follows the folder you're in: PowerShell, Command Prompt, WSL or Git Bash
- Open PowerShell, Command Prompt or Windows Terminal in the current folder
- A scripting engine and built-in tools: image conversion, checksums and secure delete

## Handy shortcuts

| Keys | Action |
| --- | --- |
| Ctrl+C / Ctrl+X / Ctrl+V | Copy, cut, paste |
| Ctrl+Z | Undo |
| F2 | Rename |
| Delete / Shift+Delete | Recycle / delete permanently |
| Ctrl+Shift+N | New folder |
| Alt+P | Preview pane |
| Ctrl+Shift+P | Command palette |
| Ctrl+G | Jump to a frequent folder |
| Ctrl+` | Terminal panel |
| Ctrl+Shift+L | Filter the current folder |
| Ctrl+F | Find files |
| Tab | Switch pane |

**Help → Keyboard shortcuts** lists the rest.

## Privacy
FileForge has no accounts, no tracking and no analytics. The only thing it contacts by itself is this GitHub page, once a day, to look for updates, and you can turn that off. Your settings, bookmarks, workspaces, the list of folders you visit (for Ctrl+G) and sign-ins stay on your PC.

## Made with Claude
FileForge was designed and built with [Claude](https://claude.ai), Anthropic's AI assistant, working with me as the developer. Claude wrote most of the code (the Rust back end and the React interface), tested features as they were built, and helped write this page. I decided what FileForge should do, tried every release on my own PC, and chose what went in.
