# Easy Master

A master with one knob. A VST3 plugin for 64-bit Windows, by Keter Beats, free.

### [Download Easy Master](https://github.com/keterbeats/Easy-Master/raw/HEAD/Easy%20Master.vst3)

## Where to put it

- **Skrap and Esmera:** into the folder `Plugins` next to the program. It is in the list at once, without a scan.
- **Other programs:** into `C:\Program Files\Common Files\VST3`, then let the program look for new plugins.

It needs no other plugin.

## How to use it

1. Put it last on the master.
2. Turn **THE KNOB** until the song is loud enough. The bass goes down a little while the loudness goes up, so that the kick and the 808 leave room for the rest.
3. Read the numbers below the knob at the loudest place of the song.

| Number | What it says |
|---|---|
| LUFS | Loudness since the last reset |
| LUFS, 3 s | Loudness of the last three seconds |
| Dynamics, LU | How far loud and quiet places are apart |

A click on the numbers starts the measuring again. A right-click on the plugin opens a menu with **Bypass**.

It can go very loud, around -6 LUFS, and distortion is part of that sound. If the bass starts to crackle, turn back. For streaming, put a limiter with a ceiling of -1 dB after it.

It works about 40 milliseconds behind. Programs make up for that by themselves, but take it off the master while you record.

## How it was made

With [Patcher](https://github.com/keterbeats/Patcher). It is a snapshot of my own mastering setup: Patcher measured what the setup does to the sound and rebuilt that with its own maths. It contains no code of other plugins. The source is `Patcher-src.zip` in the repository of Patcher.

License: GPL v3. VST is a trademark of Steinberg Media Technologies GmbH.
