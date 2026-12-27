# Patcher

### [Download Patcher](https://github.com/keterbeats/Patcher/raw/HEAD/Patcher.zip)

Unpack the ZIP where you like and start `Patcher.exe`. Windows may warn you, because the program has no paid signature: **More info**, then **Run anyway**.

Makes plugins out of plugins, for Windows. By Keter Beats, free, GPL v3.

`Patcher.exe` makes plugins out of plugins: a chain of up to six, with your settings, behind one to four knobs, with a loudness meter (LUFS, LUFS over 3 s, dynamics).

1. Drop a song into it, so that you hear what you do. Add plugins on the left, from top to bottom, and set them up in their own windows.
2. Click **Make a plugin**. Give it a name and a colour.
3. **Add a control to the knob**, then move a control in the window of a plugin: from where it should be at 0 % to where it should be at 100 %. As many controls as you like. **Add wet / dry** blends the whole chain. **Add a knob** makes another one, up to four. **Meter** chooses what the plugin shows below its knobs: loudness or gain reduction. For plugins of other makers without a snapshot the reduction is read off the sound, so it carries a ~.
4. **Save as VST3** for any 64-bit program, or **Put into Skrap or Esmera**: the plugin goes into the folder `Plugins` next to that program and is in its list at once.

The effects of Skrap go into the new plugin completely. Plugins of other makers do not: the new one starts them, so they must be installed, with their licence, on every computer it is used on. Without them it lets the sound through and says what is missing. A right-click on the face opens their windows.

## Snapshots

**Take a snapshot** makes a plugin that needs none of them. Patcher plays noise and your song through the chain at five places of the knob and then turns a model of its own (a measured filter, four bands of dynamics, a compressor, a soft clipper and a limiter) until both say the same. No code of the other plugin is read or copied. With one knob it takes some minutes. Several knobs are measured in all their combinations (two knobs: 16 places, three: 27, four: 81), because one often changes what the other does, and that can take from ten minutes to hours, depending on the computer. Then **Original** and **Snapshot** compare the two by ear, and what is chosen there is what gets saved.

- The numbers say how far the snapshot is from the original, measured on a part of the song the model was not fitted to. -30 dB is close, -20 dB can be heard.
- With one knob there is a number for 0, 25, 50, 75 and 100 % as well, so you see where it is weaker. That is mostly the loud end.
- If the original never passes a certain peak, the snapshot does not either.
- Equalizers, clippers, limiters, compressors, de-essers, saturators, multiband compressors with up to four bands and width come out well. With more bands than four it is only roughly right. Reverb, echo, chorus, pitch and everything that moves by itself does not.
- Use a full mix with loud and quiet places, at the level the plugin will get later.
- For Skrap it becomes a folder with a 64-bit and a 32-bit plugin inside, so it works in Skrap32 too.
- Some licences forbid taking a plugin apart. Read the one of your plugin before you give a snapshot to others.

**Save** keeps the chain as a `.patch`. The same name made again replaces the old plugin in all projects.

## Files

- `Patcher.zip`: the program in a folder, with a folder `Projects` for your `.patch` files. Unpack and start it. 64-bit Windows 7 or later.
- `Patcher-src.zip`: the source, shared with Skrap. `build.sh` builds all programs with MinGW-w64.

A `.patch` contains the song you worked with. Do not publish it.
