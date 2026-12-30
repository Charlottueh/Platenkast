# Platenkast 🎶

**A DIY music timeline party game. Print your own cards, scan a QR code, listen to a mystery song and guess the year.**

Platenkast (Dutch for "record cabinet") is a small web app that works in two ways:

1. **Card maker:** turns a list of songs into printable, double-sided cards. Each card has a QR code on the front and the year, artist and title on the back.
2. **Blind player:** scans a card and plays the song through Spotify while hiding the title and artist, so nobody can peek.

It's a single static web page with no server, no account and no tracking. It installs on your phone like a real app.

---

## Features

- 🎴 **Printable cards** of 6.5 × 6.5 cm (2.56 in), 12 per page, on A4 or US Letter
- 🔁 **Double-sided printing:** backs are mirrored, so they line up behind the right QR code
- 🕰️ **A style for every decade:** art deco 1930s, rock 'n' roll 1950s, flower-power 1960s, disco 1970s, synthwave 1980s, Memphis 1990s, Y2K 2000s, Instagram 2010s, TikTok-era 2020s, and more
- 🙈 **Blind playback:** the Spotify player sits behind a cover, so you only see the play button. Tap **Reveal** to show the song
- 📷 **Built-in QR scanner,** or scan with your phone's regular camera app
- 🎧 **Plain Spotify links work too:** the scanner also reads ordinary Spotify QR codes and track links
- 📱 **Installable app (PWA)** with a home-screen icon and full-screen mode
- 📥 **Import a whole playlist** through a CSV export from [Exportify](https://exportify.net)
- 🖨️ **Ink saver:** an optional white front
- 🎵 **Comes with 384 songs** from 1908 to 2024

---

## Quick start

### 1. Put it online

The app has to be served over **https** (camera access needs it, and the QR codes point to your address). Any static host works. Two free options:

**Netlify Drop (easiest, no public repository)**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and sign up for free.
2. Drag the folder with all files onto the page.
3. You get an address like `https://your-name.netlify.app`. You can rename it under *Site settings*.

**GitHub Pages**
1. Create a **public** repository and upload all files.
2. Go to *Settings → Pages*, choose branch `main` and click *Save*.
3. Your app will be live at `https://<username>.github.io/<repository>/`.

> Upload **all** files, not only `index.html`: the icons, `manifest.webmanifest` and `sw.js` are needed for the installable app.

### 2. Print the cards

Use a computer with Chrome or Edge for the best results.

1. Open **your online address** and go to **Make cards**.
2. Check that *Address of this player* shows your online address. This address goes into every QR code.
3. Pick your paper size and click **Print cards**.
4. In the print dialog:
   - **Scale: 100%** (not "fit to page")
   - **Background graphics: on**
   - **Two-sided: flip on long edge**
5. Print pages 1–2 first and test a few cards with your phone, then print the rest.
6. Cut along the dashed lines.

No duplex printer? Print single-sided and glue fronts and backs together. Thick paper (160–200 gsm / 60–75 lb cover) feels like real cards. You can also choose **Save as PDF** and take the file to a print shop.

### 3. Install it on your phone

- **iPhone / iPad:** open the address in **Safari** → *Share* → **Add to Home Screen**
- **Android:** open the address in **Chrome** → tap **Install** (or ⋮ → *Install app*)

---

## How to play

1. Everyone gets one card face up (year showing) to start their own timeline.
2. On your turn, draw a card, tap **Scan card** and scan the QR code. Press the red play button. Nobody can see which song it is.
3. Place the card in your timeline where you think it belongs: before, between or after your other cards.
4. Flip the card. Right? You keep it. Wrong? It goes in the discard pile.
5. The first player with **10 cards** in their timeline wins.

**Bonus rule:** name the artist and title correctly for an extra card.

> 🎧 You hear full songs when you are logged in to Spotify in the browser or app you play in. Otherwise Spotify plays a 30-second preview.

---

## Using your own songs

On the **Make cards** tab, edit the list. Use one song per line:

```
year ; artist ; title ; Spotify link
1982 ; Michael Jackson ; Billie Jean ; https://open.spotify.com/track/7J1uxwnxfQLu4APicE5Rnj
```

- The order of the columns doesn't matter, and pasting from Excel or Google Sheets (tab-separated) works too.
- To get a Spotify link, open the song in Spotify and choose *Share → Copy Song Link*.
- To import a whole playlist, export it at [exportify.net](https://exportify.net) and choose the CSV file in the app.

**Watch the years.** Spotify reports the year of the *album* a track is on, so songs from compilations and remasters often show a year that's too late. Check them before you print. The included list already uses each song's original release year.

Your edits are saved in your browser (localStorage).

---

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: player, card maker, styles, song list and the bundled QR libraries |
| `manifest.webmanifest` | App name, colours and icons for installing on a phone |
| `sw.js` | Service worker: caches the app so it opens fast |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | App icons |

---

## Privacy

Platenkast has no backend, no analytics and no cookies of its own. Everything happens in your browser. Spotify's embedded player loads only when you play a song and follows [Spotify's own privacy policy](https://www.spotify.com/legal/privacy-policy/).

---

## Credits

- QR code generation: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT)
- QR code scanning: [jsQR](https://github.com/cozmo/jsQR) by Cosmo Wolfe (Apache-2.0)
- Playback: [Spotify iFrame API](https://developer.spotify.com/documentation/embeds)
- Fonts: [Google Fonts](https://fonts.google.com)

## Disclaimer

Platenkast is a personal, non-commercial fan project. It is not affiliated with, endorsed by or connected to Spotify or any commercial music card game. Spotify is a trademark of Spotify AB. All songs play through Spotify's official embedded player; no music is stored or distributed by this app.
