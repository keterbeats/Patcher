# Patcher

### [Download Patcher](https://github.com/keterbeats/Patcher/raw/HEAD/Patcher.zip)

Unpack the ZIP where you like and start `Patcher.exe`. Windows may warn you, because the program has no paid signature: **More info**, then **Run anyway**. If no shortcut on the desktop leads to it, Patcher makes one when it starts.

Makes plugins out of plugins, for Windows. By Keter Beats, free, GPL v3.

`Patcher.exe` makes plugins out of plugins: a chain of up to six, with your settings, behind knobs of your own. Any picture can become its face, with moving knobs, faders, buttons, drop-down menus and meters.

1. Drop a song into it, so that you hear what you do. Add plugins on the left, from top to bottom, and set them up in their own windows.
2. Click **Make a plugin**. Give it a name and a colour.
3. **Add a control to the knob**, then move a control in the window of a plugin: from where it should be at 0 % to where it should be at 100 %. As many controls as you like. **Add a gain or wet / dry** hangs something on it that belongs to the whole chain: **Input gain** comes before the first effect, **Output gain** after the last one, both from -24 to +24 dB with 0 in the middle, and **Wet / dry** blends. The input gain is heard in the dry sound too. **Add a knob** makes another one, up to 32.
4. If you like, **Make the face from a picture** (see below).
5. **Save as VST3**. If there is a snapshot, the snapshot is what gets saved. Saved into the folder `Plugins` next to Skrap, Esmera or Krumb, it is in their list at once.

The built-in effects go into the new plugin completely. Plugins of other makers do not: the new one starts them, so they must be installed, with their licence, on every computer it is used on. Without them it lets the sound through and says what is missing. A right-click on the face opens their windows.

## The built-in effects

Fifteen effects need no plugin of anybody else, the ones of Skrap and Esmera: **Compressor**, **Limiter**, **De-esser**, **Parametric EQ**, **LUFS Meter**, **Gate / Expander**, **Reverb**, **Delay**, **Stereo Widener**, **Denoiser**, **Channel EQ**, **Low / High Cut**, **Live Tuner**, **Space** and **Stereo FX**. A plugin made only of them runs on any computer, sounds exactly like the chain and needs no snapshot. Delay and Space follow the tempo of the DAW. The Recorder of Esmera and the sidechain inputs are not here.

## First the layout, then the picture

You can arrange the controls before there is a picture, and have the picture made to fit.

1. On the page of the picture, click **Start with an empty panel**, then **Add controls**. They are laid out on it as plain knobs and buttons.
2. Type the size of the window at the bottom left, width and height. Pull everything where it belongs, make it a knob, a fader, a button or a menu, and add meters.
3. **Starts at** sets where a control stands when the plugin is opened. The pointers are drawn there.
4. **Save prompt** writes an `.md` file with everything a painter or a picture generator has to know: the size of the window, the place and size of every knob, fader, button, menu and name, the angle of each pointer, the numbers of the scales, and the plates, lamps and words of the meters. Next to it lie the layouts as PNG. Write the style you want into the first lines and hand everything over.
5. With meters the prompt asks for two pictures: the panel, and the frames with the glass. Ask for the second one in the same chat, with the first one attached.
6. **Load its picture** puts the panel under the layout, **+ Frames, glass** puts the other one on top. A generator is rarely exact, so look at the frames before you save.

The plain panel works as it is, too. **Save prompt** is also there when you already have a picture.

## A picture as the face

1. **Load a picture**, or drop one into the window: PNG or JPG, straight from the front. Painted, generated, or a photo of a sketch.
2. **Add controls** lists every control in the chain. Click the ones that should come out, or move one in the window of its plugin and the list jumps to it. Up to 32. **Input gain** is the first in the list, **Output gain** the last.
3. **Add an element**, say whether it is a **Knob**, a **Fader**, a **Button** or a **Menu** and which control it moves, then pull its frame over the drawing. The corners change its size, the arrow keys move it by a hair, Delete removes it.
   - Knob: turn the orange dot to where the drawn pointer looks.
   - Fader: blue is the whole way, orange is the cap that is dragged. What lies under the cap is filled in from the slot beside it.
   - Button: a click switches it on and it becomes brighter. A control with several positions goes to the next one.
   - Menu: a click opens a list, as for the key and the scale of a tuner. Patcher writes the chosen value and a small arrow into the field. If the picture already has a word there, switch to **Hides what is painted there**. Controls with 3 to 60 positions become menus by themselves.
4. Meters are elements too: **LUFS** (loudness), **Gain red.** (gain reduction) and **Level** (peak level in dB). Add as many as you like.
   - Patcher draws only what moves and what is read: needle, marks, numbers, lit lamps, bars. The dial plate and its words come from the picture.
   - **and it listens to**: gain reduction comes from the whole chain or from one plugin in it, as in a channel strip. A level meter can listen to the input, the output, or behind any plugin.
   - **and it looks like**: plain, needle and round with dark or light ink, lamps, LED bar, digits. Dark ink is for a bright plate.
   - For plugins of other makers without a snapshot the reduction is read off the sound, so it carries a ~.
