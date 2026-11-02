Ren'Py games and Unity games with Yarn Spinner can go further with **Text over artwork**, which needs the text reader and an image model. The reader looks through each picture for Japanese rows, then the app covers each one with a patch built from the pixels around it and writes the English on top in white with a dark edge.

This is off by default for good reasons:

- It can take minutes: about 90 seconds for 400 pictures on a test game
- The patch shows, above all over faces or fine detail
- The reader can take a shape for text, and then a piece of the picture is painted over
- On Ren'Py it reads PNG, WebP and JPEG, so pictures in other formats stay as they are
- On Unity it reads the common texture formats, and small text on a big sprite sheet can be missed

On Ren'Py your game's own files aren't changed. On Unity the pictures go into the game's files, and the originals are kept. Either way **Remove translation** takes the pictures out. What it found is saved in `vntl_work/art_rows.json`, so a stopped run carries on.

To correct a label, see [Menu images](Menu-images).
