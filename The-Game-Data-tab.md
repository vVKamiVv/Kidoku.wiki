This tab holds what the app knows about the game. All of it is optional and editable, and the character list is the best way to improve a translation.

**Import VN data from VNDB** is the quick way to fill it in. The box starts with the folder's name; change it to the game's title or its VNDB id, like `v17`, if that finds the wrong game. It only sends that title to [vndb.org](https://vndb.org), and it only fills blanks, so your spellings, genders and edits stay, and so do names from an official translation. Import before your first run: genders from VNDB save the image model the guesswork, and you get a character list straight away.

VNDB can spell names differently from the game, so point the app at an official translation if you have one, or fix them in the list. Where VNDB says a character turns out differently, the list has them as they appear, so it spoils nothing.

**Synopsis** goes to the model with the character notes. It's cut to about 1,000 letters on import, and it takes room in every prompt, so keep it short.

**Descriptions** are for you. Pick a character to read or edit theirs. They don't go to the model.

**Characters** tells the model who's who:

| Column | What to put there |
|---|---|
| **Original name** | The name as the game writes it, like ハナ |
| **English name** | How to spell it. This goes into the game as written |
| **Gender** | Female, Male, Non-binary or Not set. It decides the pronouns |

The app adds the names it finds during a run. Press **Add character** for anyone it missed.

The app can fill in genders and spot two names for one person: see [Genders and linked names](Genders-and-linked-names).
