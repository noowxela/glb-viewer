# Default model and view controls

The viewer opens with the bundled Porsche 911 and offers zoom, spin, studio lighting and reset.

## Sub-features

- `default-load` the bundled model loads and renders.
- `spin` toggles auto rotate.
- `studio` toggles studio lighting.
- `zoom` zoom in/out.
- `reset` resets the view.

## How to get to it (user POV)

- Open the page.
- Click `Spin`, `Studio`, zoom or `Reset`.

## Driving it with verify-browser

Preconditions:

- The instance passed `doctor.sh`, and `verify-browser.mjs start` has run.

- **Load.** `node $B goto "$URL/"`, wait until `Loading model` disappears (up to 30 s). A canvas is present.
- **Spin.** `node $B click-text Spin`. The button reads `Spinning`.
- **Studio.** `node $B click-text Studio`. It reads `Studio on`.
- **Proof.** screenshots and `node $B aria`.

## Gotchas

- Model loading is asynchronous; wait for the loading overlay to disappear.
