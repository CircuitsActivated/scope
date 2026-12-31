# Playing the Mandelbrot sound on a real oscilloscope

File to play: `scope_384k.flac` (3:38, stereo, 384 kHz)

## Read first

- **Do not play this file through headphones or speakers.** About 95% of its power is above 20 kHz, where you can't hear it, but it can damage tweeters and amplifiers.
- **Connect a line output or headphone output only, never a speaker amplifier's output.** The scope's ground clips are tied to mains earth and can short out some amplifiers.
- **On a tube (CRT) scope, keep the brightness low** at the start, at the end and whenever you pause. The beam stands still for the first 3 seconds, and a bright still dot can burn the screen.

## What you need

- An oscilloscope with two inputs and an X-Y mode.
- A sound output that can run at **384 kHz**, usually an external USB audio converter (DAC). At 192 kHz the real-speed picture is only a rough blob. **With a 192 kHz output, use the slow-motion method below.**
- A cable from the sound output to two BNC plugs (for example, 3.5mm to two RCA, plus two RCA-to-BNC adapters).

## 1. Connect

| Sound output | Scope |
|---|---|
| Left (tip of a 3.5mm plug) | X input, usually channel 1 |
| Right (ring) | Y input, usually channel 2 |
| Ground (sleeve) | ground of both inputs |

If you use probes, set them to 1x.

## 2. Set up the computer (Windows)

1. Open Settings > System > Sound, select the sound output, and set its format to 384000 Hz if it is listed.
2. On the same page, turn off audio enhancements and spatial sound.
3. Use a player that can send the sound without converting it. In foobar2000: File > Preferences > Playback > Output, then choose your device's entry marked **[exclusive]**.
4. Turn off any equaliser, volume levelling or crossfade in the player.

## 3. Set up the scope

1. Switch to X-Y mode.
2. Set both channels to DC coupling, with any bandwidth limit off.
3. Set both channels to the same scale. Start at 0.5 V per division for a line output, or 0.2 V for a laptop's headphone output.
4. Centre the dot with the position knobs.
5. On a digital scope, also set the time scale to about 5 ms per division, use a record of at least 100,000 points, and set persistence to about 0.1 to 0.2 seconds.

## 4. Play

1. Start with the brightness low and the player's volume low.
2. Play the file. The music starts at 0:03 and the whole set appears.
3. Raise the volume, or change the volts per division, until the figure fills most of the screen at about 1:35 to 2:50, the steadiest loud part.
4. Check the direction at 0:05: **the long spike should point left.**
5. For quiet parts, switch both channels to a more sensitive scale: about 1:05 to 1:33 (this includes the spiral at 1:07 to 1:20) and from 3:08 to the end.

## Slow motion: a clearer picture without the music

Slowing the file down gives the sound output time to draw each point. It works with a 192 kHz output, but the picture is redrawn 8 times less often, so a digital scope is best. On a CRT scope it will flicker; a long-exposure photo works well.

Run this in PowerShell from the folder with the sound file. It needs ffmpeg. This example makes the 12-second spiral last 96 seconds:

```powershell
ffmpeg -ss 67 -t 12 -i scope_384k.flac -af "volume=0.8,asetrate=48000,aresample=192000:filter_type=cubic:filter_size=2" -c:a flac -sample_fmt s16 -frame_size 4608 slow_spiral.flac
```

- `-ss 67` is the start in seconds and `-t 12` is the length. Change them to pick another part.
- Set the sound output to 192000 Hz.
- On a digital scope, use about 40 ms per division and persistence of about 1 second.
- With a 384 kHz output, change `48000` to `96000` and `192000` to `384000`. The result is equally clear but only 4 times slower.
- Don't listen to this file either.

## If something looks wrong

| What you see | What to do |
|---|---|
| The spike points up or down at 0:05 | Swap the two cables, or swap X and Y on the scope |
| The spike points right | Turn off "invert" on the X channel |
| Only a diagonal line | The sound is being mixed to mono; check the player, the Windows mono audio setting and the cable |
| Only a short upright line or a small fuzzy blob | The sound is being converted to a lower rate; check step 2 |
| The figure is squashed | Give both channels the same volts per division |
| Flat, cut-off edges in every shot | The signal is overloading; lower the volume. Straight edges in some shots are normal, because the picture is cropped there |
| The figure slowly drifts in slow motion | The sound output blocks very low frequencies; a DC-coupled audio interface avoids this |
