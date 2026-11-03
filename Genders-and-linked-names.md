**Genders work themselves out.** With an image model picked, each run reads a sample of the lines around each character with a blank gender, and fills it in. The log says what it decided.

On Ren'Py games that keep each character's art in a folder named after their speaker code, the model also looks at the sprite. The sprite wins if the two disagree, and the log flags those rows to check.

**Other names of one character are linked too.** On Ren'Py, the script often shows that two names are one person, like the speaker codes `kd_q` and `kd`. Those share one answer, and the model is told they're the same person. The log lists each link.

The script can be wrong, so the **Game Data** tab lists these under **Linked names**. Press **Unlink** on any that are really two people.

- Anything you set by hand is left alone.
- Unclear answers stay blank and get asked again next run.
- It needs a character with at least 5 lines or a sprite, and an engine that names its speakers.
- It only runs while story is left to translate.
- Lines already translated keep their pronouns. To apply new genders to them, use **Start over**.

Glance over the answers before a long run: a wrong gender affects every line for that character.
