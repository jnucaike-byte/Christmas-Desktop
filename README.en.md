# Christmas Desktop 🎄

[View the Chinese edition](README.md)

Christmas Desktop is a desktop organizer for macOS. Drag files and folders onto a Christmas tree and double-click an ornament to open the original item.

### 🎁 Choose Your Christmas Tree

Each edition runs independently. Download the one you prefer.

![Classic, Burgundy and Storybook Christmas trees](trees.png)

From left to right: Classic, Burgundy and Storybook. The apps have transparent backgrounds. The colors shown here are for comparison.

| Edition | Look | Download file |
| --- | --- | --- |
| 🎄 Classic | Deep green branches, warm golden lights and vintage gifts | [Christmas-Desktop-Classic.zip](https://github.com/jnucaike-byte/Christmas-Desktop/releases/download/v1.0.0/Christmas-Desktop-Classic.zip) |
| 🎀 Burgundy | A velvet bow and fairy lights you can click to turn on or off | [Christmas-Desktop-Burgundy.zip](https://github.com/jnucaike-byte/Christmas-Desktop/releases/download/v1.0.0/Christmas-Desktop-Burgundy.zip) |
| ⭐ Storybook | A hand-painted star, candy canes and colorful presents | [Christmas-Desktop-Storybook.zip](https://github.com/jnucaike-byte/Christmas-Desktop/releases/download/v1.0.0/Christmas-Desktop-Storybook.zip) |

### Installation and first launch

Requires macOS. Download the ZIP for your edition from this repository’s **Releases** page, unzip it and drag the app into **Applications**.

### Security and privacy

This independently developed app runs locally without an account or internet connection. The app itself does not upload your files to a server. If you sync your desktop to the cloud, your system may still sync file moves.

This version has no Apple Developer ID signature or Apple notarization. On first launch, macOS may say it cannot verify the developer. Check the download source first. If macOS warns that the app will damage your computer, do not open it. [Read Apple’s security guidance](https://support.apple.com/en-us/102445)

The app temporarily moves original desktop items. Try it with a nonessential file first.

### Features

- **File organization** — Drag files and folders onto the tree. Move ornaments to rearrange them, hover to see the full filename, or double-click to open an item.
- **Photo previews** — Images appear as instant photo prints on the tree.
- **Gift box** — Store files you use less often in the gift box. Click the presents under the tree to view file icons and image thumbnails.
- **Position and size** — Drag the tree to move it. Scroll up to enlarge it or down to shrink it. You can also pinch to zoom on a trackpad.
- **File restoration** — Drag an ornament off the tree to return the item to the desktop. Quitting normally restores desktop items from both the tree and the gift box.

### File storage and recovery

**The app moves original desktop items.** Regular files and folders directly on your desktop are temporarily stored in the hidden folder for your edition. Items dragged from other locations stay where they are and appear as shortcuts.

### Why does the app ask to control Finder?

On first use, macOS may ask you to let the app control Finder so it can record and adjust desktop icon positions.

- **When you drag an item off the tree**, the app tries to place its icon where you release it.
- **When you quit normally**, the app tries to restore each icon to its position before you first added it, including items you already dragged back to the desktop.

You can decline this permission. Files still return to the desktop on normal quit, but their icons may appear elsewhere. Automatic desktop sorting can also affect placement. You can change this permission later in **System Settings → Privacy & Security → Automation**. [Read Apple’s guide to automation permissions](https://support.apple.com/en-us/guide/mac-help/mchl108e1718/mac)

### How do I recover files after an unexpected shutdown?

After a force quit or unexpected shutdown, press **⌘⇧G** in Finder and enter the path below to find your originals. Check for duplicate names before moving anything back.

| Classic | Burgundy | Storybook |
| --- | --- | --- |
| `~/Desktop/.ChristmasTreeFolders` | `~/Desktop/.ChristmasTreeFoldersBow` | `~/Desktop/.ChristmasTreeFoldersStory` |

---

*Made with love, a little Christmas magic, and a cup of hot chocolate.* ☕️

**Merry Christmas! 🎄**
