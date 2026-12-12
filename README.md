# Manoj & Samadhi — Wedding Invitation Website 💚

A Sinhala wedding invitation website with a sealed-envelope opening, falling petals, a countdown, event details, a map, WhatsApp RSVP, and a **personalised invitation card** that guests (or you) can download with a name printed on it.

**Wedding:** Friday, 15 January 2027 · Poruwa 9.05 AM · 8.00 AM – 4.00 PM
**Venue:** Gonagama Hotel, Kelimune · **Contact:** 071 7933 602

---

## ✨ Features

- 💌 **Sealed envelope intro** — guests tap the green wax seal (with the couple's photo) to open the invitation; music starts on that tap
- 🌿 Card-matched design: cream paper, green headings, calla lilies, floral corners, drifting petals and hearts
- ⏳ Live countdown to the Poruwa ceremony
- 📅 "Add to calendar" button (.ics file)
- 🗺️ Embedded Google Map and a "get directions" button
- ✅ RSVP that opens WhatsApp with a ready message
- 🎴 **Personal card download** — type a name, choose the group (**ඔබට / ඔබ දෙපළට / පවුලේ සැමට**), and download a PNG. The name is printed on the dotted line, and the groups that don't apply are struck through
- 🔗 **Personal links** — `index.html?to=Name&g=2` opens the site with the guest's name and group already filled in
- 🎵 Background music with a mute/unmute button
- 📱 Responsive, and respects "reduce motion" settings

## 📁 Folder structure

```
Wedding/
├── index.html                  # the whole website (HTML + CSS + JS)
├── README.md
└── Assets/
    ├── images/
    │   ├── invcard.png         # the invitation card
    │   ├── couple.png          # enhanced couple illustration (soft edges)
    │   └── couple-seal.png     # round couple photo used inside the seal
    ├── js/
    │   └── card-data.js        # copy of the card image used by the card generator
    └── music/
        └── bg_music.mp3        # ← add your song here
```

## 🚀 Quick start

1. Put your song at `Assets/music/bg_music.mp3`.
2. Open `index.html` in a browser to preview it. (A local server is better: `python3 -m http.server 8000`, then visit `http://localhost:8000`.)
3. Upload the whole `Wedding` folder to any static host (Netlify, GitHub Pages, Cloudflare Pages, or your own hosting).

> **Autoplay note:** browsers only allow sound after a tap. That is why the music starts when the guest taps the envelope seal.

## 🎴 Sending personalised invitations

1. Open the site and scroll to **ඔබගේ පෞද්ගලික ආරාධනා පත්‍රය**.
2. Choose the group: **ඔබට**, **ඔබ දෙපළට**, or **පවුලේ සැමට**. The unselected options are struck through on the card.
3. Type the guest's name.
4. Then either:
   - press **පත්‍රය බාගන්න** to download the card as `Name - Wedding Invitation.png` and send the image on WhatsApp, or
   - press **සබැඳිය පිටපත් කරන්න** to copy the personal link, or
   - press **යවන්න / බෙදාගන්න** to share through your phone.

Personal links only work for guests after the site is published online.

## 🛠️ Customising

All settings are near the top of the card script inside `index.html`.

| What | Where |
| --- | --- |
| Name position and size on the card | `NAME_CX`, `NAME_CY`, `NAME_MAXW` |
| Strike-through positions | `GROUPS` (x-ranges) and `STRIKE_Y` |
| Countdown target | `new Date('2027-01-15T09:05:00+05:30')` |
| WhatsApp number (RSVP) | `wa.me/94717933602` |
| Colours | CSS variables in `:root` |
| Map location | the `iframe` and "Get directions" link in the map section |

### Changing the invitation card

Replace `Assets/images/invcard.png`, then regenerate `Assets/js/card-data.js` (it lets the download work even when `index.html` is opened from a folder):

```bash
python3 -c "import base64;b=base64.b64encode(open('Assets/images/invcard.png','rb').read()).decode();open('Assets/js/card-data.js','w').write('window.CARD_DATA=\"data:image/png;base64,'+b+'\";')"
```

If the new card has a different layout, update the name and strike-through coordinates (card pixel space: 887 × 1774).

## 🧩 Troubleshooting

- **No music:** check that the file name is exactly `bg_music.mp3`, and that the guest tapped the seal. The round button in the corner can start or stop it.
- **Sinhala font looks plain:** the site loads *Abhaya Libre* and *Noto Sans Sinhala* from Google Fonts, so it needs an internet connection.
- **Name not showing on the card:** press the download button once, or reload the page, so the fonts finish loading.
- **Personal link does not open the name:** make sure the whole link was copied, including `?to=…&g=…`.

## 🙏 Credits

Designed for the wedding of **Manoj & Samadhi**. With love and blessings. 💚
