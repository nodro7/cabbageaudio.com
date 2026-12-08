---
title: "Custom Widgets"
description: "Creating custom widget classes for use with the Cabbage editor"
---

Creating custom widget classes allows you to develop new controls while retaining the full editing tools provided by the Cabbage VS Code extension — including the property panel and drag-to-position editing. New widgets can be created using the command palette by selecting **Create New Custom Widget**.

If a custom widget folder does not already exist, the extension will prompt for its creation and automatically copy the required files into it. These files are placed inside a `cabbage` directory, which must not be moved.

Custom widget classes must be placed in the `widgets` subdirectory within `cabbage`, i.e. `CustomWidgetFolder/cabbage/widgets`. This ensures that the extension can locate and load them via the property panel. The file name also serves as the class name.

:::note
The custom widget folder must contain a top-level `cabbage` directory (i.e. the directory that contains the `widgets` subfolder). Maintaining this structure ensures that all paths are correctly resolved by Cabbage.
:::

By convention, Cabbage classes use *UpperCamelCase*, while widget types use lowerCamelCase. The backend handles all value normalization required by the host DAW, allowing frontends to send and receive values in their full ranges (e.g., 20–20000 Hz for filter frequency, rather than normalized 0.0–1.0 values).

## Required Interface

For a widget to be recognized by the Cabbage VS Code extension — particularly by the property panel — it must implement the following:

### `this.props`

A JSON object containing properties accessible through the UI element inspectors in VS Code. Any property defined here can also be queried and modified using the Cabbage get and set opcodes in Csound. Properties can be objects, strings, or numbers. Boolean can be used only for set Cabbage properties such as `visible`, `active`, `automatable`, etc. Use 0/1 if you need to send boolean values to the backend.

The widget constructor should declare only widget-specific props, such as:

- `bounds`
- `channels`
- `style`
- `label`
- any custom properties your widget needs

The framework and backend fill in the common props automatically:

- `type` — supplied from the widget type used to create the instance
- `zIndex: 0`
- `visible: true`
- `active: true`
- `automatable: false`
- `persistence: { preset: true, session: true }`

You can override any of those defaults in the constructor if your widget needs different behaviour.

The JS framework installs the reactive props proxy and forces `props.type` from the registered widget type before merging CSD/backend props. The C++ descriptor loader also injects these defaults when it reads a widget source file.

### Framework-assigned values

The framework assigns these directly on the widget instance; do not add them to `props`:

- **`this.vscode`**: The VS Code API instance when running from VS Code. It is `null`/`undefined` in plugin mode.
- **`this.widgetDiv`**: The widget's wrapper `div`. It is assigned before `mount()` and `render()`, and is available in both edit and performance modes, so prefer it over `CabbageUtils.getWidgetDiv(this.props)`.

### `mount(widgetDiv, mode)`

Optional. Called once per widget instance, after props are merged and after the wrapper has been added to the form. `mode` is either `'edit'` or `'performance'`, and is fixed for the lifetime of that instance.

Use `mount()` to:

- attach the widget's own DOM to `widgetDiv` (a Preact/React root, a canvas, etc.),
- register event listeners, choosing which ones apply to the current mode,
- set up observers, timers or other resources that need the live DOM.

`this.widgetDiv` and `this.vscode` are already assigned. Register performance-only listeners when `mode === 'performance'`; the framework handles dragging and selection in edit mode. Do not attach listeners from `render()`.

The framework owns wrapper pointer-events: it sets them to `none` when the widget is hidden or inactive, and `auto` otherwise. Widgets should not need to assign `widgetDiv.style.pointerEvents` themselves.

### `unmount()`

Optional. Called once when the widget is discarded — when it is deleted, or when the form is rebuilt for a mode or backend change. Implement it if `mount()` registered anything that outlives the widget's own subtree:

- `document` / `window` listeners,
- timers,
- observers,
- animation frames.

Listeners attached to the widget's own wrapper or subtree do not need explicit cleanup; removing the wrapper is enough. Because each instance is mounted only once, `unmount()` is not required to undo a repeatable `mount()`.

