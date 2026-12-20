# Starbloom theme for Rune

A night-blue theme for the [Rune IDE](https://rune.build): burnished silver
frames, enamel tabs lit from beneath, and a painted wallpaper of a citadel
under a breaking storm, watched by a silver-haired regent.

![Rune with the Starbloom theme: a Go file in the editor, the painted citadel and regent in an empty window, and a terminal below it, all in silver-framed night-blue panes with the quick menu along the right edge](docs/preview.png)

Frames, tabs, gauges, dividers and the wallpaper are Kage shaders, drawn on the
GPU at the size of what they cover, so the silver stays sharp at any font size
and on any display. The quick menu icons and the status bar ornaments are
painted.

## Install

In the Rune console, run:

```text
pkg install github.com/ernestrc/rune-theme-starbloom
```

Rune then offers the `starbloom` color theme; press **Enter** to keep it. To
switch to it later, run `guithemecolors starbloom`, or set
`gui.default_theme: starbloom` in your own `config.yaml`.

## What it styles

- **Windows**: a silver rim with a chased leaf and a blue stone at each
  corner. The window in focus has a lighter fill, and its rim turns warm gold
  with a gleam that travels along it.
- **Tabs**: recessed steel plates. The selected tab is lit blue from beneath
  its label and gets a pale gold bevel; a pressed tab sinks. Workspace buttons
  on the bottom bar use the same plates.
- **Command prompt**: the silver frame, with a quill divider above the help
  and blue selection.
- **Floating windows and dialogs**: the silver frame under a steel title rail.
- **Scroll bars and progress bars**: a continuous glass tube.
- **Notifications**: an ink-dark writing well. While a notification's close
  timer runs, a jewel travels along its lower edge.
- **Program status inbox**: each program is an enamel card, with progress as
  a glass gauge.
- **Editor status bar**: a recessed strip between painted silver ends, a
  crown on the left and a shield on the right, with the mode in gold.
- **Rune Agent**: the same writing well around the composer, and the crowned
  status bar. A star twinkles while the agent works, and the context gauge
  goes from blue to gold to red.
- **Quick menu**: seventeen painted silver icons.

<p>
  <img src="docs/inbox.png" width="49%" alt="The program status inbox: three enamel cards, the selected one lit blue, and a glass progress gauge at 62%">
  <img src="docs/agent.png" width="49%" alt="Rune Agent: a draft message in the writing well above the crowned status bar">
</p>

![The seventeen quick menu icons: idle, under the pointer and pressed](docs/quickmenu.png)

## Wallpaper

Empty windows show three painted planes: the storm, the citadel and its
valley, and the regent. The clouds drift, light shafts move through the break
in the weather, mist rolls along the valley, the loose ends of the regent's
hair stir in the wind and a few cinders rise. One loop lasts 42 seconds, and
the wallpaper of the window in focus is a little brighter.

![The wallpaper filling the screen: clouds drifting over the citadel while the regent's hair moves, shown at four times normal speed](docs/wallpaper.webp)

## Animations

The animations are Kage shaders, so they play in the GUI. When Rune runs in a
terminal, working tabs play Rune's built-in shine instead.

### Opening a workspace

While a workspace loads, the screen freezes behind a blue-steel veil. Once it
has loaded, the wind pulls apart two layers of mist to uncover it.

![Silver mist sweeping across the editor and terminal, uncovering a new workspace with the wallpaper](docs/open-workspace.webp)

### Working tabs

A tab whose program is working, such as a terminal running a command, has
paired glints sweeping its lip in opposite directions. So does the button of
its workspace on the bottom bar.

![Glints sweeping the plate of the go test tab while its tests run](docs/working-tab.webp)

### Command prompt

The same glints travel along the top and bottom rails of the command prompt.

![The command prompt listing window commands, with glints sweeping its frame](docs/prompt.webp)

### Cursor

When the cursor jumps, such as to another part of the file, a pale blue ribbon
trails it from where it was and a few sparks scatter. Moves to the line above
or below, or a few columns along the same line, play nothing.

![The cursor jumping down and back up the file, trailing a blue ribbon and sparks](docs/cursor.webp)

### Screensaver

After 5 minutes without input, Rune plays **The Astral Tide**. A glass lens in
a gilt orrery drifts over your workspace, magnifying the code beneath it, while
the lower part of the screen turns to water that reflects everything above the
waterline. Any key or mouse movement stops it.

![The Astral Tide: a lens magnifying the editor as it drifts across the screen, reflected in the water below, shown at four times normal speed](docs/screensaver.webp)

### Turning them off

Your own `config.yaml` overrides the theme. To turn off an animation, set
`enabled: false` in its section:

```yaml
animations:
  screensaver:
    enabled: false
  cursor:
    enabled: false
```

To keep the screensaver but wait longer for it, set
`animations.screensaver.idle_timeout`, such as `15m`. To keep the wallpaper
still, set `animate: false` under both `workspace.wallpaper_shader` and
`workspace.focus_wallpaper_shader`.

## Package layout

- `config.yaml` is the package entry point. It defines the `starbloom`
  palette and wires up the HUD. Every asset path resolves through
  `$RUNE_DATADIR/lib/$RUNE_PKG_ID`, so there is no build step or download.
- `assets/` holds the Kage shaders. One shader draws every slot of a frame and
  every state of a tab or button: Rune tells it whether its window has the
  focus, and whether it is selected, under the pointer or pressed.
  - `silver.kage` draws window, prompt and floating frames; `rail.kage` the
    floating title bar; `enamel.kage` tabs, prompt buttons and inbox cards;
    `gauge.kage` scroll bars, progress bars and the inbox divider; `quill.kage`
    the prompt divider; `inkwell.kage` notifications and the Agent composer;
    and `hourglass.kage` the notification timer.
  - `vesper.kage` draws the wallpaper from `storm.png`, `citadel.png` and
    `regent.png`.
  - `vigil.kage` and `veil.kage` play when a workspace loads and opens,
    `firefly.kage` over working tabs and the command prompt, `pixie.kage` on
    cursor jumps and `astral-tide.kage` as the screensaver.
- `assets/status/` holds the status bar strip, `binding.kage`, and its painted
  crown and shields.
- `assets/quickmenu/` holds the quick menu icons, one PNG per state.
- `docs/` holds the images in this README.

## Develop

To create your own theme, fork this repo or read
[Share your theme](https://docs.rune.build/appearance/themes#share-your-theme).