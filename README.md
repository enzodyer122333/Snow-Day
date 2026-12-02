# ❄️ Snow Day

Cozy snow for your Mac desktop. Snow falls over everything and settles on the tops of your windows and desktop icons. Move a window and its snow slides off.

Snow Day is a tiny menu bar app written in a single Swift file. No dependencies, no network access.

## Features

- Snow that builds up in smooth drifts on window tops, desktop icons and along the bottom of the screen
- A snowman who builds himself, waves, throws snowballs at your windows, and melts. Click him to knock a ball off.
- A snowplow that clears the snow along the bottom of the screen
- Icicles that grow under windows you leave alone
- Move the cursor over the snow, or drag through it, to scatter it
- Intensity modes in the ❄️ menu: Still, Calm, Flurry, Normal and Blizzard
- Hides itself while an app is full screen, and rests when your Mac sleeps or is locked
- Multi-display support

## Install

You build it yourself, which takes under a minute. You need a Mac with the Xcode Command Line Tools. If you're not sure you have them, open Terminal and run `xcode-select --install`.

**Option 1: download the ZIP (no git needed)**

1. On this page, click the green **Code** button, then **Download ZIP**.
2. Double-click the ZIP in your Downloads folder to unzip it. You'll get a folder called `Snow-Day-main`.
3. Open **Terminal** (press Cmd+Space, type "Terminal", press Return) and paste:

```bash
cd ~/Downloads/Snow-Day-main && bash build.sh install
```

If you downloaded the ZIP more than once, the folder may be called something like `Snow-Day-main 2`. Delete the older copies and try again.

**Option 2: with git**

```bash
git clone https://github.com/enzodyer122333/Snow-Day.git
cd Snow-Day
bash build.sh install
```

Either way, this builds `SnowDay.app`, copies it to `~/Applications` and opens it. The first build takes a few seconds with no output. When snow starts falling and a ❄️ appears in your menu bar, it's running. You can then close Terminal.

To build without installing, run `bash build.sh` and the app will be in the `build/` folder.

The app isn't notarized by Apple, so if you copy a built copy to another Mac you'll need to right-click it and choose **Open** the first time.

## Running it

- **Start:** open **Snow Day** from `~/Applications` (Spotlight finds it too: Cmd+Space, type "Snow Day").
- **Quit:** click the ❄️ in the menu bar and choose **Quit**.
- **Start at login:** add Snow Day in System Settings → General → Login Items.
- **Update:** download the new version and run `bash build.sh install` again. It replaces the old one.

## Permissions

The first time it runs, macOS asks whether Snow Day can control **Finder**. It uses this only to read where your desktop icons are, so snow can settle on them. If you say no, everything else still works. You can change this later in System Settings → Privacy & Security → Automation.

Snow Day never connects to the internet and doesn't collect anything.

## Using it

Click the ❄️ in the menu bar to pick an intensity, send the snowplow, build a snowman, turn snowball fights or desktop-icon snow off, or pause everything.

## Tuning

A few numbers near the top of `SnowDay.swift` are easy to change:

- `24` in `Pile.cap`: how thick the snow gets on windows
- `3` in `Pile.add`: how fast it piles up
- `y: cy - s * 0.5 - 2` in `scanIcons`: how high the snow sits on desktop icons

## Notes

Tested on a MacBook Neo running macOS 27.2.1. It hasn't been tried on other Macs or versions, so expect rough edges, especially with unusual display setups.

Not affiliated with any other desktop snow app.

## License

MIT. See [LICENSE](LICENSE).
