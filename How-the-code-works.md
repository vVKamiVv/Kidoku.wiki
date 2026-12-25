How Kidoku's code fits together, for anyone changing it. [Adding an engine](Adding-an-engine) and [Testing your changes](Testing-your-changes) follow on.

## One library, two programs

Kidoku is written in Rust. Almost all of it is one library in [`app/src`](https://github.com/vVKamiVv/Kidoku/tree/main/app/src), and two small programs sit on top of it:

| Program | Source | What it is |
|---|---|---|
| `vntl.exe` | [`main.rs`](https://github.com/vVKamiVv/Kidoku/blob/main/app/src/main.rs) | The [command line](Command-line) tool |
| `Kidoku.exe` | [`bin/vntl-gui.rs`](https://github.com/vVKamiVv/Kidoku/blob/main/app/src/bin/vntl-gui.rs) and [`ui/app.slint`](https://github.com/vVKamiVv/Kidoku/blob/main/app/ui/app.slint) | The window. Renamed `Kidoku-Setup.exe`, the same program installs itself |

The only code in another language is [`app/renpy/zz_vntl_dump.rpy`](https://github.com/vVKamiVv/Kidoku/blob/main/app/renpy/zz_vntl_dump.rpy). It's a small Python hook that runs inside a Ren'Py game's own engine to list its lines, so nothing has to be decompiled.

Errors are plain sentences: every function that can fail returns `R<T>`, which is `Result<T, String>`, and the string is what the user reads in the log.

## What happens when you press Translate

1. **The engine is named.** `renpy::detect` looks at the files in the folder and returns an id like `kirikiri` or `unity`. All engines are detected there, despite the module's name.
2. **The run goes to that engine.** `pipeline::translate` sends Ren'Py, Unity, Liar-soft and RPG Maker to paths of their own in [`pipeline.rs`](https://github.com/vVKamiVv/Kidoku/blob/main/app/src/pipeline.rs). Every other engine is a row in `SCRIPT_ENGINES`, and they all go through `translate_script`.
3. **The game is read.** The engine's module opens the game with `Game::open`, always reading the game's own files. Its `lines()` returns every line as a `Line`: `(key, speaker, Japanese)`. The key names the line's place in the game, and it has to stay the same from one run to the next, because the saved translations go by it.
4. **Names come first.** Speakers are translated before the story, and checked against the Characters list. They go into notes for the model, together with the synopsis and each character's gender, which is worked out from the lines if nobody set it.
5. **The model translates what's left.** `translate_lines` asks only for lines that have no saved translation yet. VNTL models get one line at a time, with the lines before it as examples (`llm::translate_vntl`). Other models get a numbered batch (`llm::translate_batch`).
6. **Every reply is checked.** `text::same_markup` turns a reply away if it's empty, if it's the Japanese handed back, if it's the model talking about the task, or if the tags don't match the original's in the same order. `llm::runaway` catches a reply that keeps repeating itself. A line that fails stays Japanese, and the next run asks again.
7. **Progress is saved.** After each batch, the translations go to `vntl_work/cache_english.json`, keyed by the line's key. That's what lets a run stop and carry on later.
8. **The translation goes into the game.** The engine's `install` builds new files from the game's originals, reads them back to check them, and only then replaces the game's files.
9. **Pictures, if asked for.** Menu images and text over artwork come last, in [`menus.rs`](https://github.com/vVKamiVv/Kidoku/blob/main/app/src/menus.rs).

## Where things are

**The core**

| File | What it does |
|---|---|
| `lib.rs` | Safe writing to game files, backups, Remove translation, downloads |
| `pipeline.rs` | The whole run: names, notes, genders, the model, the cache, and `SCRIPT_ENGINES` |
| `llm.rs` | Talking to the model server, the prompts, and the models on Model Download |
| `text.rs` | Telling Japanese apart, the reply checks, markup, punctuation for old engines |
| `code.rs` | Finding text that a game's own program code shows, and leaving what it compares alone |
| `renpy.rs` | Ren'Py, plus `detect` for every engine and the `Cache` the translations are saved in |
| `reference.rs` | Taking lines from an official translation of a Ren'Py game |

**Engines.** One module each, named after the engine: `advhd`, `artemis`, `bgi`, `catsystem`, `fvp`, `kirikiri`, `liar`, `majiro`, `malie`, `nscripter`, `qlie`, `reallive`, `rpgmaker`, `siglus`, `softpal`, `tyrano`, `unity`, `wolf`, `yarn` and `yuris`. Each starts with a comment on the format it reads and on how new text fits into it. Some share parts:

- `artemis` and `tyrano` use the KAG parser in `kirikiri`
- the older RPG Makers read their files through `rgss` (Ruby's format) and `lcf`, and then share `rpgmaker`
- `yarn` reads Unity files through `unity`
- `catsystem` uses the cipher in `blowfish`

**Pictures**

| File | What it does |
|---|---|
| `menus.rs` | Finds text in images, gets it read and translated, checks the English against the story model, and paints English over it |
| `ocr.rs` | The text reader: two small models that run on the CPU |
| `inpaint.rs` | Fills in where text sat over artwork, with LaMa on the CPU |
| `avif.rs` | Decodes AVIF pictures, with rav1d |
| `g00.rs` | Reads and writes SiglusEngine and RealLive pictures, each cut (a button's states) a picture of its own |
| `cbg.rs` | Reads and writes BGI's CBG pictures |
| `xp3.rs` | Finds and undoes the encryption on KiriKiri archives, and puts it back on what's written |
| `fonts.rs` | Picks the font on the PC closest to a game's own lettering |
| `fit.rs` | Measures a game's message box from a screenshot |

**The app**

| File | What it does |
|---|---|
| `bin/vntl-gui.rs` | Everything the window does |
| `ui/app.slint` | How the window looks. `build.rs` compiles it |
| `setup.rs` | Installing and removing the app |
| `update.rs` | Checking for and installing a new version |
| `usage.rs` | What the Model tab shows about memory and the GPU |
| `vndb.rs` | The Game Data tab's import from VNDB |

## Writing to a game

A mistake here can ruin someone's game, so every engine writes through the same few helpers in [`lib.rs`](https://github.com/vVKamiVv/Kidoku/blob/main/app/src/lib.rs):

- **`original(path)`** gives the game's own bytes, even after Kidoku has replaced the file. Engines always read through it, so a second run starts from the original, not from the first run's output. It refuses if a game update changed the file after Kidoku wrote it.
- **`replace_file(path, bytes)`** keeps the game's copy as `*.vntl-orig` the first time, writes the new file under a temporary name, and only then renames it into place. If it's cut short, the game is left whole.
- **`extend_file`** is for archives too big to rewrite. New data goes on the end, and the new index goes over the start last, so a run cut short still leaves a game that plays.
- **`add_with`** writes a file the game never had and marks it, so that **Remove translation** (`restore`) deletes it.
- **`updated(path)`** says whether a game update replaced a file since. Every one of these leaves a `*.vntl-sum` stamp of what it wrote, and nothing writes over, shares or removes a file that no longer matches it.

A few rules hold everywhere:

- **Read the result back before writing it.** Every `install` parses what it built and compares it with what it meant to write.
- **Never add or remove script commands.** A save made in the middle of a scene points at a command by its number.
- **Text the program compares stays equal.** Some strings are also keys, file names or values the game checks. Either they keep their Japanese everywhere, or they change in every place at once to the same English. `code.rs` and `yarn.rs` show both ways.
- **Character names can be tags.** Before translating a tag's value, read every use of that tag. A name that a macro also compares can blank out name plates.

## The window

The window is made with [Slint](https://slint.dev). `ui/app.slint` holds the layout, and `vntl-gui.rs` connects its callbacks. Long work, like a translation or a download, runs on a thread of its own. It reports back with `Event::Log`, `Event::Progress` and `Event::Line`, which reach the window through `upgrade_in_event_loop`.

To keep the look, take colours from the `Theme` tokens at the top of `app.slint`. Corners stay square, and there are no gradients or eased animations.

## Where things are kept

Each game's translations, notes and settings are in `vntl_work/` inside the game's folder: see [Your files](Your-files). What the app downloads for itself, like the text reader and the font pack, goes in `%APPDATA%\VN Translator`.
