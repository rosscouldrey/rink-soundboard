# 🏒 Rink Soundboard

**A free, one-tap soundboard for minor hockey games.** Play your team's intro, a goal song, whistle-break snippets and arena sounds from your iPhone or iPad. It's built for the parent running music from the stands.

No app store, no account, no ads, no tracking. Once your songs are loaded it works with **no signal**, which is useful in rinks with bad reception.

<p align="center">
  <img src="screenshots/01-board-iphone.png" width="260" alt="Soundboard on iPhone">
  &nbsp;
  <img src="screenshots/02-board-ipad.png" width="520" alt="Soundboard on iPad, landscape">
</p>

---

## ✨ Features

- **🚨 Big GOAL button:** horn, then your goal song, starting right at the chorus.
- **🎵 Song only · no horn:** the goal song without the horn, for when it's already 9–1.
- **🎬 INTRO and 🎶 Team Song:** your walk-out song and your team's own song.
- **🏒 Multiple teams:** each team has its own Intro, Goal and Team Song. Whistle songs and sounds are shared.
- **⏱️ Snippets:** set a start time and a maximum length per song, so every tap goes straight to the hook.
- **🔀 Random** button in every group, **+15s** when a break runs long, and **STOP** fades out smoothly.
- **📯 Built-in sounds:** goal horn, air horn, organ "Charge!", crowd cheer, buzzer and more. Swap any of them for a real recording.
- **⭐ Tonight row:** pin your picks for this game to the top.
- **🎨 Colour legend, 🎤 vocals marker, groups that fold up, compact mode:** stays tidy with 200+ songs.
- **📱 iPhone and iPad:** one layout that adjusts itself. Sideways on an iPad, GOAL stays pinned on the left.
- **💾 Backup and share:** save your whole setup to a small file, restore it on another device, or give it to another parent.
- **❓ Built-in help** explains the layout and suggested snippet lengths.

---

## 🚀 Use it

