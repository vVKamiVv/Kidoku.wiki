Ren'Py games can go further with **Text over artwork**, which needs the text reader and an image model. The reader looks through each picture for Japanese rows, then the app covers each one with a patch built from the pixels around it and writes the English on top in white with a dark edge.

This is off by default for good reasons:

- It can take minutes: about 90 seconds for 400 pictures on a test game
- The patch shows, above all over faces or fine detail
- The reader can take a shape for text, and then a piece of the picture is painted over
- It reads PNG, WebP and JPEG, so pictures in other formats stay as they are

Your game's own files aren't changed, and **Remove translation** takes the pictures out. What it found is saved in `vntl_work/art_rows.json`, so a stopped run carries on.

To correct a label, see [Menu images](Menu-images).
