You'll need:

- Windows, the only system it's built and tested on
- [Ollama](https://ollama.com), which runs the models on your PC
- A GPU with about 6 GB of memory free, and about 6 GB of disk for the VN model

Get **Kidoku-Setup.exe** from the [latest release](https://github.com/vVKamiVv/Kidoku/releases/latest) and run it. It installs for your Windows user, with no administrator rights, and adds Kidoku to the Start menu. Windows may warn about an unknown publisher, because the app isn't signed: choose **More info**, then **Run anyway**.

Start Ollama and open **Kidoku**. In the app, open the **Recommended** tab and press **Get** on the biggest text model your graphics card holds. **VNTL Llama 8B** is the one for 8 GB, about 6 GB to download.

Then get two more from the same tab. They're optional, but they do jobs the translation model can't:

- **Text reader**, 33 MB. It reads Japanese in menus and screenshots on the CPU, so it needs no GPU memory.
- **An image model**, like **Gemma 3 12B**. It works out genders, translates menu labels, retries lines that failed and measures English screenshots.

Whatever you download is put to use right away. To switch later, press **Use** on the Recommended tab or pick it on the **Model** tab.

Would rather compile it? See [Building it yourself](Building-it-yourself).

**Next:** [Your first translation](Your-first-translation)
