# Name song

Every name has a melody hiding in it. Type a name and the page plays a short song made from its letters, while a gold line traces the letters around an alphabet ring. The same name always plays the same song, so you can compare yours with your friends'.

## How to use it

1. Type a name in the box and press **Play** (or press Enter). Press **Stop** to end it early.
2. Or tap one of the sample names under the box.
3. Pick an **Instrument**: the name's own sound, Music box, Bells, Synth or Soft pad.
4. Pick a **Speed**: Normal, Slower or Half speed. Slower speeds help if you want to hum along.
5. Tick **Loop** to keep the song playing until you press Stop.
6. Press **Copy link to this song** to share it. The link opens straight to that name, for example `…/#marguerite`. On phones this opens the share menu.
7. Press **Save as audio** to download the song as a `.wav` file, with the instrument and speed you picked.

Your instrument, speed and loop choices are remembered in your browser.

## How a name becomes a song

- **Letters pick notes.** Each letter has a fixed spot on the alphabet ring and a note in the name's scale.
- **Vowels hold longer.** A, E, I, O, U and Y ring for two beats. Spaces are rests.
- **The whole name sets the mood.** It chooses the key, the scale (bright, dreamy, moody, folk or sweet), the tempo and the default instrument.

The melody plays once, then again an octave higher with a harmony, and ends on the key's root note.

## Run it locally

It's a single `index.html` with no build step and no dependencies. Open it in a browser, or serve the folder:

```sh
npx serve .
```

## Deploy

On [Vercel](https://vercel.com/new), import this repository, leave **Framework Preset** as "Other" with no build command, and deploy. Every push to `main` redeploys it.

## Browser notes

- Sound starts only after you press Play or a name; browsers block audio before a tap or click.
- Works in current Chrome, Edge, Firefox and Safari. On iPhone, Safari may open the `.wav` in a player instead of saving it; use the share button there to save it.
