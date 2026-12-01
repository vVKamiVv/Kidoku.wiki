A PC that can run the models can translate a game for one that can't. The translation goes in one `.kidoku` file, and the other PC installs it without any model.

**To share:** translate the game, pick its folder on the Game tab, press **Share translation…** and save the file. Send it however you like.

**To install:** pick the same game's folder, press **Install shared…** and choose the file.

- It holds what Kidoku changed or added: the story, menus and repainted pictures. Changed files go as their differences from the game's own, so the file stays small and carries none of the game.
- It only installs over the same version of the game. Kidoku checks every file first and writes nothing if one doesn't match.
- **Remove translation** takes it out again, as with your own translations.
- Install files only from people you trust: a translation can change the game's program, as some engines need.
- A game updated after it was translated can't be shared until it's translated again.

From a terminal: `vntl share <game> <file>` and `vntl install <game> <file>`.
