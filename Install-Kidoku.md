You'll need:

- Windows, the only system it's built and tested on
- [Ollama](https://ollama.com), which runs the models on your PC
- A GPU with about 6 GB of memory free, and about 6 GB of disk for the VN model

Get **Kidoku-Setup.exe** from the [latest release](https://github.com/vVKamiVv/Kidoku/releases/latest) and run it. It installs for your Windows user, with no administrator rights. Windows may warn about an unknown publisher, because the app isn't signed: choose **More info**, then **Run anyway**.

Start Ollama and open **Kidoku**. Under **Model Download**, beside the log, press **Get** on **All in one**: everything below, tested together, 20.3 GB for a 12 GB graphics card.

Or pick your own. Press **Get** on the biggest text model your graphics card holds. **VNTL Llama 8B** suits 8 GB. Two more are optional, but do jobs the translation model can't:

- **Text reader**, 33 MB. Reads Japanese in menus and screenshots, on the CPU.
- **An image model**, like **Gemma 3 12B**. Works out genders, translates menu labels, retries failed lines and measures screenshots.

Whatever you download is put to use right away.

Would rather compile it? See [Building it yourself](Building-it-yourself).

**Next:** [Your first translation](Your-first-translation)
