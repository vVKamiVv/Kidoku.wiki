Everything also works from a terminal, using `vntl.exe` from the [latest release](https://github.com/vVKamiVv/Kidoku/releases/latest), which runs without installing. If you built the app, it's in `app/target/release`.

```bash
vntl detect <game>
vntl translate <game> --model hf.co/lmg-anon/vntl-llama3-8b-v2-gguf:Q5_K_M --vision-model gemma3:12b
vntl write <game>
vntl share <game> <file>
vntl install <game> <file>
vntl fit <game> <screenshot>
vntl vndb <game> [title or id]
vntl pull <model>
vntl pull meikiocr
```

- `pull` downloads a model. `meikiocr` gets the text reader, and with no name you get the default VN model.
- Always name `--model`. Up to v0.2.2 its default is `gemma3:12b`, not the VN model. Later versions use VNTL Llama 8B.
- The window uses your image model automatically, but here you have to pass `--vision-model`. Without it, you don't get genders, menu images or retries.
- `--reading-model qwen2.5vl:7b` reads menu images with that model, while `--vision-model` writes their English.
- `write` puts what's saved so far into the game, without the model.
- `share` and `install` pass a finished translation to another PC. See [Sharing a translation](Sharing-a-translation).

## Options for `translate`

| Option | What it does |
|---|---|
| `--model <name>` | The model to translate with |
| `--url <address>` | The model server, Ollama by default |
| `--history <6-24>` | Earlier lines a VNTL model sees |
| `--vision-model <name>` | An image model, to read and repaint menu images |
| `--reading-model <name>` | A model that reads menu images better, such as `qwen2.5vl:7b`. The image model still writes their English |
| `--no-images` | Leaves menu images alone |
| `--art` | Ren'Py: also paints English over text in artwork. Slow, and it can look edited |
| `--reference <folder>` | A Ren'Py build with an official translation to copy from |
| `--label <name>` | Only this Ren'Py scene |
| `--file <name>` | Only this script or data file |
| `--ui` | With `--label` or `--file`, also translates the interface |
| `--fresh` | Starts over, setting the saved translations aside |
| `--retranslate` | Unity: retranslates text the game already has |
| `--redump` | Ren'Py: reads the script again after a game update |
| `--lang <name>` | The language slot in the game, `english` by default |

The [README](https://github.com/vVKamiVv/Kidoku#6-command-line) says what each command does.
