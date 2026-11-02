You'll need:

- Windows, the only system it's built and tested on
- [Ollama](https://ollama.com), which runs the models on your PC
- A GPU with about 6 GB of memory free, and about 6 GB of disk for the VN model

Get **Kidoku-Setup.exe** from the [latest release](https://github.com/vVKamiVv/Kidoku/releases/latest) and run it. It installs for your Windows user, with no administrator rights, and adds Kidoku to the Start menu. Windows may warn about an unknown publisher, because the app isn't signed: choose **More info**, then **Run anyway**. To remove it, use **Installed apps** in Windows Settings. Games you translated keep their translation, so use **Remove translation** first if you want them back in Japanese.

When a new version is out, Kidoku says so at the top of its window. Press **Update** to download it, check it against its published checksum, and reopen in the new version, or **Later** to be reminded next time. Your settings, models and translations stay. An update can't start during a run.

The check only asks GitHub what the newest version is, and sends nothing of yours. To turn it off, clear **Check for updates when Kidoku starts** at the bottom of the **Recommended** tab. **Check now** there asks whenever you like.

To build it yourself instead, get [Rust](https://rustup.rs), the current stable version:

```bash
git clone https://github.com/vVKamiVv/Kidoku.git
cd Kidoku/app
cargo build --release
```

Then open **Kidoku.bat** in place of the installed app.

Start Ollama and open **Kidoku**. In the app, open the **Recommended** tab and press **Get** on the biggest text model your graphics card holds. **VNTL Llama 8B** is the one for 8 GB, about 6 GB to download.

Then get two more from the same tab. They're optional, but they do jobs the translation model can't:

- **Text reader**, 33 MB. It reads Japanese in menus and screenshots on the CPU, so it needs no GPU memory.
- **An image model**, like **Gemma 3 12B**. It works out genders, translates menu labels, retries lines that failed and measures English screenshots.

Whatever you download is put to use right away. To switch later, press **Use** on the Recommended tab or pick it on the **Model** tab.

---

[← Home](Home) &nbsp;&nbsp;|&nbsp;&nbsp; [`>>2` Your first translation →](Your-first-translation)