### Option A: use someone's hosted copy (easiest)
If your association or a teammate already hosts it, open their link in **Safari** and skip to [Install on iPhone / iPad](#-install-on-iphone--ipad).

### Option B: host your own copy free on GitHub Pages (about 5 minutes)
1. Click **Fork** at the top of this page. Or click **Use this template**, or download the files and create a new repository.
2. In your copy, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, **Branch** to `main`, and the folder to `/ (root)`. Then click **Save**.
4. After a minute your link appears at the top of that page, for example `https://yourname.github.io/rink-soundboard/`.

### Option C: host your own copy free on Netlify

**C1. Drag and drop (no GitHub needed, about 2 minutes)**
1. Download this repository: **Code → Download ZIP**, then unzip it.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and sign up or log in (free).
3. Drag the unzipped folder (the one containing `index.html`) onto the page.
4. You get a link like `https://random-name-123.netlify.app`. To choose a friendlier name, go to **Site configuration → Change site name**.

> **Updating a drag-and-drop site:** open your site in Netlify, go to the **Deploys** tab, and drag the new folder onto the drop area there. **Don't** use app.netlify.com/drop again. That creates a *new* site with a new address, and the app would open empty on everyone's phones.

**C2. Connected to GitHub (updates go live automatically)**
1. Fork this repository (or create your own copy).
2. In Netlify: **Add new project → Import an existing project → GitHub**, and pick your repository.
3. Leave **Build command** empty and set **Publish directory** to `/` (or leave it blank). Then deploy.
4. From then on, every change you commit on GitHub goes live within a minute or so.

> Any static HTTPS host works too, such as Cloudflare Pages or Azure Static Web Apps. It's just a few files; nothing runs on a server.

### Which should I pick?

| | GitHub Pages | Netlify drag-and-drop | Netlify + GitHub |
|---|---|---|---|
| Needs a GitHub account | Yes | No | Yes |
| Setup time | ~5 min | ~2 min | ~5 min |
| Updating | Upload files on GitHub | Drag folder onto **Deploys** | Automatic on commit |
| Example address | `yourname.github.io/rink-soundboard` | `your-name.netlify.app` | `your-name.netlify.app` |

> **Pick one address and stick with it.** Songs are saved per web address, so moving hosts means restoring with your setup file and **Re-link song files**.

---

## 📲 Install on iPhone / iPad

<p align="center"><img src="screenshots/03-add-to-home-screen.png" width="260" alt="Safari Share menu with Add to Home Screen"></p>

1. Open the link in **Safari**. It must be Safari for Add to Home Screen to work on iOS.
2. Tap **Share** (the square with the arrow), then **Add to Home Screen**, then **Add**.
3. **Always open it from the Home Screen icon.** That's where your songs are saved.

> ⚠️ **Don't delete the Home Screen icon.** On iOS, removing it also erases the songs stored in the app. To update, just swipe the app closed and reopen it.

---

## 🎛️ First-time setup

<p align="center">
  <img src="screenshots/04-edit-mode.png" width="360" alt="Edit mode">
  &nbsp;
  <img src="screenshots/05-button-editor.png" width="360" alt="Editing a button: start time, length, colour">
</p>

1. Tap **⚙️ Settings**, then rename **My Team** to your team's name. Add more teams there if you need them.
2. Tap **Edit**, then:
   - **INTRO**, **GOAL** and **🎶 Team Song**: choose a song file for each.
   - **Add song files** in any group: pick several songs at once.
   - Tap any button to set its name, emoji, group, colour, 🎤 and ⭐, plus its **start time** and **play for** length. Use **▶ Test** to find the hook.
   - Tap a built-in sound to swap it for a real recording. [Pixabay](https://pixabay.com/sound-effects/) has free, royalty-free horns, organs and crowd sounds.
3. Tap **Done**, then **⚙️ Settings → 💾 Save setup file**, and save it to Files or OneDrive.

Song files can be MP3, M4A, AAC or WAV. Put them in the Files app first, from iCloud Drive, OneDrive, AirDrop or Downloads.

---

## 🗂️ How to organize

<p align="center">
  <img src="screenshots/06-legend-tonight.png" width="360" alt="Colour legend, Tonight row and folded groups">
  &nbsp;
  <img src="screenshots/07-help.png" width="360" alt="Built-in help with suggested snippet lengths">
</p>

**Groups say *when* you play something. Colours say *how loud* it feels.**

| Group | Play it when… | Suggested "Play for" |
|---|---|---|
| ⚡ Quick Whistle | Icing, offside, puck out of play | 30s |
| ⏱️ Long Break | Timeout, injury, goalie fix | 45–60s |
| 🔥 Pump-Up | Power play, tied game, last minute | 20s |
| 🚫 Penalty Box | The other team takes a penalty | 10–15s |
| 🧊 Between Periods | Warm-up, intermission, ice flood | 0 (whole song) |
| 🏆 Win | Final buzzer | 0 (whole song) |
| 🚨 GOAL song | Your team scores (start at the chorus) | 15–20s |
| 🎬 INTRO | Team takes the ice | 30–60s |
| 🎶 Team Song | Warm-up, intermission, after a win | 0 (whole song) |

Default colours: 🔴 High energy · 🟡 Clap-along / chant · 🔵 Groove · 🟢 Instrumental · 🟠 Fun / novelty · 🟣 Organ & crowd · 🩵 Sound effects · ⚫ Not sorted yet. Rename them in **Settings → Layout & colours**.

> **"Play for" is a maximum, not a target.** Set it a little long and tap **STOP** when the puck drops. If the break runs long, tap **+15s**.

---

## 🥅 Game-day checklist

- [ ] Phone or iPad charged, or plugged in
- [ ] Bluetooth speaker connected; test **GOAL** before warm-up
- [ ] **Do Not Disturb** on, so texts don't ding over the speaker
- [ ] Tap **☀️** to keep the screen on, or set Auto-Lock to Never
- [ ] Pick the right team in the menu at the top
- [ ] ⭐ your picks for tonight
- [ ] **Keep it kid-friendly:** clean lyrics, and set start times to clean parts

---

## 💾 Backup, new devices and sharing

<p align="center"><img src="screenshots/08-backup.png" width="360" alt="Settings: storage and backup and restore"></p>

Songs are stored **on each device** and never uploaded anywhere. The setup file holds your layout (buttons, groups, teams, start times, lengths, colours), not the music itself.

- **Back up:** ⚙️ Settings → **Save setup file**. Do it again after big changes.
- **Move to a new device, or share with another parent:** install the app, tap **Load setup file**, then **Re-link song files** and select the same songs. Buttons match songs by file name.
- **Tip:** keep all your songs in one folder and **don't rename them**.

---

## 🔄 Updating

- **Your own copy:** pull the latest changes, or replace the files in your repository. Then bump `CACHE` in `sw.js`, for example `rink-soundboard-v1.1`.
- **On each device:** swipe the app closed and reopen it. Your songs and settings stay.
- **Netlify drag-and-drop:** drag the new folder onto your site's **Deploys** tab, never onto app.netlify.com/drop again.
- **Moving to a new web address** (for example from Netlify to GitHub Pages) starts with an empty app. Restore it with your setup file plus Re-link.

---

## ❓ FAQ

**Is it a real App Store app?**
No. It's a web app you add to your Home Screen. It opens full-screen like a normal app and works offline, without the App Store.

**How many songs can it hold?**
Plenty. About 200 songs is only about 1–1.5 GB, and iOS lets the app use a large share of free space. **Settings → Storage** shows what you're using, and the app asks iOS to protect your songs from being cleared.

**Can it play from Spotify or Apple Music?**
Not at the moment. Streaming apps don't allow precise start times, reliable output to your device, or offline play, all of which matter at the rink. Use song files you own.

**Does it work on Android or a laptop?**
It's designed for iPhone and iPad, but it runs in any modern browser. On Android, use Chrome, then the menu → **Install app**.

**Is my data collected?**
No. There's no server, no login and no analytics. Everything stays on your device.

---

## 🎵 About music and copyright

This app **doesn't include any commercial music.** You add your own song files. Playing recorded music in public venues can need a licence (in Canada, SOCAN and Re:Sound; elsewhere, your local rights body). Many arenas and associations already hold one, so check with your rink or association if you're not sure. The built-in sound effects are generated by the app itself.

---

## 🛠️ For tinkerers

- One self-contained `index.html` (HTML, CSS and vanilla JS) with no build step and no dependencies.
- Songs are stored in **IndexedDB**; audio uses the **Web Audio API**.
- `sw.js` caches the app for offline use. It loads the page from the network first, so updates show up.
- `manifest.json` and the icons make it installable.
- Pull requests are welcome: new built-in sounds, translations, accessibility improvements.

---

## 📄 License

[MIT](LICENSE): free to use, change and share.

*Made by a hockey parent, for hockey parents. 🏒*
