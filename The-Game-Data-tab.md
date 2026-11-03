What the app knows about the game. All of it is optional, and the character list does the most for a translation.

**Import VN data from VNDB** fills it in. The box starts with the folder's name: use the game's title or VNDB id, like `v17`, if that finds the wrong game. Only the title is sent to [vndb.org](https://vndb.org), and it only fills blanks, so your edits stay. Import before your first run, so the genders are known from the start.

VNDB can spell names differently from the game, so fix them in the list if needed. Characters are listed as they first appear, so it spoils nothing.

**Synopsis** goes to the model in every prompt, so keep it short.

**Descriptions** are for you, and don't go to the model.

**Characters** tells the model who's who:

| Column | What to put there |
|---|---|
| **Original name** | The name as the game writes it, like ハナ |
| **English name** | How to spell it. This goes into the game as written |
| **Gender** | Female, Male, Non-binary or Not set. It decides the pronouns |

The app adds the names it finds during a run. Press **Add character** for anyone it missed.

The app can fill in genders and spot two names for one person: see [Genders and linked names](Genders-and-linked-names).
