| You want to… | Do this |
|---|---|
| Take a break | Press **Stop**, then **Translate** later. It carries on where it stopped |
| Try it partway | Press **Stop**, then run `vntl write <game>`. See [Command line](Command-line) |
| Apply a new model, or changed characters, to everything | Tick **Start over after changing characters or model**, then **Translate** |
| Redo the menu images only | Press **Read menus again…**, then **Translate** |
| Go back to Japanese | Press **Remove translation** |
| Translate again after removing | Press **Translate**. Your saved lines are kept, so it's quick |
| Update the game | Press **Remove translation**, update, then **Translate**. Saved lines are used where they still match. On Liar-soft, use **Start over** too |

**Start over** doesn't delete anything. The old translations are set aside as `cache_english.before-1.json`.

If a game update changed a file, **Remove translation** keeps the new file and saves the older original as `*.vntl-orig.old-N`.
