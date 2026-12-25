Everything the app keeps sits in `vntl_work/` in the game's folder.

| File | What's in it |
|---|---|
| `cache_english.json` | Every saved translation. Delete it and you start again |
| `characters.txt` | The Characters list and the synopsis |
| `descriptions.json` | Character descriptions |
| `box.txt` | The measured message box |
| `unlinked.txt` | Names you unlinked on the Game Data tab |
| `font_plates.txt`, `font_menus.txt` | The fonts matched to the game's lettering. Delete one to match again, or put another font's path in it |
| `plates.json` | Liar-soft: what each name plate says |
| `image_labels.txt` | Menu labels and their English. A line ending `[short]` is used where the full English doesn't fit |
| `image_reads.json` | What was read in each image |
| `image_waiting.json` | Menu images: what a stopped run had left to check, for the next one |
| `art_rows.json` | Where text was found over artwork |
| `painted/` | Repainted images. On Artemis, BGI and Unity they go back in with each write, and text over artwork starts from them |
| `dump.json` | Ren'Py: the script as read from the game |

Next to each changed game file, `*.vntl-orig` is the untouched original and `*.vntl-sum` tells Kidoku's file from a game update's. `*.vntl-new` marks a file Kidoku added. Leave them there: **Remove translation** needs them.

One file is shared by every game: `%APPDATA%\VN Translator\label_memory.txt` holds menu English the app corrected, used again wherever a label reads the same. Delete a line to stop one being used.

This project holds no game files. Please use the app on games you own.
