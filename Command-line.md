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

The [README](https://github.com/vVKamiVv/Kidoku#readme) lists every command and option.
