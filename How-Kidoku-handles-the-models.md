Kidoku works with up to four models. Each is good at some jobs and slips at others, and the slips repeat, so the app asks its questions in ways that catch them.

## What each model does

| Model | Its job | Good at | Slips |
|---|---|---|---|
| **Story model**, such as VNTL Llama 8B | The story | Japanese phrases, trained on visual novels | Writes every label as a line of story, so the quit button becomes "Game Over" |
| **Image model**, such as Gemma 3 12B | Menu English and genders | English a menu would show | Can be sure of a wrong meaning, as ご機嫌な, cheerful, read as grumpy |
| **Menu reading model**, such as Qwen 2.5 VL 7B | Reading menu pictures | Reading Japanese, and judging between two English versions | Its own English is wordy |
| **Text reader** | Reading plain lettering | Fast, on the CPU | Rounded or outlined lettering |

## The slips, and what Kidoku does

**A model leans to the first of two answers it's shown.** Every either-or question is asked both ways round, and the answer only counts when both agree.

**Letters that look alike get mixed up:** パ and バ, テ and デ, ノ and a slash. The picture can't settle these, so the words do: the model is asked which reading is real Japanese. A title on a pop-up in fancy lettering takes the spelling a plain list on the same screen has.

**A shape or English gets read as Japanese**, as a ♪ read as a menu word. The model is asked plainly whether the picture holds Japanese, and a reading too long for its space is dropped.

**A model can be sure of a wrong meaning.** With a menu reading model picked, each label's English is checked:

1. The story model translates the label too.
2. The menu reading model judges between that and the image model's English.
3. Where it prefers the story model's, the image model puts that as a menu has it, from the English alone, so its own wrong idea can't come back.
4. The change is kept only if the judge prefers it over the first English.

Without a menu reading model, nothing is changed, since the story model's own slips would get through.

**Answers change with what's beside them.** Each label is checked on its own, and labels go to the model a picture at a time, so one picture's changes don't move another's English.

**Two big models may not fit on the card together.** They run one at a time, in turns, so an 8 GB card doesn't keep reloading them.

## What's left alone

A label that already shows its own English, smaller under the Japanese, stays as it is. So do checkboxes, icons and marks beside a label.

## What you can change

- **All in one** under [Model Download](Model-Download) gets the three models the check uses.
- To correct a label, edit `vntl_work/image_labels.txt` and run **Translate** again. A line ending `[short]` is the English used where the full one doesn't fit.
- Corrections the app made itself are in `%APPDATA%\VN Translator\label_memory.txt`, and are used in every game. Delete a line to stop one being used.
