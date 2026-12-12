# Notepad_ClearText_AutoCase

A simple, single-file text editor that runs in your web browser. It has basic formatting (bold, italic, underline, bulleted list) and case tools that change text to UPPERCASE or lowercase, either once or automatically as you type.

## Features

- **Bold (B), Italic (I), Underline (U):** format the selected text.
- **List:** turns the selected text into a bulleted list.
- **UPPER CASE / lower case:** converts the selected text. If nothing is selected, it converts all the text in the editor.
- **Auto Case:** choose `UPPERCASE` or `lowercase` from the drop-down. All text in the editor converts right away, and while the setting is on, anything you type, paste, or edit is converted too. Choose `Off` to stop.
- **Clear Text:** removes all text and sets Auto Case back to `Off`.

## How to use

1. Download `Notepad_ClearText_AutoCase.html` from this repository, or clone the repository.
2. Double-click the file, or open it in a modern web browser such as Chrome, Edge, Firefox, or Safari.
3. Type or paste your text into the editor.
4. Use the toolbar to format the text or change its case.

No installation is needed, and the file works without an internet connection.

## Notes

- Your text is not saved. Refreshing or closing the page clears it, so copy anything you need first.
- Auto Case applies to all text in the editor, not just new text.
- Case conversion uses JavaScript's built-in rules, so some characters change in unexpected ways. For example, the German letter "ß" becomes "SS" in UPPERCASE.
- When you convert only a selection, the selected text is replaced, so any bold, italic, or underline inside it may need to be applied again.
