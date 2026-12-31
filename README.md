# Mibro PT

**One simple app for the whole family's kids' smartwatches.**

**English** · [Português](README.pt.md)

Looking after two children's watches should not mean doing everything twice, page after page. Mibro PT is for parents with one or more Mibro Kids watches who want clear texts, fewer steps and one change that reaches every watch.

> Unofficial version, made independently and with no link to the maker of the watches. It is for personal use and is **not offered for download**. This page shows what it does.

<p>
  <img src="docs/screenshots/en/map.png" alt="Map with the cards of two children" width="195">
  <img src="docs/screenshots/en/watches.png" alt="Watches tab" width="195">
  <img src="docs/screenshots/en/week.png" alt="Timetable of the week" width="195">
  <img src="docs/screenshots/en/sport.png" alt="Sports tab" width="195">
</p>

The names, numbers and places in the pictures are made up.

## What it is for

- **See** where each child is, and talk to them, from one page.
- **Set** both watches in one go: timetable, quiet hours, contacts, zones and sound.
- **Read** every text in European Portuguese or in simple English.

## Features

- **Several watches at once.** Tick one or more at the top and save once. If a watch does not answer, the page says which one.
- **Map with quick buttons.** Call, video, write, find or silence, next to each child.
- **1 hour of silence.** One tap and the watch stops ringing. SOS and location go on.
- **The week on one page.** School, breaks and activities in one timetable. Drag a block to move it.
- **Do not disturb.** The night and the school hours, always in step with the timetable.
- **Contacts on one page.** Who it is, picture, name and number, saved on the chosen watches.
- **Zones with alerts.** The phone tells when a child arrives or leaves, and warns about places of danger.
- **Sports.** Steps, distance and energy by day, week and month.
- **Avatars.** People, houses and places, made in the app.
- **The look.** Light, dark and AMOLED themes, 11 colours and four text sizes.
- **Help inside the app.** Short steps and an animation for each topic.

<p>
  <img src="docs/screenshots/en/family.png" alt="Contact on one page" width="195">
  <img src="docs/screenshots/en/zones.png" alt="Zones on the map" width="195">
  <img src="docs/screenshots/en/dark.png" alt="Map in the dark theme" width="195">
  <img src="docs/screenshots/en/colours.png" alt="Settings with another colour" width="195">
</p>

## Manual

Step by step, with pictures: **[Manual in English](docs/manual.md)** · **[Manual em português](docs/manual.pt.md)**

## Licence

Free for personal use. No commercial use, copying or reverse engineering. See [LICENSE](LICENSE).

Mibro and the original app belong to their owners. Most of the activity icons come from [Tabler Icons](https://tabler.io/icons) (MIT licence, copyright Paweł Kuna).

---

## Technical details

- Android 12L or newer, 64-bit ARM. A separate app with its own id and certificate, next to the original one.
- The new pages are written in Java with native Android views, with no extra libraries.
- One plan for each kind of setting says what goes to each watch. A save goes on when the page is closed, and tries again only the watches that failed.
- Unit and regression tests cover the limits of the watches, the texts in both languages and the contrast of the 11 colours in all themes.
- Four pages keep the inside of the original app: watch faces, album, screen time and homework.
