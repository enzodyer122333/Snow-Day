# ❄️ Snow Day

Cozy snow for your Mac desktop. Snow falls over everything and settles on the tops of your windows, desktop icons, and Dock. Move a window and its snow slides off.

Snow Day is a tiny menu bar app written in a single Swift file. No dependencies, no network access.

## Features

- Snow that builds up in smooth drifts on window tops, desktop icons, and along the Dock
- Adaptive Dock snow with an interactive setup overlay (**Auto**, **Custom**, or **Full Width**)
- MacBook notch support so snow and scenes respect each display's notch and menu bar area
- A snowman who builds himself, waves, throws snowballs at your windows, and melts. Click him to knock a ball off.
- A snowplow that clears the snow (and leftover treats) along the bottom of the screen
- Three fluffy pets that stroll along your window tops and Dock, leave paw prints, sit, groom, and shake off snow:
  - A **fluffy white cat** that climbs up and down the sides of windows
  - A **golden retriever** with soft, puppy-like fluff
  - A **toy poodle** with warm apricot-brown fur and a pom-pom tail
- Pets hop between windows that are close together, ride along when you move a window, and leap high over the snowplow (or onto a nearby window) when it rolls by
- A **treat bowl** — drag and drop bone or fish treats onto the Dock for the pets to eat, complete with crumbs and floating hearts
- Icicles that grow under windows you leave alone
- Move the cursor over the snow, or drag through it, to scatter it
- Intensity modes in the ❄️ menu: Still, Calm, Flurry, Normal, and Blizzard
- Hides itself while an app is full screen, and rests when your Mac sleeps or is locked
- Multi-display support

## Download

1. Go to the [Releases page](../../releases) and download **SnowDay.dmg**.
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

Click the ❄️ in the menu bar to:

- Pick a snow intensity (**Still**, **Calm**, **Flurry**, **Normal**, or **Blizzard**)
- **Send the snowplow** or **Build a snowman**
- Toggle **Snowball fights** or **Snow on desktop icons**
- Toggle the **Cat**, **Golden retriever**, **Toy poodle**, or **Treat bowl**
- Open **Set up Dock snow...** to choose **Auto**, drag a **Custom** Dock snow width, or switch to **Full Width**
- **Pause snow** or **Quit**

If the motion is too much, try **Calm** or **Still**. If a pet or the treat bowl is in the way, switch it off in the same menu.

To feed the pets, grab a treat from the bowl along the Dock and drop it anywhere on the Dock snow — the pets will trot over to eat it. With more than one display, each screen gets its own pets. When the snowplow passes, they jump high out of the way or hop up onto a nearby window.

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
