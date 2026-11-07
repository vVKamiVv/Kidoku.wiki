Pick a folder and the Game tab names the engine. **Speakers** means the model is told who's talking, which also lets genders work themselves out. **Fit** means it has the **Fit text to the box** button.

| Engine | Speakers | Menu images | Fit | Keep in mind |
|---|---|---|---|---|
| Ren'Py | Yes | Labels on plain backgrounds, and text over artwork if you turn it on | | The game starts briefly so its script can be read |
| Unity | Yarn Spinner games | Yarn Spinner games: text over artwork if you turn it on | | Only games using Unity's Localization package or Yarn Spinner. On Yarn Spinner games the text the code holds changes too, so menus and scores come out in English, and labels shrink to fit their boxes |
| Liar-soft | Yes | Yes | | Speakers come from the game's name plates, so they need the text reader or an image model. The plates are repainted in English too, keeping their brackets. The engine patch needs a matching build |
| RPG Maker MV/MZ | Yes | Short images | Yes | Unlisted plugin settings stay Japanese |
| RPG Maker XP/VX/Ace | | | Yes | Script text is only changed where it's plainly shown on screen |
| RPG Maker 2000/2003 | | | Yes | Long messages go on to a new page |
| Malie | Yes | | Yes | Needs a Camellia key in the game's program. Older LIBU archives work too |
| SiglusEngine | Yes | System pictures | Yes | The key is worked out from the game's scenes. The right-click menu and dialogs change too |
| QLIE | Yes | | Yes | FilePackVer3.1 packs only |
| Wolf RPG Editor | Yes | | Yes | Old archives only |
| RealLive | Yes | | Yes | Compilers 10002, 110002 and 1110002; the second key of the newer two is worked out from the scripts. Loose `SEENnnnn.TXT` files count too. The right-click menu and dialogs change too |
| CatSystem2 | Yes | | Yes | The passphrase must be in the game's program |
| Majiro | Yes | | Yes | ArcV3 archives only |
| YU-RIS | Yes | | | The engine's own wrap may cut words |
| BGI/Ethornell | Yes | Labels and buttons | Yes | ARC20 and older PackFile archives, BSE-encrypted files and CBG pictures. Buttons with a textured face stay Japanese |
| AdvHD | Yes | | Yes | Shift-JIS scripts only |
| KiriKiri | Often | | Yes | `.ks` scripts, also in the encrypted archives below; not `.scn` |
| Artemis | Yes | Plain labels and drawn names | Yes | Version 6 and 8 archives. On version 8 the game's archive stays as it is, and the English goes in one of its own |
| Softpal | Yes | | Yes | `Sv20` scripts only |
| FVP | Yes | | Yes | Strings the script only compares stay Japanese |
| TyranoScript | Yes | | | The engine's prompts change; other text in `.js` and HTML stays Japanese |
| NScripter | Yes | | Yes | Old saves won't line up with the new script |

## KiriKiri encryption

Kidoku tries each of these on a few files and keeps the one that gives back the checksum the archive stores, so a wrong guess changes nothing. Translated files go back under the same encryption.

| Encryption | Games |
|---|---|
| cxdec, with the table from the game's `.tpm` plugin | Fate/hollow ataraxia, Comyu - Kuroi Ryuu to Yasashii Oukoku, Mahou Tsukai no Yoru, Natsuzora Kanata, Tenshin Ranman - Lucky or Unlucky!?, Dracu-Riot!, Kourin no Machi, Lavender no Shoujo, Ushinawareta Mirai o Motomete, Karakara |
| Fixed XORs | Fate/stay night, Imouto no Okage de Motesugite Yabai., Kamidanomi Shisugite Ore no Mirai ga Yabai., Re:birth colony ~Lost azurite~, Dieselmine games |
| XORs keyed by each file's checksum | Any game using a plain, inverted or mixed XOR, a 31-byte rotating key, or a byte folded from the checksum |

Other cxdec games and newer schemes such as hxv4 aren't supported yet. Hashed file names come back from the archive's name chunks, indexes split into parts are followed, and scrambled `FE FE` text is read and written back as plain UTF-16.