### `render(changedProps)`

`render()` owns the widget's inner DOM. The framework calls it after insertion (including in edit mode) and whenever values or properties change. It never replaces the widget's content itself.

`changedProps` is optional:

- `undefined` — full render, including the initial call;
- `['value']` — channel value changed;
- `['bounds', 'style']` — those top-level props changed.

A nested change reports its top-level key: a change to `style.on.backgroundColor` arrives as `['style']`. Changes under `channels` report both `'channels'` and `'value'`.

Widgets can ignore `changedProps` and always render fully. It is an optimisation for widgets that want to avoid expensive work:

```js
render(changedProps) {
    if (!changedProps || changedProps.includes('label')) {
        this._label.textContent = this.props.label.text;
    }

    if (!changedProps || changedProps.includes('value')) {
        const value = CabbageUtils.getChannelRange(this.props, 0).value;
        this._readout.textContent = String(value);
    }
}
```

`this.props` always contains the current values. `changedProps` tells you which parts changed; it does not carry old or new values.

Simple HTML/SVG widgets can keep a private `toHTML()` method for string building:

```js
toHTML() {
    return `<div class="my-widget"></div>`;
}

render() {
    this.widgetDiv.innerHTML = this.toHTML();
}
```

`render()` should not attach event listeners; do that in `mount()`. It also must not return markup — its return value is ignored.

### Lifecycle sequence

When a widget is inserted, the framework runs these steps in order:

1. The wrapper `div` is created and its `id` is assigned.
2. `new Widget()` is called.
3. The framework fills common props, forces `type`, and installs the reactive proxy.
4. `this.widgetDiv` and, when available, `this.vscode` are assigned.
5. The widget's props are merged with the props from the CSD file.
6. The wrapper is appended to the form.
7. `mount(widgetDiv, mode)` is called if it exists. This runs once.
8. `render()` is called. This also runs in edit mode.
9. The wrapper's size, position and z-index are applied.
10. When the widget is discarded, `unmount()` is called if it exists.

Mode changes rebuild widgets rather than reusing instances, so `mode` is fixed for the lifetime of each widget.

### Reading the current mode

`mount()` receives the mode directly. Use `CabbageUtils` when you need to read it later:

```js
CabbageUtils.getCabbageMode();     // 'draggable' in edit mode, 'nonDraggable' in performance mode
CabbageUtils.isEditMode();         // true in edit mode
CabbageUtils.isPerformanceMode();  // true outside edit mode
```

### Property changes

All property changes go through `render(changedProps)`. There is no separate `onPropertyChange()` hook to wire up, and widgets no longer call `createReactiveProps()` themselves.

The framework installs the reactive proxy internally for pointer-events and visibility handling. Heavy work should be guarded by `changedProps`:

```js
render(changedProps) {
    if (!changedProps || changedProps.includes('filmStrip')) {
        this.loadFilmStripImage();
    }

    if (!changedProps || changedProps.includes('value')) {
        this.updateReadout();
    }
}
```

Value updates from `cabbageSetValue` use the lightweight `['value']` path, so they do not carry full widget JSON. Other property changes report the changed top-level prop names.

## Exporting plugins with custom widgets

Plugin export does not copy your whole custom widget folder. At export time Cabbage:

1. Parses the instrument's Cabbage JSON and collects the widget types it uses.
2. Copies **all** built-in widget files, because `widgetTypes.js` imports them statically.
3. Copies only the custom widget types actually used by the instrument.
4. Bakes in the active widget kit, if one is selected (see [Widget Kits](/docs/custom-ui/widget-kits/)).

Custom widget files are written to the plugin's `cabbage/widgets/` resource directory:

* macOS: `/Library/CabbageAudio/PLUGIN_NAME/cabbage/widgets/`
* Windows: `C:/ProgramData/CabbageAudio/PLUGIN_NAME/cabbage/widgets/`
* Linux: `~/.config/CabbageAudio/PLUGIN_NAME/cabbage/widgets/`

