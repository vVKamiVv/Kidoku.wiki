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