5. **Try it** shows how it will work. **Window** sets the size of the plugin: pull the slider, or type the width or the height. A picture keeps its shape, so one side takes the other along. On an empty panel both are free.

To see more, turn the mouse wheel over the picture: it zooms in up to 16 times. Pull an empty place to move the picture, **Fit** shows all of it again. Hold **Alt** and everything goes ten times finer: pulling a frame or a corner, and the arrow keys. Alt and the wheel make the chosen element larger or smaller by half a percent.

### Several at once

Hold **Shift** and click the elements one after another, or hold **Shift** and pull an area over them: whatever it touches is chosen. The area may begin on an element too. The first one, in orange, is the model.

- **Align** sees by itself whether they stand in a row, in a column or in both, puts them on one line and gives them the size of the first one. Knobs take the size from a knob, faders from a fader.
- **Equal gaps** spreads them evenly between the two outer ones.
- Pull one and all of them move. The arrow keys, Alt and the wheel, and Delete work on all of them too.
- **Put them back** undoes the last Align or Equal gaps.

### Frames and glass

A second picture can lie on top of the needles, like the frame and the glass of a real meter: panel, needle, glass. Click **+ Frames, glass**, or drop it into the window. Its background is removed by itself:

- A PNG with real transparency is taken as it is.
- One bright colour, best pure green `#00FF00`, is taken out. Pale streaks on the green become half transparent glass. So nothing in the frames may be green.
- Plain white, grey or black, and a painted chequered pattern, work for frames, but not for glass.

It covers the whole panel. If it is a little off, click **Frames, glass** and pull it or its corners, with Alt ten times finer. **Whole panel** puts it back.

## The microphone

**Hear me** sends the microphone through the chain, live, without recording. A song plays beside it, untouched. While a snapshot is taken the microphone waits. Use headphones.

## Snapshots

**Take a snapshot** makes a plugin that needs none of the others. No code of the other plugin is read or copied. Patcher asks what the plugin does, and rebuilds it with its own maths:

- **Tone and loudness**: EQ, compressor, limiter, saturator. Patcher plays noise and your song through it and then turns a model of its own (a measured filter, four bands of dynamics, a compressor, a soft clipper and a limiter) until both say the same.
- **Space and movement**: reverb, delay, stereo, chorus, panner. A click goes through and the answer is kept, up to 12 seconds, less with several controls. A chorus or a panner is kept as a loop of its movement. Random movement, and movement inside a long reverb, stands still. A control for a delay time does not glide, the echoes fade over.
- **Pitch**: Auto-Tune and the like. Patcher sings notes into it, finds out which ones it lets stand, how fast it pulls and what it does to vibrato, and sets its own corrector to match.

There are two ways to take one:

- **Every plugin by itself, up to 32 controls each.** Each plugin in the chain is measured alone, and Patcher finds out which of the three kinds it is. It looks which controls change what others do (the frequency, gain and Q of one band, for example), measures those together and the rest apart. So 20 controls do not take a million places. The chain may mix kinds: a tuner, a compressor and a reverb are three snapshots in one plugin. Your controls stay where they were.
- **The whole chain at once, as one thing.** For at most four knobs, and one kind for the whole chain. All combinations are measured. Afterwards the knobs stand at 0 %: turn them to where the plugin should start.

How long it takes: equalizers, reverbs and delays take seconds to a minute. A compressor or anything else that reacts to loudness takes minutes. A test strip with 21 controls (five EQ bands, low cut, compressor, output) took 18 minutes on two slow cores. A tuner takes some minutes.

You go on hearing the original; **Original** and **Snapshot** compare the two by ear. **Save as VST3** always writes the snapshot, and the X beside them throws it away.

- The numbers say how far the snapshot is from the original, measured on a part of the song the model was not fitted to. -30 dB is close, -20 dB can be heard.
- With one knob there is a number for 0, 25, 50, 75 and 100 % as well, so you see where it is weaker. That is mostly the loud end. With many controls the number comes from settings far from yours, with every control turned at once. Near your own setting it is much closer.
- If the original never passes a certain peak, the snapshot does not either.
- Equalizers, clippers, limiters, compressors, de-essers, saturators, multiband compressors with up to four bands and width come out well. With more bands than four it is only roughly right.
- Use a full mix with loud and quiet places, at the level the plugin will get later.
- In the save window, **VST3, 64-bit and 32-bit** writes a folder with both plugins inside, so a snapshot works in 32-bit programs like Skrap32 too.
- Some licences forbid taking a plugin apart. Read the one of your plugin before you give a snapshot to others.

**Save** keeps the chain as a `.patch`. The same name made again replaces the old plugin in all projects.

## Files

- `Patcher.zip`: the program in a folder, with a folder `Projects` for your `.patch` files. Unpack and start it. 64-bit Windows 7 or later.
- `Patcher-src.zip`: the source, shared with Skrap. `build.sh` builds all programs with MinGW-w64.

A `.patch` contains the song you worked with. Do not publish it.
