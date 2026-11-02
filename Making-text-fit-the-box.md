Most engines don't say how wide their message box is, so the app starts with a sensible size. If the text overflows or breaks early, measure the real box:

1. Play to a **long** message that reaches the right edge of the box, and take a screenshot. Before translating is ideal: with the text reader, a Japanese line in a PNG, JPEG or WebP is measured on the CPU in a few seconds. Any other screenshot needs an image model.
2. On the **Game** tab, press **Fit text to the box…** and pick the screenshot.
3. Press **Translate**. Nothing is translated again: the app just rewrites the game to fit.

The width is saved for that game in `vntl_work/box.txt`:

```text
letters=39
rows=3
```

- The screenshot must show a line that truly reaches the edge. A short line gives a width that's too narrow.
- A saved width only ever comes down. To raise it, edit the file.
- Only width is measured, because the model can't count rows reliably. Set `rows=` by hand if you need to. It only matters on Artemis and NScripter, which start a new page by themselves.
- YU-RIS and TyranoScript wrap text themselves, so they don't have this button.

---

[← `>>6` The log](The-log) &nbsp;&nbsp;|&nbsp;&nbsp; [`>>8` Menu images →](Menu-images)
