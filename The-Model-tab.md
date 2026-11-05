**Model** is the server and the model that translates the story. The server address is Ollama's unless you changed it.

**Image model** does the jobs that need a model that follows instructions:

| Job | Without an image model |
|---|---|
| Working out character genders | Genders stay as you set them |
| Translating and repainting menu images | Images stay in Japanese |
| Measuring the message box | **Fit text to the box** only measures Japanese, with the text reader |
| Translating names and menu terms on RPG Maker | The VN model does it, less reliably |
| Retrying RPG Maker lines that failed the checks | They stay in Japanese |

**Menu reading model** is optional. It reads the Japanese in menu images, and the image model still writes their English. A model good at reading can be poor at English: on a BGI game, Qwen 2.5 VL 7B reading with Gemma 3 12B writing got 93% of labels right, against 87% for Gemma 3 12B alone, in about half the time. With one picked, it also judges the image model's English against the story model's: see [How Kidoku handles the models](How-Kidoku-handles-the-models).

**Memory** is how many earlier lines the model sees, from 6 to 24. More reads better and runs a little slower, and it can change during a run:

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