`PLUGIN_NAME` matches the exported plugin binary. See [Exporting Instruments](/docs/using/exporting/) for how the resource folder works.

### File name and imports

The exported plugin has no `customWidgetInfo` registry, so it falls back to auto-discovery and imports the widget by type name. Name the widget file after its type, using either form:

- `myWidget.js` for type `myWidget`
- `MyWidget.js` for type `myWidget`

The editor can discover a file whose name differs from its type, but that file may not load in an exported plugin. Also use the stable imports provided by the export's import map:

```js
import { Cabbage } from "cabbage";
import { CabbageUtils } from "cabbage/utils.js";
```

These resolve in both the editor and the exported plugin. Do not rely on `this.vscode` in plugin code — it is not available outside the editor. Pass `this.vscode` to APIs that accept it, where they safely ignore it in plugin mode.

### Keep widgets self-contained

Only the custom widget's own `.js` file is copied. Relative helper modules or other files next to it are **not** copied automatically. If a widget needs multiple files, package it as a widget kit instead: kit directories are copied recursively into `cabbage/widgets/kits/<kit-folder>/`.

A custom widget cannot replace a built-in widget type (`button`, `rotarySlider`, etc.). To restyle or replace a built-in, use a widget kit. Kit export rules are described in [Widget Kits § Exporting](/docs/custom-ui/widget-kits/#exporting).

## Sending Data to the Backend

To send data from your widget to the Cabbage backend, use `Cabbage.sendControlData()`:

```js
Cabbage.sendControlData({ channel: "myChannel", value: 42, gesture: "complete" }, this.vscode);
```

**Parameters:**
- `channel`: The channel name (string)
- `value`: The value in its natural range (e.g., 20–20000 Hz for filter frequency)
- `gesture`: Optional — `"begin"`, `"value"`, `"end"`, or `"complete"` (default)
- `vscode`: The VS Code API instance (`this.vscode` in your widget; safely ignored as a plugin)

The backend automatically determines whether the channel is automatable and routes accordingly. For non-automatable data you can also call `sendChannelData()` directly:

```js
Cabbage.sendChannelData("myStringChannel", "hello", this.vscode);
Cabbage.sendChannelData("myNumberChannel", 3.14, this.vscode);
```

## Channel Communication

The `channels` array defines the channels used to send value updates from the front end to the back end. If no `this.props.id` is defined, the first `channel.id` in the array is used as the primary DOM identifier.

For multi-channel widgets (like an EQ controller with separate frequency and gain channels per band), the `WidgetManager` automatically routes incoming parameter updates to the correct channel based on the channel ID. Each channel should have:
- `id`: Unique channel identifier
- `range`: Object with `min`, `max`, `defaultValue`, and optionally `value`
- `event`: Optional event type (e.g., `"valueChanged"`, `"mouseDragX"`, `"mouseDragY"`)

## CabbageUtils Helper Functions

### `CabbageUtils.getWidgetDivId(props)`
Returns the DOM ID for the widget's div element. Prioritises `props.id`, then falls back to `channels[0].id`.

```js
const divId = CabbageUtils.getWidgetDivId(this.props);
```

### `CabbageUtils.getWidgetDiv(channelOrProps)`
Returns the actual DOM element for the widget div. Accepts either a props object or a string div ID. Returns `null` if not found. Inside a widget, prefer `this.widgetDiv`, which the framework assigns before the first `render()` call.

```js
const widgetDiv = this.widgetDiv || CabbageUtils.getWidgetDiv(this.props);
const widgetDiv = CabbageUtils.getWidgetDiv("myWidgetId");
```

### `CabbageUtils.getChannelId(props, index)`
Returns the ID string of the nth channel from the `channels` array. Throws an error if the channel or its ID is not set.

```js
const firstChannelId  = CabbageUtils.getChannelId(this.props, 0);
const secondChannelId = CabbageUtils.getChannelId(this.props, 1);
```
