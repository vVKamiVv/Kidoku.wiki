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

### The Recommended tab

This tab lists models that suit the app, split into **Text models** and **Image models**, smallest first. Each one shows its download size and the graphics card memory it wants. Press **Get** to download one: the bar at the bottom follows the download, and the model is put to use when it's done. A model you already have shows **Use**, or **IN USE** if it's the one picked.

| Text model | Download | GPU | |
|---|---|---|---|
| VNTL Gemma 2B | 2.8 GB | 4 GB | For small GPUs |
| **VNTL Llama 8B** | **5.7 GB** | **8 GB** | **The default** |
| VNTL Llama 8B, finer | 8.5 GB | 12 GB | The same model, less compressed |
| VNTL Gemma 27B | 13.4 GB | 16 GB | A much larger model |
| VNTL Gemma 27B, finer | 19.4 GB | 24 GB | The strongest here |

| Image model | Download | GPU | |
|---|---|---|---|
| **Text reader (meikiocr)** | **33 MB** | **CPU** | **Reads Japanese in images. Get this first** |
| Font pack (20 free fonts) | 110 MB | CPU | More looks for repainted images, brush lettering too |
| Gemma 3 12B | 8.2 GB | 12 GB | The one tested most with this app, and slower on 8 GB |
| Gemma 4 12B | 8.0 GB | 12 GB | Not tested with this app yet |
| Gemma 4 26B | 18.7 GB | 24 GB | Not tested with this app yet |
| Qwen 3.5 27B | 17.5 GB | 24 GB | Not tested with this app yet |

All the text models are fine-tuned on visual novels, because general models can refuse adult text. The image models are general ones, so they can refuse it too. That can cost you a gender guess or a retry, but nothing else.

The text reader isn't an Ollama model. It's kept in `%APPDATA%\VN Translator\ocr` and used by itself once it's there, so it shows **READY** and has nothing to pick.

---

[← `>>3` The Game tab](The-Game-tab) &nbsp;&nbsp;|&nbsp;&nbsp; [`>>5` The Game Data tab →](The-Game-Data-tab)
