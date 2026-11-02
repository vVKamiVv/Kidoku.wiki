With an image model picked and **Translate menu images** on, the app finds the text in interface images, translates each screen together, and paints the English in. The text reader reads the labels, and the image model only reads what the reader can't, like a label running down the image. Without the text reader, the image model reads them all, which takes much longer.

The English is drawn in the font on your PC closest to the game's own lettering. The app finds it by redrawing the Japanese in each font and comparing the shapes, once per game, and saves the choice. The **Font pack** on the Recommended tab adds 20 free Japanese fonts to choose from, and a game matches again once after you get it.

Only text on a plain or transparent background is repainted. That protects your game's art, so these stay in Japanese:

- Text drawn over artwork, like a name on a character portrait
- Anything joined to a picture, so the app can't tell where the text ends

On Ren'Py the app looks through every PNG, WebP and JPEG in the game, not just the `gui` folder. A tall picture only counts if it has a plain backdrop, so characters are left alone, and a label on a picture has to read the same at two sizes before it's touched.

On Artemis, names drawn as pictures are read whole and spelled as your character list has them, so a name with no English stays Japanese.

### Text over artwork

Ren'Py games can go further with **Text over artwork**, which needs the text reader and an image model. The reader looks through each picture for Japanese rows, then the app covers each one with a patch built from the pixels around it and writes the English on top in white with a dark edge.

This is off by default for good reasons:

- It can take minutes: about 90 seconds for 400 pictures on a test game
- The patch shows, above all over faces or fine detail
- The reader can take a shape for text, and then a piece of the picture is painted over
- It reads PNG, WebP and JPEG, so pictures in other formats stay as they are

Your game's own files aren't changed, and **Remove translation** takes the pictures out. What it found is saved in `vntl_work/art_rows.json`, so a stopped run carries on.

To correct a label, edit `vntl_work/image_labels.txt` and run **Translate** again. Each line is the reading, then the English:

```text
読み取り = The English label
```

Some labels come out short or vague, because a menu gives the model little to go on. A label like `Volume` is worth checking against what the setting really does.

---

[← `>>7` Making text fit the box](Making-text-fit-the-box) &nbsp;&nbsp;|&nbsp;&nbsp; [`>>9` Stopping, starting over and undoing →](Stopping-starting-over-and-undoing)
