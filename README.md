# Synonym Studio

A creative-writing trainer built around the Oxford thesaurus and dictionary activity sheets.

**Thesaurus activities** (10 units) and **Dictionary activities** (10 units, covering 51 dictionary sheets). Each unit has three steps:

1. **Challenge / Getting started**: interactive versions of the first part of each sheet.
2. **Super Challenge / Moving on**: interactive versions of the second part.
3. **Writing challenge**: five prompts (three written, two pictures) and a word bank.

## Word power scoring

The writing check rewards vocabulary and never takes points away.

- +3 for each rare word, +2 for each strong word, +1 for each good word (rarity from word-frequency data, checked against real dictionary words)
- +2 bonus for each word-bank word
- +5 for reaching the target length

Feedback lists the pupil's best words and offers "ideas to level up": tappable swaps for everyday words such as said, went and big.

## Word helper

A small "Not in your thesaurus?" link sits at the end of each activity and under each word bank. It asks the pupil to keep looking for 15 seconds, then needs the word spelled exactly. Each unit allows three look-ups, and the progress report lists them.

## Files

- `index.html`: the app
- `words.js`: word-rarity bands (about 75,000 words)
- `glossary.js`: the word helper: definitions and synonyms for 982 activity and word-bank words, written for this app, plus replacement word webs (spider, space, book, phobia, horror, fantasy, crime, cooking)
- `img/`: Gemini illustrations for the picture prompts
- `GEMINI-PROMPTS.md`: the prompts used for the thesaurus images

Open `index.html` in a browser. Progress saves in the browser.
