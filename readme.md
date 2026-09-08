<p align="center">
  <img src="https://www.nvaccess.org/files/nvda/documentation/userGuide/images/nvda.ico" alt="NVDA Logo" width="120">
</p>

# FantasticFiles

<br>

<p align="center">Your keyboard-driven command center for File Explorer — manage, transfer, rename, and edit files without ever touching the mouse.</p>

<br>

<p align="center"><b>author:</b> chai chaimee</p>

<p align="center"><b>url:</b> https://github.com/chaichaimee/FantasticFiles</p>

<br>

## Introduction

FantasticFiles is an NVDA add-on that turns Windows File Explorer (and the Desktop) into a fast, entirely keyboard-accessible file management workstation.

<br>

Instead of digging through ribbon menus and context menus with a mouse, FantasticFiles gives you a single accessible menu — reachable with one hotkey — packed with tools for renaming files in bulk, converting text case, sorting the lines inside text files, editing lines across many files at once, and moving or copying files and folders using simple, repeatable tap patterns.

<br>

It also lets you save "Task Shortcuts" — one-click favorite copy/move/mirror jobs between folders you use often — so repetitive file transfers become a single keypress.

<br>

All tools only become active when you are focused in File Explorer or on the Windows Desktop, so the add-on stays out of your way everywhere else.

<br>

### Hot Keys

> **Windows+F**  
> Single Tap : Open the FantasticFiles menu  
> Double Tap (within 0.5 seconds) : Open Task Shortcuts (your saved favorite copy/move/mirror jobs)

