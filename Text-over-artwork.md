Ren'Py games and Unity games with Yarn Spinner can go further with **Text over artwork**, which needs the text reader and an image model. The reader looks through each picture for Japanese rows, then the app fills each one in and writes the English on top in white with a dark edge.

With **Inpainting (anime LaMa)** from [Model Download](Model-Download), the rows are filled by a model that carries on the picture around them, patterns and edges too, so the patch hardly shows. It was trained on anime and manga pictures. Without it, the patch is blended from the pixels around it. LaMa runs on the CPU and takes a few seconds per picture. It replaced an earlier LaMa trained on photos: if Model Download offers **Get** again, press it, and the old file is removed.

This is off by default for good reasons:

- It can take minutes: about 90 seconds for 400 pictures on a test game
- Without LaMa, the patch shows, above all over faces or fine detail
- The reader can take a shape for text, and then a piece of the picture is painted over
- On Ren'Py it reads PNG, WebP, JPEG and AVIF, so pictures in other formats stay as they are
- On Unity it reads the common texture formats, and small text on a big sprite sheet can be missed

On Ren'Py your game's own files aren't changed. On Unity the pictures go into the game's files, and the originals are kept. Either way **Remove translation** takes the pictures out. What it found is saved in `vntl_work/art_rows.json`, so a stopped run carries on.

To correct a label, see [Menu images](Menu-images).
