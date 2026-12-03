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

## Download

1. Go to the [Releases page](https://github.com/enzodyer122333/Snow-Day/releases) and download **SnowDay.dmg**.
2. Open it and drag **Snow Day** onto the **Applications** shortcut.
3. Open **Snow Day** from Applications (or press Cmd+Space and type "Snow Day").

**The first time you open it,** macOS will say it can't verify the app. That's because Snow Day isn't notarized by Apple, which costs developers $99 a year. To open it anyway:

1. Open **System Settings → Privacy & Security**.
2. Scroll down to the message about Snow Day and click **Open Anyway**.
3. Confirm, and it will start. You only need to do this once.

You'll also see a ❄️ in your menu bar, and macOS will ask whether Snow Day can control **Finder**. Click **Allow** so snow can settle on your desktop icons. If you say no, everything else still works.

The download is built for Apple Silicon Macs. Older Intel Macs aren't covered, but you can build from source below.

## Running it

- **Start:** open **Snow Day** from Applications (Cmd+Space, type "Snow Day").
- **Quit:** click the ❄️ in the menu bar and choose **Quit**. To bring it back, open it again from Applications. If you only want a break, choose **Pause snow** instead, which keeps the ❄️ there.
- **Start at login:** add Snow Day in System Settings → General → Login Items.
- **Update:** download the newest SnowDay.dmg and drag it into Applications again, replacing the old one.

## Using it

Click the ❄️ in the menu bar to pick an intensity, send the snowplow, build a snowman, turn snowball fights or desktop-icon snow off, or pause everything.

If the motion is too much, try **Calm** or **Still**.

## Build from source

You need a Mac with the Xcode Command Line Tools. If you're not sure you have them, open Terminal and run `xcode-select --install`.

1. On this page, click the green **Code** button, then **Download ZIP**.
2. Double-click the ZIP in your Downloads folder to unzip it.
3. Open **Terminal** (Cmd+Space, type "Terminal", press Return).
4. Type `cd ` (the letters c and d, then a space) but **don't press Return yet**.
5. Drag the unzipped folder from Finder into the Terminal window. That fills in its location. Now press Return.
6. Paste this and press Return:

```bash
bash build.sh install
```

If it says it can't find `build.sh`, you're in the wrong folder. Open the unzipped folder in Finder, and if there's another folder inside it, drag that one into Terminal instead.

This builds `SnowDay.app`, copies it to `~/Applications` and opens it. The first build takes a few seconds with no output. When snow starts falling and a ❄️ appears in your menu bar, it's running. You can then close Terminal.

To build without installing, run `bash build.sh` and the app will be in the `build/` folder.

**To make your own .dmg:** run `bash make-dmg.sh` the same way. It builds the app and creates `SnowDay.dmg` in the same folder.

## Permissions and privacy

Snow Day asks to control **Finder** for one reason: to read where your desktop icons are, so snow can settle on them. You can change this later in System Settings → Privacy & Security → Automation.

It never connects to the internet and doesn't collect anything.

## Tuning

A few numbers near the top of `SnowDay.swift` are easy to change:

- `24` in `Pile.cap`: how thick the snow gets on windows
- `3` in `Pile.add`: how fast it piles up
- `y: cy - s * 0.5 - 2` in `scanIcons`: how high the snow sits on desktop icons

## Notes

Tested on macOS 12.1 and macOS 27.2.1 (MacBook Neo). It uses only long-standing macOS features, so it should work on versions in between, but those haven't been tried. Expect rough edges, especially with unusual display setups. Bug reports are welcome.

Not affiliated with any other desktop snow app.

## License

MIT. See [LICENSE](LICENSE).
