---
title: 'Shortstack: moving windows with keyboard shortcuts'
description: 'Two small macOS apps, written in Swift, for opening apps and arranging windows. Why there are two, and a bug that left cascaded windows too tall for the screen.'
date: 2026-12-19T12:00:00Z
tags: ['shortstack', 'swift', 'macos']
---

[Shortstack](https://github.com/jaimebuildsthings/shortstack) is a new project: keyboard shortcuts and window management for macOS, in about 600 lines of Swift. There's no app to download. The install script compiles it on your Mac with Apple's own tools.

I made it to simplify how I tile windows and the keyboard shortcuts I use for it. I'm also wary of giving third-party apps full access to my system, which is what a window manager asks for.

## What it does

The shortcuts are in a text file, one per line. `^` is control and `~` is option:

```
^~s | com.apple.Safari
^~c | cascade
^~1 | window 1
^~return | fill
^~left | display left
^~m | menu Zoom
```

From the top, those lines:

- Open Safari, or switch to it.
- Cascade the windows of each display: stack them with each one a little lower and to the right, as large as the display allows.
- Bring the first window of the cascade to the front.
- Make the window in use fill its display, or put it back.
- Move the window to the display on the left.
- Give the Zoom menu item a key, in every app that has one. An open app picks it up the next time it starts.

`com.apple.Safari` is the app's bundle identifier. To find another app's, run `osascript -e 'id of app "Safari"'` with that app's name.

<figure>
  <img src="/images/log/shortstack-first-version/cascade.webp" alt="Five windows cascaded on one display, each a little lower and to the right, with Safari in front" width="1800" height="1135" />
  <figcaption>Five windows after a cascade.</figcaption>
</figure>

## Why it's two apps

Moving another app's windows needs a permission that covers a lot more than moving windows. On macOS 27.3 you can approve control of the whole Mac, or add apps one at a time. I wanted that permission to go to as little code as possible, so there are two apps:

- **Shortstack Daemon** runs in the background and listens for the keys. It needs no permission, because macOS only tells it about the keys it registered.
- **Shortstack** has the permission. It starts when a shortcut moves a window or brings one to the front, runs for a moment and quits.

Neither one uses the network, and Shortstack never reads window titles or contents.

<figure>
  <img src="/images/log/shortstack-first-version/app-access.webp" alt="A macOS panel listing the apps Shortstack accessed: Rex, Safari, Zed and System Settings, each with a time" width="370" height="218" />
  <figcaption>macOS shows which apps Shortstack accessed, and when.</figcaption>
</figure>

The approval belongs to the exact build, so after a rebuild you have to remove the old entry in System Settings and add the app again. The install script only rebuilds an app when its source or icon has changed.

## Windows that were too tall

In the first version, cascaded windows came out taller than they needed to be and extended past the bottom of the screen. The code moved each window and then resized it, and an app can fit the new size to where the window was before the move.

The fix is to set the size, then the position, then the size again. The log now also says when a window didn't end up where it was asked to go.

## Installing it

You need the Command Line Tools (`xcode-select --install`) and Homebrew:

```sh
brew tap jaimebuildsthings/shortstack
brew trust jaimebuildsthings/shortstack
brew install shortstack
shortstack apply
```

Homebrew needs `brew trust` before it loads a formula from outside its own taps. It only fetches the source and adds the `shortstack` command, and `shortstack apply` then builds the apps, starts them and applies the shortcuts.

The first run creates `~/.config/shortstack/shortcuts` from an example. Edit it, and run `shortstack apply` again after every change.

To skip Homebrew, clone the repo and run `./install` instead.

The first time you cascade, an alert offers to open System Settings. Add Shortstack with the + button under Privacy & Security > System & App Protection Override. Before macOS 27.3 this permission was called Accessibility.

## Limits

- I've only tested it on macOS 27.3.
- Letters and digits go by their position on a US keyboard.
- Minimized windows, full-screen windows and dialogs are left as they are.
- If another app registered a key first, Shortstack can't take it. The log says so.

The two permission choices and the rest of the actions are in the [README](https://github.com/jaimebuildsthings/shortstack#readme).