> **Control+Shift+F**  
> Single Tap : Copy Inside (copies the text content of selected files to the clipboard)  
> Double Tap : Paste Inside (overwrites selected files' content with clipboard text)  
> Triple Tap : Paste Append Inside (appends clipboard text to the end of selected files)  
> Quadruple Tap : Delete Inside (empties the content of selected files)

> **Alt+Windows+C**  
> Single Tap : Set current selection as the copy source  
> Double Tap : Set current selection as the move (cut) source  
> Triple Tap (or more) : Paste the pending source into the currently focused folder

> **Control+Shift+G**  
> Single Tap : Run Smart Line Editor — applies your saved or last-used insert/replace/remove line action to the selected files

> **How tap counting works:** These hotkeys are "multi-tap" gestures. Pressing the same key combination again within a short time window (0.5 seconds for Windows+F and Control+Shift+F, 0.5 seconds for Alt+Windows+C) increases the tap count and switches to a different action. Waiting past the window, or performing the final action, resets the counter for next time.

<br>

## Features

### 1. FantasticFiles Menu (Windows+F, single tap)

Opens an accessible, arrow-key-navigable popup menu built specifically for the current selection in File Explorer or the Desktop. The menu only appears when you are actually focused in Explorer or on the Desktop; otherwise you'll hear "This function is only available in File Explorer or Desktop."

<br>

Menu navigation:

* Up/Down arrows move between items
* Right arrow or Enter opens a submenu or runs an action
* Left arrow or Escape goes back to the previous menu level (or closes the dialog if already at the top)

<br>

The menu always includes:

* **Line Insights** — if exactly one text file is selected, this shows its line count directly on the menu item and speaks it when activated. If no single text file is selected, it reads "Line Insights."
* **Smart Line Editor** — opens the Smart Line Editor settings dialog (see below).

<br>

When one or more items are selected, the menu also adds:

* **Content Case Formatter** — submenu with UPPERCASE, lowercase, Title Case, and Headline Case, which rewrite the text content inside selected text files.
* **Filename Case Formatter** — the same four case options, but applied to the file names themselves rather than their contents.
* **Quick File Actions** — submenu with Copy Inside, Paste Inside, Paste Append Inside, Delete Inside, and (once you've used one of these at least once) Undo Last Paste or Delete Inside.
* **Batch Rename Studio** — opens the rename dialog for the selected files.
* **Line Sorter** — submenu with Ascending A-Z and Descending Z-A, which sort the lines inside selected text files.

<br>

Finally, **Task Shortcuts** is always available at the bottom of the menu, opening your saved favorite transfer tasks.

<br>

After you close the menu, focus is automatically returned to the Explorer window you were working in.

<br>

### 2. Content Case Formatter

Rewrites the actual text *inside* selected files (not the file names). Works on a single selected file, or on every eligible text file inside a selected folder (including subfolders).

<br>

Four conversions are offered:

* **UPPERCASE** — converts all text to capital letters.
* **lowercase** — converts all text to small letters.
* **Title Case** — capitalizes the first letter of every word.
* **Headline Case** — capitalizes each significant word per line the way a headline or book title would, while keeping small "minor" words (like "a," "the," "and," "of," "in," "with," etc.) lowercase — except the first and last word of the line, which are always capitalized.

<br>

Only recognized plain-text file types are affected (a large built-in list covering formats like .txt, .md, .py, .js, .html, .css, .json, .csv-like config formats, and many more). RTF files are excluded from content conversion because they use special formatting codes.

<br>

**Safety:** before each file is rewritten, FantasticFiles makes a temporary backup copy. If writing the new content succeeds, the backup is deleted; if anything goes wrong, your original file is left untouched.

<br>

### 3. Filename Case Formatter

The same four case styles (UPPERCASE, lowercase, Title Case, Headline Case) applied to file *names* instead of file content. Only the name portion is changed — the file extension is preserved exactly. Files without an extension are skipped. If a converted name would collide with an existing file, that particular rename is safely skipped rather than overwriting anything.

<br>

### 4. Quick File Actions (Control+Shift+F)

A fast way to treat the *contents* of one or more selected text files like a single clipboard operation. Only recognized text files are affected; folders are scanned recursively for eligible files.

<br>

**Step-by-step behavior:**

* **Copy Inside (single tap):** Reads the content of every selected text file and combines it (separated by a blank line between files) onto the Windows clipboard. Reports how many lines and files were copied. Refuses if the combined file size is larger than 15 MB.
* **Paste Inside (double tap):** Overwrites the entire content of each selected text file with whatever text is currently on the clipboard. A backup of each file's original bytes is kept for the Undo option.
* **Paste Append Inside (triple tap):** Adds the clipboard text to the end of each selected file's existing content, leaving what was already there in place, and reports the number of lines appended along with the new total line count.
* **Delete Inside (quadruple tap):** Empties the content of each selected text file, leaving the file itself intact but blank. A backup is kept for Undo.

<br>

**Undo Last Paste or Delete Inside:** Available from the FantasticFiles menu's Quick File Actions submenu after a Paste Inside or Delete Inside has been performed. It restores the exact original bytes of every affected file from an in-memory snapshot. This undo is one-shot and session-only — it is cleared as soon as you perform another Paste/Delete Inside, or when NVDA restarts, so it's meant purely to recover from an accidental extra tap.

<br>

RTF files are handled specially: instead of plain UTF-8 text, FantasticFiles writes proper RTF-formatted content (with Thai-language font/encoding support) so the file remains a valid, openable RTF document.

<br>

### 5. Batch Rename Studio

A dedicated dialog for renaming many files at once, opened from the FantasticFiles menu (or automatically populated with every file inside a selected folder, recursively, if a single folder was selected).

<br>

The dialog has two operation modes:

* **Rename files:** Type text to remove or change in the "Text to remove/change" box. Optionally enable "Use regular expressions" to treat that text as a regex pattern instead of a literal string. Every occurrence of the match is removed from each file name. If a name would become blank, it's replaced with a safe placeholder like "file_1".
* **Arrange numbers in order:** Adds a sequential number to the front of each file name, in the order shown in the file list. You can pick a preset number format (01, 001, 01., 1., or 1), or choose "Custom" to define your own pattern using a `{n}` placeholder (for example `file_{n}` or `{n:03d}` for zero-padded numbers). A checkbox lets you also strip any number pattern that already exists at the start of the file name before applying the new one.

<br>

Use "Move Up" / "Move Down" while a file is selected in the list to change the order files will be numbered in. A live Preview list always shows exactly what the new file names will look like before you apply anything, and duplicate resulting names are automatically disambiguated with a "_1", "_2" suffix. Clicking Apply performs the actual renames and reports how many succeeded or failed; if a target name already exists on disk, that one file is skipped with an error message rather than overwriting.

<br>

### 6. Line Sorter

Sorts the lines within selected text files alphabetically, either Ascending A-Z or Descending Z-A, from the FantasticFiles menu.

<br>

Sorting is language-aware: lines containing Thai characters are grouped and sorted separately from lines that don't, then the two groups are combined — English/Latin lines first for ascending order (Thai lines first for descending order) — so mixed-language files sort sensibly instead of using a single raw code-point comparison. Line-ending style (Windows CRLF, old-Mac CR, or Unix LF) is detected from the original file and preserved on write. As with the case formatters, a temporary backup is kept during the write and removed only after the sort succeeds.

<br>

### 7. Smart Line Editor (Control+Shift+G, and via the menu)

A powerful tool for inserting, replacing, or removing a specific line (or range of lines) across many text files at once — for example, adding a copyright header to every file in a project, or stripping a specific line number from a batch of logs.

<br>

**Configuring it:** Open "Smart Line Editor" from the FantasticFiles menu to set it up. In the settings dialog you choose:

* **Usage mode** — either "Use a saved preset" (pick from a list of configurations you've saved before) or "Configure once (do not save)" for a one-time setup.
* **Preview affected lines before applying** — a checkbox that, when enabled, shows you exactly what will change in each file before anything is written.
* **Action** — Insert, Replace, or Remove.
* **Line number** — the target line (1-based). For Remove, you can also set a "To line" value to remove a whole range at once.
* **Leave blank line after removal** — when removing, keep an empty line in place of the removed one instead of shifting later lines up.

<br>

You can save your current settings as a named preset ("Save as New Preset"), update the currently selected preset, or delete a preset you no longer need, all from the same dialog.

<br>

**Running it:** Press Control+Shift+G on a selection of files/folders (or choose the menu item) to apply the saved/last-used configuration. For Insert and Replace, the text currently on the clipboard is what gets written in; make sure you've copied the text you want first. Remove and RTF files: RTF files are skipped by Smart Line Editor since they use special formatting.

<br>

**Preview mode:** If "Preview affected lines before applying" is turned on, running the tool first opens a read-only list showing, for every selected file, exactly which line will be touched and what it currently contains (long lines are truncated with "...truncated" for readability). Press Apply to proceed or Cancel to back out with nothing changed — a safeguard against a wrong line number or preset affecting more files than intended.

<br>

### 8. Task Shortcuts (Windows+F double tap)

A list of your saved, reusable file-transfer jobs, so you don't have to manually set source and destination every time you repeat the same copy or move.

<br>

From the Task Shortcuts dialog you can:

* **Add** a new task — giving it a name, a source path, an optional destination path (leave it blank to always use whatever folder is currently focused in Explorer at the moment you run the task), an action (Copy, Move, or Mirror Copy), and a conflict rule for existing files (Skip, Overwrite, or Rename).
* **Edit** or **Delete** an existing task.
* **Move Up / Move Down** to reorder tasks in the list (or use the right-click context menu, which also offers Pin/Unpin so a task always stays at the top).

<br>

Running a task from the Windows+F double-tap menu executes the transfer directly:

* **Copy** — copies the source file or folder contents to the destination.
* **Move** — moves the source to the destination.
* **Mirror Copy** — makes the destination folder an exact mirror of the source, deleting anything in the destination that isn't in the source first.

<br>

The conflict rule controls what happens if a file already exists at the destination: **Skip** leaves the existing file alone, **Overwrite** replaces it, and **Rename** automatically adds a "(1)", "(2)", etc. suffix so both files are kept.

<br>

### 9. Transfer Tools / Quick Transporter (Alt+Windows+C)

A tap-based copy/cut/paste workflow that works like a persistent clipboard for files and folders, independent of the Windows clipboard.

<br>

* **Single tap** — marks the current selection as the source for a copy, and announces how many files/folders were marked.
* **Double tap** — marks the current selection as the source for a move (cut) instead.
* **Triple tap (or more)** — pastes the previously marked source into the currently focused Explorer folder. If a single folder is selected at the time of pasting, that folder is used as the destination; otherwise the folder currently open in Explorer is used.

<br>

Transfers run in the background so NVDA and Explorer stay responsive, and a success tone plays when the operation completes. If the source and destination turn out to be the same location, or you try to move/copy a folder into itself, the operation is safely refused with a spoken message.

<br>

### 10. Working with Selections and Context

All FantasticFiles hotkeys check that you're in a valid context first — inside File Explorer, or on the Windows Desktop — and politely announce "This function is only available in File Explorer or Desktop" otherwise.

<br>

Selected files/folders are detected using Explorer's own Shell selection information first (reliable even with unusual view types), with a fallback to NVDA's own object navigation if that isn't available. This dual approach means selections are recognized accurately across different Explorer views and the Desktop.

<br>

> **Note on file safety:** Content-modifying operations (case conversion, sorting, Paste/Paste Append/Delete Inside, Smart Line Editor) only ever touch files recognized as plain text from a large built-in extension list. RTF files receive special handling to preserve valid RTF formatting where supported, and are otherwise excluded from operations that don't support them. Where possible, a temporary backup is kept during a write and only removed once the write has succeeded, to protect against partial or failed writes.

<br>

> **Note on regular expressions:** Batch Rename Studio's "Use regular expressions" option uses standard Python regex syntax. If your pattern is invalid, the affected file name is simply left unchanged in the preview rather than causing an error.

<br>

## Support Me

If this tool has made your life easier, consider fueling the next update with a small donation.

<br>

<p align="center">
  <a href="https://buy.stripe.com/dRm9AU1xQ3Ds22N6VK1VK01">
    <img src="https://img.shields.io/badge/Donate-Support%20Me-blue?style=for-the-badge&logo=stripe" alt="Support me">
  </a>
</p>

<br>

Your support means the world. Let's build something great together

<br>

&copy; 2026 Chai Chaimee NVDA Add-on Released under GNU GPL