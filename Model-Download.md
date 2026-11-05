**Model Download** sits beside the log. It lists models that suit the app, smallest first, with the download size and graphics memory each wants. **Get** downloads one and puts it to use, and **Use** switches to one you already have.

**All in one** at the top gets the set tested together, and picks each for its job: VNTL Llama 8B for the story, Gemma 3 12B and Qwen 2.5 VL 7B for menus, and the text reader, font pack and LaMa. That's 20.3 GB for a 12 GB GPU, and it gets only what you don't have yet. With these three models, the menus' English is also checked: see [How Kidoku handles the models](How-Kidoku-handles-the-models).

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
| Font pack (20 free fonts) | 110 MB | CPU | More looks for repainted images |
| Inpainting (anime LaMa) | 207 MB | CPU | Cleaner [Text over artwork](Text-over-artwork) |
| Qwen 2.5 VL 7B | 6.0 GB | 8 GB | Reads menu text best. **Use** makes it the menu reading model |
| Gemma 3 12B | 8.2 GB | 12 GB | The one tested most, slower on 8 GB |
| Gemma 4 12B | 8.0 GB | 12 GB | Not tested with this app yet |
| Gemma 4 26B | 18.7 GB | 24 GB | Not tested with this app yet |
| Qwen 3.5 27B | 17.5 GB | 24 GB | Not tested with this app yet |

The text models are fine-tuned on visual novels, because general models can refuse adult text. The image models are general ones, so they sometimes refuse, which costs at most a gender guess or a retry.

The text reader, the font pack and LaMa aren't Ollama models. They're kept in `%APPDATA%\VN Translator` and show **READY** once there.
