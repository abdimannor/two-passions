# Two Passions

A page in Swedish about poetry and boxing, where scrolling is a three-round bout. The scroll position becomes a single beat: the poem types itself out a line at a time, the boxing card answers each line with a jab, everything holds still in the rests between rounds, and if you turn the sound on, a synthesised bell opens each round.

Live at [abdimannor.github.io/two-passions](https://abdimannor.github.io/two-passions/).

## The idea

Two cards sit side by side, one for poetry and one for boxing, and a section underneath names what they share: rhythm, precision and presence. In the page's words, a word too many can ruin a poem and a movement too late can decide a round. The page started as a two-column layout exercise, and its eyebrow still says so. It has since become a study in giving a page a beat, so that the shared rhythm the text claims can be felt while reading.

## What you can do on the page

- Scroll through three rounds. Each round takes 30 percent of the scroll and each rest 5, so Rond 1 opens at the top of the page and Rond 3 closes at the bottom whatever the screen size. A slim bar at the top shows the current round and adds "vila" (rest) between rounds.
- Set the tempo, from 60 to 140 BPM in steps of 5. At 80 BPM one jab lands per line of poetry, and faster tempos land more. The setting is remembered.
- Turn the sound on. It is off by default and never plays on its own: the audio context is only created when you press the speaker button. A soft metronome tick keeps the tempo during a round, each jab lands a muffled thud, and a bell rings at the start of each round. There are no audio files.
- Save the page as a poster. "Spara som affisch" draws the headline, a still frame from each card and the three shared words onto a 1080 × 1350 canvas, in colours and fonts read from the page's own CSS custom properties, and downloads a PNG. Nothing leaves the browser.
- Pause the motion with the button in the control bar. The choice is remembered.

## How the beat works

`rhythm.js` wraps every word of the poem in a span without changing the text, then groups the words into the lines they actually wrap onto at the current width, and gives each word a position `--k` (its line plus its place in the line). A `ResizeObserver` measures again when the layout changes.

On scroll, at most once per animation frame, the script turns the scroll position into a round, a rest flag and one number, `--beat`, from 0 to 1. It writes that number to the diptych and leaves the rest to CSS. A word is revealed when the beat passes its `--k`. The boxing card's shadow, offset, heading and label spacing are all computed from a jab value derived from the same beat and the tempo, and during a rest the jab is set to zero, so the gloves drop. The script also sends a `beat` event whenever the round, line or jab changes, which is what the sound listens to.

## The sounds

`synth.js` builds the three sounds from oscillators and noise:

- The tick is a short triangle wave at 1650 Hz.
- The thud is a sine falling from 140 to 42 Hz for the body of the punch, plus a burst of low-passed noise for the glove on the bag.
- The bell imitates a struck metal plate: a 620 Hz fundamental with partials at 2.76, 5.4 and 8.93 times that frequency. Those ratios are not whole numbers, and that is what gives the sound its metallic ring. The higher partials die away faster.

The metronome is scheduled ahead on the audio clock (a 25 ms timer, 120 ms of lookahead) so it stays steady when the page is busy. It stops in every rest and after the last round.

Each sound takes any `BaseAudioContext`, so the same code runs live in `sound.js` and offline in the audio test.

## Motion and accessibility

Motion is on by default, also when the operating system asks for reduced motion; that is a deliberate choice, and the tests check it. `motion.js` runs in `<head>` and sets `<html data-motion>` before the first paint. All movement lives in CSS behind `:root[data-motion="on"]`, so turning motion off stops everything in one place: the typing, the jabs, the loops beside the images and the hover zoom.

The card images are animated WebP with a GIF fallback inside `<picture>`. Each picture also has a still JPG source with `media="not all"`; when motion is off, the script switches that source to `media="all"` and the browser shows the still frame instead.

Words the poem has not reached yet still have 80 percent opacity, so the text passes WCAG AA contrast before it is revealed; colour and a slight blur carry the reveal. The round bar marks the current round with `aria-current="step"`, and the sound button changes its accessible name between "Slå på ljud" and "Stäng av ljud".

## How it is built

Plain HTML, CSS and ES modules, no dependencies and no build step.

| File | Job |
|---|---|
| `index.html`, `style.css` | The hero, the two cards and the shared core. The cards go to two columns from 48rem |
| `rhythm.js` | Words, lines, rounds and the beat |
| `sound.js`, `synth.js` | The sound layer and the sounds themselves |
| `poster.js` | The PNG poster |
| `controls.js` | On narrow screens, tempo and poster fold behind a "Mer" button |
| `motion.js` | The motion attribute, the still-frame switch and the pause button |
| `assets/` | The animated card images (WebP of about 0.5 MB each, with GIF fallbacks of 1.8 and 2.6 MB) and one still frame of each |

## Running and testing

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

```sh
npm ci
npx playwright install chromium firefox webkit
npm run validate   # html-validate
npm test           # Playwright in three engines, then the audio test
```

The Playwright suite checks the page for console errors, failed requests and axe-core violations, follows the round indicator through a scroll, reloads to check that the tempo is kept, downloads the poster, checks the sound button's name and icon, and checks that motion is on by default under reduced motion and stays off after the button.

`tests/audio.mjs` renders the bell, tick and thud from `synth.js` in an `OfflineAudioContext` in headless Chromium and measures each one. Every sound must be audible and below clipping, and must start and end without a hard edge, which would be heard as a click. The bell must last longer than a second, the tick under 150 ms and the thud under 400 ms. A plain DFT checks that the thud is below 200 Hz, the tick above 1000 Hz and the bell's fundamental between 400 and 900 Hz.

GitHub Actions runs validation and tests on pushes and pull requests, and pushes to `master` deploy to GitHub Pages.

## Possible next steps

A closing reflection or a longer essay in the page's own voice, and a gallery or timeline.

MIT License, see [LICENSE](LICENSE).
