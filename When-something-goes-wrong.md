| What you see | What to do |
|---|---|
| **Can't reach** the server | Start Ollama, then press **Refresh** |
| **No models yet, see Recommended** | Press **Get** on the **Recommended** tab, or `ollama pull` one, then **Refresh** |
| **No folder selected**, or no engine found | Pick the folder that holds the game's `.exe` |
| The engine is named but it won't run | Check [`>>10`](What-each-engine-can-do) |
| **Fitting text needs the text reader or an image model** | Get one on the **Recommended** tab |
| **The text reader only measures Japanese text** | Use a screenshot with a Japanese line, or pick an image model |
| **Download failed** | Check that Ollama is running and that the disk has room. The log has the reason |
| **The model found no long row of text** | Use a screenshot of a longer message |
| **N lines kept in Japanese** | Run **Translate** again: only those lines are retried. On RPG Maker, an image model retries them too |
| **Changed since vntl wrote it** | A game update changed the file. Press **Remove translation**, then **Translate** |
| **Target language must be one word** | Use one word in the language slot, like `english` |
| Text runs off the box, or words break in half | Use **Fit text to the box**. See [`>>7`](Making-text-fit-the-box) |
| A name or menu is still Japanese | It's probably drawn into an image. See [`>>8`](Menu-images) |
| Wrong name or spelling | Fix the English name on the Game Data tab, then **Translate** |
| Wrong pronouns | Set the gender on the Game Data tab, then use **Start over** |
| **VNDB has nothing called** that | Try the Japanese title, or the game's VNDB id, like `v17` |
| **VNDB import failed** | The log has the reason. It needs an internet connection, and VNDB limits how often it can be asked |
| Translation is very slow | Check **Live usage**. A yellow model meter means it spilled into RAM |

Still stuck? Copy the last lines of the log. They usually say what went wrong.

---

[← `>>12` Your files](Your-files) &nbsp;&nbsp;|&nbsp;&nbsp; [Home →](Home)
