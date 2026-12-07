# Box

Box is a notes popup for Firefox. Click its toolbar button, write a note with a title and formatted text, and find it again later. Your notes are saved in Firefox on your computer, and Box doesn't send them anywhere.

## Load it in Firefox

1. Download this repository and unzip it, or clone it.
2. In Firefox, go to `about:debugging` and click **This Firefox**.
3. Click **Load Temporary Add-on** and choose `manifest.json` in the Box folder.

Box's button appears in the toolbar, or in the Extensions menu (the puzzle piece). A temporary add-on lasts until Firefox restarts, so load Box again after each restart. Your notes are still there when you do.

## Use it

- **Open Box:** click its button, or press Alt+Shift+N (Option+Shift+N on a Mac). To change the shortcut, go to `about:addons`, click the gear button and choose **Manage Extension Shortcuts**.
- **Write a note:** type a title and press Enter to move to the text. To save, click **Save Note** or press Ctrl+Enter (Cmd+Enter on a Mac) in the text. To change a note later, click it in the Notes tab.
- **Search:** in the Notes tab, type in the search box. It looks through titles and text and ignores case and accents, so "cafe" finds "Café".
- **Delete and undo:** point at a note in the Notes tab and click its bin button. To bring it back, click **Undo** in the message at the bottom, or press Ctrl+Z (Cmd+Z on a Mac). If you delete several in a row, one Undo brings them all back.
- **Back up:** click **Export notes** (the down arrow at the top of Box) to download all your notes as one file, such as `box-notes-2026-12-08.json`. Export before you remove Box from Firefox.
- **Import a backup:** click **Import notes** (the up arrow next to it). In the window that opens, click **Choose backup file** and pick a backup. Notes already in Box are skipped, so nothing is added twice.
