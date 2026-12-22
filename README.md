# VaenylaeBard

A World of Warcraft addon for roleplayers who want to play the bard. You write a song as a list of lines, each with its own chat channel, emote and delay, and the addon performs it for you while you watch.

Built for WoW 3.3.5a (WotLK) private servers and tested on Faebright WoW.

## Features

- Write any number of named songs, each with as many lines as you like.
- Send each line as SAY, YELL or EMOTE, with an optional emote. The emote can be a built-in one like `/bow` or your own `/emote` text.
- Give each line its own delay. Lines are always at least 1.5 seconds apart, so the server's spam filter doesn't cut you off.
- Play a song on a timer, or step through it line by line when you need to react to other players.
- Pause and resume a timed performance without losing your place.
- The window shows the current and next line while you perform.
- Songs are saved between sessions.

## Installation

1. Download the repository as a ZIP, or clone it.
2. Rename the folder to `VaenylaeBard`. WoW only loads an addon whose folder name matches its `.toc` file, and the download is called `VaenylaeBallads`.
3. Move it into your addons folder:
   ```
   World of Warcraft/Interface/AddOns/VaenylaeBard/
   ```
4. Start the game and enable VaenylaeBard in the AddOns list on the character select screen.

### Turtle WoW

The addon started on Turtle WoW (1.12.1) and was ported to 3.3.5a in May 2026. The current version does not run on Turtle WoW. For the last Turtle WoW version, download commit [`def7cec`](https://github.com/CultOfTheDeadCrow/VaenylaeBallads/tree/def7cec).

## Writing a song

1. Open the song manager with `/vbard`.
2. Click Add Song and name it.
3. Select the song and add lines in the line editor. For each line, set:
   - the text that goes to chat
   - the channel: SAY, YELL or EMOTE
   - an optional emote, and whether it's built in or your own `/emote` text
   - the delay in seconds before the line plays (1.5 at least)

## Commands

| Command | What it does |
|---|---|
| `/vbard` or `/vaenylaebard` | Open or close the song manager |
| `/vbard play` | Play the selected song on its timer |
| `/vbard play manual` | Play the selected song one line at a time |
| `/vbard next` | Send the next line (manual mode) |
| `/vbard stop` | Stop the performance |
| `/vbard debug` | Turn debug messages on or off |

## Files

```
VaenylaeBard/
├── VaenylaeBard.lua   # all addon code and UI
└── VaenylaeBard.toc   # addon manifest (Interface 30300)
```

## License

GPL-3.0. See [LICENSE](LICENSE).
