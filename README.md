# Rock Paper Scissors

Rock, paper, scissors against the computer, in plain HTML, CSS and JavaScript, packaged as an installable web app.

No framework, no build step. Open the page and play.

## How the game plays

1. You pick rock, paper or scissors by clicking one of the three images.
2. The page briefly shows a shake animation on both hands.
3. The computer's pick is revealed, and the result line reports win, lose or draw.
4. The score in the page keeps count for the session.

The logic in `script.js` is a straight mapping: each option image carries a `data-value`, the computer picks a random index, and a small table decides the outcome.

```js
// pick, shake, compare, update the result line
const options = ["rock", "paper", "scissors"];
const cpu = options[Math.floor(Math.random() * 3)];
```

## Files

```text
Rock-Paper-Scissor-Game/
├── index.html               # markup and the three option images
├── script.js                # game logic and animation timing
├── style.css                # layout, hand animation, result states
├── manifest.json            # PWA metadata: name, icons, theme, orientation
├── service-worker.js        # caching so the game works offline
├── pwabuilder-adv-sw.js     # PWABuilder's advanced service worker
├── package.json             # workbox-precaching, used by the service worker
└── images/                  # rock, paper, scissors hands and icons
```

## Run it

```bash
# simplest: open the file
open index.html

# or serve it, which is required for the service worker to register
npx serve .
# or
python3 -m http.server 8000
```

The service worker only runs over `http://localhost` or HTTPS, so the install prompt and offline caching need the second option.

## Installable

`manifest.json` sets the name, short name, theme colours, portrait orientation and the icon set, and `service-worker.js` precaches the shell with workbox. On Chrome or Android that is enough for the browser to offer "Add to home screen", and the game then opens without a network.

## Worth cleaning up

- `node_modules` and `package-lock.json` are committed; the only dependency is `workbox-precaching`, so a `.gitignore` entry would keep the repo to the source.
- The service worker version string needs bumping on each deploy, or clients keep the cached copy.
- A best-of-five mode and a persistent score would suit it better than a single round.

Built by [Ahmet Asaad Hammoud](https://github.com/Eng-Ahmet) in 2024.
