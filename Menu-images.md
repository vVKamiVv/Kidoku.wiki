With an image model picked and **Translate menu images** on, the app reads the text in interface images, translates each screen together, and paints the English in. The text reader does most of the reading. Without it, the image model reads everything, which is much slower.

The English uses the font on your PC closest to the game's lettering, chosen once per game. The **Font pack** under Model Download adds 20 more Japanese fonts to choose from.

Only text on a plain or transparent background is repainted. That protects your game's art, so these stay in Japanese:

- Text drawn over artwork, like a name on a character portrait
- Anything joined to a picture, so the app can't tell where the text ends

On Ren'Py, every picture in the game is checked, and characters are left alone.

On BGI, menu screens are sheets of labels and buttons. Checkboxes and marks beside a label stay, and a checked or striped strip behind a label is drawn back under the English. The image model reads every label, since the text reader misreads their rounded lettering, so this takes several minutes. A [menu reading model](The-Model-tab) reads them better and faster.

On SiglusEngine, the system pictures in the `g00` folder (those the game's settings name, and those with `sys` in their names) are read, each state of a button on its own, and written back in place.

A label that already shows its own English stays as it is: under the Japanese, or, on a button, beside or under it at any size. So does a button whose lettering is one big design, and anything on artwork.

On Artemis, names drawn as pictures are read whole and spelled as your character list has them, so a name with no English stays Japanese.

To correct a label, edit `vntl_work/image_labels.txt` and run **Translate** again. Each line is the reading, then the English:

```text
読み取り = The English label
```

A line ending `[short]` is the English used where the full one doesn't fit.

To have the menus read and translated from scratch, as after an update that reads them better, press **Read menus again…** on the Game tab, then **Translate**. Your corrections in `image_labels.txt` go too.

A menu gives the model little to go on, so check vague labels like `Volume` against what the setting does. With a menu reading model picked, the app checks the English itself against the story model, and remembers its corrections for every game: see [How Kidoku handles the models](How-Kidoku-handles-the-models).

Ren'Py games and Unity games with Yarn Spinner can go further: see [Text over artwork](Text-over-artwork).
