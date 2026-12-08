# HA Controls

A collection of custom Lovelace cards for Home Assistant, shipped as a single
JavaScript bundle.

| Card | Type |
| --- | --- |
| [Light Slider Card](#light-slider-card) | `custom:ha-controls-light-slider-card` |
| [Grouped Lights Card](#grouped-lights-card) | `custom:ha-controls-grouped-lights-card` |
| [Super Layout Card](#super-layout-card) | `custom:super-layout-card` and friends |

## Installation

### HACS (recommended)

1. HACS → ⋮ → **Custom repositories** → add `https://github.com/Clausjuul/ha-controls`
   with category **Dashboard**.
2. Install **HA Controls** and reload the browser.

### Manual

1. Download `ha-controls.js` from the latest
   [release](https://github.com/Clausjuul/ha-controls/releases) into `config/www/`.
2. Settings → Dashboards → ⋮ → **Resources** → add `/local/ha-controls.js` as a
   *JavaScript module*.

## Light Slider Card

A compact, horizontal brightness slider for one or more lights.

Brightness bars (in this card and the Grouped Lights Card) move relative to
where you start dragging, so the value doesn't jump to your finger, and a tap
on a bar turns it on/off. Once a drag has gone sideways the page can't scroll
until you let go; a swipe that starts up or down scrolls as usual.

- **One light:** icon (tap to toggle) and name, with the buttons on the same
  line and a full-width brightness slider below that shows the percentage.
- **Several lights:** one shared slider sets all lights at once (it shows the
  average brightness of the lights that are on). Tap the name or chevron to
  show a row per light, each with its own slider and buttons.
- **Color button** opens a popup with two tabs: **White** (five white tones and
  a color temperature slider) and **Color** (ten preset colors that follow the
  chosen saturation, a color wheel for any color and a saturation slider). It
  opens on the tab matching the light's current mode. On the shared row it changes every light that supports it.
- **Scenes button** opens a popup with the scenes that include the light(s).
  The most recently activated scene is highlighted. Choose scenes yourself with
  `scenes` if you prefer.
- Buttons only appear when there is something to show.
- Visual editor in the dashboard UI. English and Danish.

### Single and room

- **`mode: single`** (default): all the lights you choose share one slider
  (or it's just one light). Expand to see each light.
- **`mode: room`**: a room with several sliders. Each item under `items` is one
  slider for one light, or for several lights that can be expanded. With a
  `name`, the room gets a heading with a button that turns everything on/off.

```yaml
type: custom:ha-controls-light-slider-card
mode: room
name: Living room
items:
  - name: Ceiling
    icon: mdi:ceiling-light
    entities:
      - light.ceiling_1
      - light.ceiling_2
  - entity: light.floor_lamp
    name: Floor lamp
  - name: Spots
    entities: [light.spot_1, light.spot_2, light.spot_3]
    scenes: [scene.movie_night]
```

Scene names leave out the card's `name` (the room), so "Office cozy" in a
card named "Office" shows as "Cozy".

Each item supports `entity`/`entities`, `main_entity`, `name`, `icon`,
`show_icon`, `group_action`, `scenes` and `expanded`. The options below apply to every item in the room.

### On/off entities

Besides lights you can add `switch` and `input_boolean` entities (e.g. a lamp
on a smart plug). They, and lights that can only turn on/off, get a wide on/off
button instead of a slider. To show a dimmable light as on/off only, list it
under `toggle_only` (on the card or on a room item):

```yaml
entities:
  - light.ceiling
  - switch.floor_lamp_plug
toggle_only:
  - light.ceiling
```

### Compact

Set `compact: true` (single or room) for one line per light: icon, name, a thin
slider with a round knob and the percentage, then a button for color and scenes
(only when the light has them) and an on/off switch. In a room, the heading
shows the room's icon (tap to turn everything on/off), its name, the average
brightness and how many lights are on. Use `icon` to choose the room icon.

Each light can have its own `name` and hide its icon with `show_icon: false`.
The order of the lights is the order in `entities` (in the editor: the arrows).

```yaml
entities:
  - entity: light.ceiling
    name: Ceiling
  - entity: light.led_strip
    show_icon: false
```

### Main light

By default the top slider controls all its lights together (showing their
average). Set `main_entity` to let it control one light instead, e.g. a
Home Assistant light group, while `entities` are listed when you expand it:

```yaml
type: custom:ha-controls-light-slider-card
main_entity: light.ceiling_group
entities:
  - light.ceiling_1
  - light.ceiling_2
```

Works the same for each item in a room.

Set `group_action: more-info` to open Home Assistant's own dialog for the main
light (the big slider with the group's lights) instead of expanding it in the
card. In a room, set it per item; a card-level value is the default for all
items. Groups without a `main_entity` still expand.

### Effects

Lights with their own effects (for example Govee scenes through Govee2MQTT, or
WLED effects) get an **Effects** tab next to the scenes, with a search field
when the list is long. The active effect is highlighted. This works in both
cards.

Lights whose integration adds **select** entities (for example the Govee
integration's DIY scenes, snapshots and music mode) get a tab for each one in
the same popup. They're found on the light's device; select lists that only
repeat the light's effects are left out. A mode with its own on/off switch
(Govee's music mode) gets an on/off button at the top of its tab, and picking a
mode turns it on. In the grouped lights card, choose the selects for a row
yourself with `selects`, e.g. when the row's light comes from another
integration than the selects:

```yaml
subgroups:
  - main_entity: light.wall_washer   # Govee2MQTT
    selects:                          # Govee integration
      - select.wall_washer_diy_scene
      - select.wall_washer_snapshot
      - select.wall_washer_music_mode
```

### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | string | `single` | `single` or `room` |
| `entities` | list | **required** (single) | Light entity IDs, or objects with `entity`, `name`, `icon`, `scenes` |
| `entity` | string | | Shorthand for a single light (single) |
| `items` | list | **required** (room) | The sliders in the room, see above |
| `toggle_only` | list | | Lights to show as on/off only, no slider or colors |
| `main_entity` | string | | Light the top slider controls; `entities` become its expandable children (single) |
| `name` | string | friendly name / "Lights" | Slider name (single) or room heading (room) |
| `icon` | string | lightbulb | Slider icon (single) or room icon in compact (room) |
| `show_color_temp` | boolean | `true` | Show the color temperature slider (lights that support it) |
| `show_color` | boolean | `true` | Show hue and saturation sliders (lights that support color) |
| `show_scenes` | boolean | `true` | Show the scenes button |
| `scenes` | list | automatic | Scenes for the main slider (single). Each light entry can also have its own `scenes` |
| `expanded` | boolean | `false` | Show the individual lights of a slider by default |
| `compact` | boolean | `false` | One line per light with a thin slider and a switch |
| `light_color` | boolean | `false` | Use each light's own colour instead of the theme's |
| `scene_colors` | boolean | `false` | Tint every scene without a `color` with its lights' colours (scenes made in Home Assistant) |
| `group_action` | string | `expand` | `expand` or `more-info`: what opening a group with a `main_entity` does |
| `show_icon` | boolean | `true` | Show the icon of the top slider (single, room item, or per light) |

### Examples

```yaml
type: custom:ha-controls-light-slider-card
entity: light.living_room
```

```yaml
type: custom:ha-controls-light-slider-card
name: Living room
icon: mdi:sofa
entities:
  - light.ceiling
  - entity: light.floor_lamp
    name: Floor lamp
    scenes:
      - scene.reading
  - light.spots
scenes:
  - scene.movie_night
  - scene.relax
```

### Theming

Both cards follow your Home Assistant theme: colours (`--state-light-active-color`,
`--primary-color`, Home Assistant's switch colours, `--control-slider-*`), the
font and font sizes (`--ha-font-*`), spacing (`--ha-space-*`), corner radii
(`--ha-card-border-radius`, `--ha-border-radius-*`) and dialogs
(`--ha-dialog-*`). Anything the theme doesn't set falls back to the cards'
defaults.

Set `light_color: true` (editor: "Use the light's own color") to colour bars
and icons with each light's own colour instead of the theme's colour.

## Grouped Lights Card

Rooms in one card. Each **group** (a room or area) sits on its own faint panel,
with a one-line heading: its icon (grey while off, glowing in the light's
colour while on), name and a switch that turns everything on/off. Below come
an optional row of **scenes** that scrolls sideways and its **rows**.

Turning a group (or a row with several lights) on brings back the lights that
were on the last time, each with its own brightness and colour, instead of
turning everything on. The card remembers this in each browser, so a device
has to have seen the group on once.

Per group, `collapsible: true` lets you tap the name to fold its scenes and
rows in and out. With `collapse_off: true`, the group folds in by itself while
all its lights are off and opens again when one turns on; folding it by hand
lasts until the group turns on or off. Turning the group on or off with its
own switch leaves it folded or open as it was.

A folded group with lights on works as one wide slider: drag sideways across
it to move the brightness of the lights that are on (and only those) by the
same amount, so their differences stay; dragging all the way down turns them
off. Their average shows as a faint fill across the group.

Each **row** (subgroup) is one bar:

- a single entity: a light, or an on/off entity such as a smart plug
  (`switch`, `input_boolean`), which gets an on/off bar;
- several lights under one bar (it shows their average and sets them all);
- or a `main_entity` (e.g. a light group) that the bar controls, with
  `entities` as its lights.

Drag the bar to set the brightness, tap it to turn the row on/off. The bar sits in the middle of the card,
with the name on one side and the buttons on the other. Tapping the name of a
row with one light turns it on/off; a row with several lights (or a light
group as `main_entity`) shows a chevron, and tapping its name folds its lights
out below it, each with its own bar. Buttons at the end of a row (only when
they apply): **color** (white and color tabs) and **scenes** (found
automatically, or `scenes`). Their popups open next to the row.

Scene names leave out the group's name, so "Office cozy" in the group "Office"
shows as "Cozy". Card-level `scenes` appear above all groups.

A scene in a scene row or a row's scene popup can be an object instead of a
scene ID, to give it its own `name` and `icon`, hide the icon with `show_icon: false`, or colour the
chip with `color` (any CSS colour, e.g. `"#ff9800"` or `orange`).

With `color: auto` (editor: "Use the lights' colors") a scene is tinted with
the colours it sets its lights to, as a gradient when there are several.
`scene_colors: true` on the card (editor: "Color all scenes by their lights'
colors") does this for every scene without a `color`, also the ones the card
finds by itself. This works for scenes made in Home Assistant, and only
for admin users, since the card reads the scene's settings. Scenes from an
integration such as Hue don't share their colours with Home Assistant, so they
stay plain; give them a `color` instead. A scene's own `color` always wins.

```yaml
type: custom:ha-controls-grouped-lights-card
scenes: [scene.all_off, scene.evening]
groups:
  - name: Living room
    icon: mdi:sofa
    scenes:
      - scene.bright
      - scene.dim
      - entity: scene.living_room_movie
        name: Film
        show_icon: false
        color: "#7e57c2"
    subgroups:
      - name: Downlights
        main_entity: light.downlights
        entities: [light.downlight_1, light.downlight_2]
      - entity: light.led_strip
        name: LED strip
  - name: Office
    icon: mdi:desk
    collapse_off: true
    subgroups:
      - name: Ceiling
        entities: [light.ceiling_1, light.ceiling_2]
      - entity: switch.desk_lamp
        name: Desk lamp
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `scenes` | list | | Scenes for everything, shown as a row at the very top |
| `groups` | list | **required** | Groups, each with `name`, `icon`, `scenes` and `subgroups` |
| `scenes[]` / `groups[].scenes[]` | string / object | | A scene ID, or `entity` with optional `name`, `icon`, `show_icon` and `color` (a CSS colour or `auto`) |
| `groups[].collapsible` | boolean | `false` | Tap the group's name to fold it in and out |
| `groups[].collapse_off` | boolean | `false` | Fold the group in while it's off (implies `collapsible`) |
| `subgroups[].entity` / `entities` | string / list | | The row's entities |
| `subgroups[].main_entity` | string | | Entity the bar controls; `entities` are its lights |
| `subgroups[].name`, `icon` | string | | Row name (defaults to the entity's name) and icon |
| `subgroups[].scenes` | list | automatic | Scenes for the row's scene button, as IDs or objects like above |
| `subgroups[].selects` | list | automatic | Select entities shown as tabs in the row's scene popup (DIY scenes, snapshots, music mode …) |
| `show_color_temp`, `show_color`, `show_scenes` | boolean | `true` | Which buttons rows get |
| `light_color` | boolean | `false` | Use each light's own colour instead of the theme's |

## Super Layout Card

Layout containers ported from the standalone `super-layout-card` (based on
[thomasloven/lovelace-layout-card](https://github.com/thomasloven/lovelace-layout-card), MIT).
They keep their original type names, so existing dashboards work unchanged:

| Type | What it does |
| --- | --- |
| `custom:super-layout-card` | Masonry, horizontal, vertical, grid and aligned-grid layouts, with a native editor and grid designer |
| `custom:super-scroll-area` | Scrollable container for child cards |
| `custom:super-tab-card` | Tabbed container |
| `custom:super-collapsible-card` | Collapsible section |
| `custom:super-gap-card`, `custom:super-layout-break` | Spacer and column break inside layouts |

Remove the old `super-layout-card.js` resource once you use this bundle.

### Pixel Cat world

Pixel Cat Card cats only roam inside a sections or masonry view, or inside an
element marked `data-cat-world`. In a panel view, set `cat_world: true` on the
`super-layout-card` to make it the cats' world. The cats then walk on the cards
inside it, nested layouts included. It is off by default. In the editor it is
under **Layout → Extras**.

```yaml
type: custom:super-layout-card
layout_type: grid
cat_world: true
cards: [...]
```

## Development

```bash
npm install
npm run watch      # rebuilds on change and serves http://localhost:5000/demo/
npm run typecheck
npm run build      # dist/ha-controls.js
```

The demo page renders the cards against a mocked `hass` object, so you can work
on them without a Home Assistant instance.

### Adding a new card

1. Create `src/cards/<card-name>/` with the card, its editor and styles.
2. Reuse shared pieces from `src/shared/` and `src/components/` (e.g. `hac-slider`).
3. Register the elements and add an entry to `customCards` in `src/index.ts`.

### Releasing

Bump `version` in `package.json` and merge to `main`. The **Auto release**
workflow then builds `ha-controls.js` and publishes a release `v<version>` with
the file attached, which is what HACS installs.

Releases published by hand in the GitHub UI also work: the **Release**
workflow builds the bundle and attaches it.
