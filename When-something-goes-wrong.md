| What you see | What to do |
|---|---|
| **Can't reach** the server | Start Ollama, then press **Refresh** |
| **See Model Download** in a model box | Press **Get** under **Model Download**, or `ollama pull` one, then **Refresh** |
| **No folder selected**, or no engine found | Pick the folder that holds the game's `.exe` |
| The engine is named but it won't run | Check [What each engine can do](What-each-engine-can-do) |
| **Fitting text needs the text reader or an image model** | Get one under **Model Download** |
| **The text reader only measures Japanese text** | Use a screenshot with a Japanese line, or pick an image model |
| **Download failed** | Check that Ollama is running and that the disk has room. The log has the reason |
| **The model found no long row of text** | Use a screenshot of a longer message |
| **N lines kept in Japanese** | Run **Translate** again: only those lines are retried. On RPG Maker, an image model retries them too |
| **Changed since Kidoku wrote it** | A game update changed the file. Press **Remove translation**, then **Translate** |
| **Not all removed** | Close the game, then press **Remove translation** again |
| Text runs off the box, or words break in half | Use **Fit text to the box**. See [Making text fit the box](Making-text-fit-the-box) |
| A name or menu is still Japanese | It's probably drawn into an image. See [Menu images](Menu-images) |
| Wrong name or spelling | Fix the English name on the Game Data tab, then **Translate** |
| Wrong pronouns | Set the gender on the Game Data tab, then use **Start over** |
| **VNDB has nothing called** that | Try the Japanese title, or the game's VNDB id, like `v17` |
| **VNDB import failed** | The log has the reason. It needs an internet connection, and VNDB limits how often it can be asked |
| Translation is very slow | Check **Live usage**. A yellow model meter means it spilled into RAM |

Still stuck? The last lines of the log usually say what went wrong. To report it, press **Save log…** on the **ABOUT** page and attach the file to an [issue](https://github.com/vVKamiVv/Kidoku/issues/new/choose). The file lists your Kidoku version, PC and models too. The game's own lines stay out of it, and your Windows user name is taken out of paths.
