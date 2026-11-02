**Model** is the server and the model that translates the story. The server address is Ollama's unless you changed it.

**Image model** does the jobs that need a model that follows instructions:

| Job | Without an image model |
|---|---|
| Working out character genders | Genders stay as you set them |
| Translating and repainting menu images | Images stay in Japanese |
| Measuring the message box | **Fit text to the box** only measures Japanese, with the text reader |
| Translating names and menu terms on RPG Maker | The VN model does it, less reliably |
| Retrying RPG Maker lines that failed the checks | They stay in Japanese |

**Memory** is how many earlier lines the model sees, from 6 to 24. The model starts from this many and keeps up to twice as many before forgetting the oldest in one go, which keeps it fast. You can move it during a run, and it applies to new lines. More reads better and runs a little slower:

| Memory | Lines per minute |
|---|---|
| 6 lines | About 98 |
| **12 lines (default)** | **About 91** |
| 24 lines | About 82 |

<sub>Measured side by side on an RTX 3060 Ti 8 GB with other programs using the card. A free card went about twice as fast.</sub>

**Live usage** updates every 2 seconds while the tab is open:

| Row | What it tells you |
|---|---|
| This app | The app's own RAM and CPU |
| Model server | Ollama's RAM and CPU |
| Each loaded model | How much is in VRAM and how much in RAM |
| Graphics card | VRAM used by every program on the card, and how busy it is |

Meters are pink when normal, yellow when high and red when nearly full. A model's meter works differently: **green** means it fits on the card, and **yellow** means part of it spilled into RAM, which is much slower. If you see yellow during a run, close other programs that use the GPU.

The graphics card row needs an NVIDIA card. Model rows need Ollama.
