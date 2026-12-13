# Mission: Uranus

A 3D space adventure about the planet Uranus, made for Esmé's school project.

Commander Esmé rides in a cupola spaceship along Voyager 2's real route, with ORBI, the ship's computer. She launches from Earth in August 1977, swings past Jupiter in 1979 and Saturn in 1981, and arrives at Uranus in January 1986. The game has:

- Objects to scan: the planet, its rings, the five big moons, Voyager 2 and a secret moon. Each scan gives XP and a data card.
- Levels, from Cadet up to Ice Giant Expert.
- Rooms to unlock: the Orbit Lab (periapsis and apoapsis), the Navigation computer (the trip from Earth), the Archive and the Final Exam.
- Synthesised sound effects and space music.
- An ending: when every quest is done, the commander is promoted to Ice Giant Expert and gets a certificate they can save or print.

The game runs on one screen, with no scrolling, and it works on laptops, tablets and phones.

## What's in this folder

```
mission-uranus/
├── index.html          the whole game
├── js/
│   ├── three.min.js    3D engine (Three.js r128, MIT licence)
│   ├── OrbitControls.js
│   └── THREE-LICENSE.txt
├── manifest.json     lets phones add it to the home screen
├── icons/            home-screen icons
├── .nojekyll           tells GitHub Pages to serve the files as they are
└── README.md
```

Everything the game needs is in this folder. The only things that come from the internet are two Google Fonts. If a school network blocks those, the game still works and simply uses the computer's own fonts.

## Put it online with GitHub Pages (about 5 minutes)

1. Sign in at github.com and click **New repository**.
2. Name it `mission-uranus`, set it to **Public**, and click **Create repository**.
3. On the new repo page, click **uploading an existing file**.
4. Open the unzipped `mission-uranus` folder on your computer. Select **everything inside it** (`index.html`, `manifest.json`, the `js` and `icons` folders, `README.md` and `.nojekyll`) and drag it all onto the page. Then click **Commit changes**.
   - If you can't see `.nojekyll`, that's fine. On a Mac, press Cmd + Shift + . in Finder to show hidden files. On Windows, tick View > Hidden items. The game works without it.
5. Go to **Settings > Pages**. Under "Build and deployment", set the Source to **Deploy from a branch**, the branch to **main**, and the folder to **/ (root)**. Click **Save**.
6. Wait about a minute and refresh. GitHub will show the link:

   `https://YOUR-USERNAME.github.io/mission-uranus/`

Share that link with the class.

## Make changes later

Open the repo on GitHub, click `index.html`, then click the pencil icon to edit it. Commit the change, and the site updates within a minute or two.

## Restart or replay

Tap **☰ Menu** in the top-right corner. From there you can resume, replay the flight to Uranus, replay ORBI's briefing, turn the sound on or off, or **Restart mission**. Restart needs a second tap to confirm. It wipes all XP and cards, so a new commander can start fresh.

## Phones and tablets

The game runs in Chrome on Android and Safari on iPhone and iPad.

- **Sound on iPhone:** sound starts when you tap Launch. If it's quiet, check the volume buttons.
- **Full screen, like an app:**
  - On iPhone or iPad, open the link in Safari, tap the Share button, then **Add to Home Screen**. The Uranus icon then opens the game full screen.
  - On Android, open the link in Chrome, tap the ⋮ menu, then **Add to Home screen**. Chrome on Android also has a **Full screen** button in the game's menu.
- **Saving the certificate:** press and hold the certificate picture, then choose Save to Photos (iPhone) or Download image (Android).

## Play it offline

Double-click `index.html` to open it in a browser. Saved progress is kept in that browser only.

## Facts

The facts were checked against NASA, the JPL Solar System Dynamics group and the Southwest Research Institute in December 2026. In the 3D view the moons are drawn 8 times bigger than they really are, so you can see them. The distances between them are to scale.
