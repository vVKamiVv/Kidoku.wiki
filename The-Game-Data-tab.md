This tab holds what the app knows about the game. All of it is optional and editable, and the character list is the best way to improve a translation.

**Import VN data from VNDB** is the quick way to fill it in. The box starts with the folder's name; change it to the game's title or its VNDB id, like `v17`, if that finds the wrong game. It only sends that title to [vndb.org](https://vndb.org), and it only fills blanks, so your spellings, genders and edits stay, and so do names from an official translation. Import before your first run: genders from VNDB save the image model the guesswork, and you get a character list straight away.

VNDB can spell names differently from the game, so point the app at an official translation if you have one, or fix them in the list. Where VNDB says a character turns out differently, the list has them as they appear, so it spoils nothing.

**Synopsis** goes to the model with the character notes. It's cut to about 1,000 letters on import, and it takes room in every prompt, so keep it short.

**Descriptions** are for you. Pick a character to read or edit theirs. They don't go to the model.

**Characters** tells the model who's who:

| Column | What to put there |
|---|---|
| **Original name** | The name as the game writes it, like ハナ |
| **English name** | How to spell it. This goes into the game as written |
| **Gender** | Female, Male, Non-binary or Not set. It decides the pronouns |

The app adds the names it finds during a run. Press **Add character** for anyone it missed.

**Genders work themselves out.** With an image model picked, each run reads a sample of the lines around each character with a blank gender, and fills it in. The log says what it decided.

On Ren'Py games that keep each character's art in a folder named after their speaker code, like `images/char/ch_07_ab/`, the model also looks at the character's sprite. The sprite wins if the two disagree, and the log flags that, so those are the rows to check. If the sprite could be either, the lines decide.

**Other names of one character are linked too.** On Ren'Py, the script often shows that two names are one person: a speaker code like `kd_q` belongs with `kd`, and a name variable like `pc2` belongs with `pc`. Those names share one answer, so a disguise follows the character's sprite and not its label, and the model is told they're aliases. Your rows stay as they are, and the log lists each link. A gender you set yourself on a row always stays.

The script can be wrong about this, so the **Game Data** tab lists these links under **Linked names**. Press **Unlink** on any that are really two people, or **Link** to put one back. The next **Translate** uses your choice.

- Anything you set by hand is left alone.
- Unclear answers stay blank and get asked again next run.
- It needs a character with at least 5 lines or a sprite, and an engine that names its speakers.
- It only runs while story is left to translate.
- Lines already translated keep their pronouns. To apply new genders to them, use **Start over**.

Glance over the answers before a long run: a wrong gender affects every line for that character.

---

[← `>>4` The Model and Recommended tabs](The-Model-and-Recommended-tabs) &nbsp;&nbsp;|&nbsp;&nbsp; [`>>6` The log →](The-log)
