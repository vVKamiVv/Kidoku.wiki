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
