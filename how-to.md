# VS Code / Cursor Setup Guide

## 1) Install Font (Fira Code)

1. Download **Fira-code.zip**
2. Extract the zip file
3. Select all `.ttf` files → Right-click → **Install**

---

## 2) Install Extensions

1. Place `vsc-extensions.txt` in your **Downloads** folder
2. Open VS Code / Cursor → **Open Folder → Downloads**
3. Install extension: **VSC Export & Import**

### Import extensions

1. Press `Ctrl + Shift + P`
2. Search: `VSC Extensions Import`
3. Select **Import**
4. Choose `vsc-extensions.txt`

All extensions will install automatically.

---

## 3) Apply Editor Settings

1. Press `Ctrl + Shift + P`
2. Search: `Preferences: Open Settings (JSON)`
3. Paste the following:

```json
{
  "editor.linkedEditing": false,
  "editor.cursorSmoothCaretAnimation": "on",
  "editor.cursorBlinking": "expand",
  "editor.fontFamily": "Fira Code, Consolas, 'Courier New', monospace",
  "editor.fontLigatures": true,
  "editor.hover.enabled": true,
  "editor.stickyScroll.enabled": false,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.wordWrap": "wordWrapColumn",
  "editor.quickSuggestions": { "strings": "on" },
  "editor.fontSize": 13,
  "editor.minimap.enabled": true,
  "explorer.confirmDragAndDrop": false,
  "explorer.confirmDelete": false,
  "explorer.compactFolders": false,
  "files.autoSave": "afterDelay",
  "workbench.iconTheme": "symbols",
  "workbench.productIconTheme": "fluent-icons",
  "workbench.colorTheme": "Oscura Midnight",
  "workbench.statusBar.visible": true,
  "workbench.colorCustomizations": {
    "terminal.background": "#00000000"
  },
  "breadcrumbs.enabled": false,
  "workbench.startupEditor": "none",
  "workbench.editor.enablePreviewFromQuickOpen": false,
  "emmet.triggerExpansionOnTab": true,
  "emmet.useInlineCompletions": true,
  "tailwindCSS.emmetCompletions": true
}
```

4. Save (`Ctrl + S`)
5. Restart VS Code / Cursor

---

## ✅ Done

Your editor is now fully configured.
