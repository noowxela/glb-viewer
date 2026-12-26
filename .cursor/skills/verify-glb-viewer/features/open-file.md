# Open a local model

Users open their own `.glb`/`.gltf` file; the header shows the file name.

## Sub-features

- `open-button` `Open GLB` opens a file and shows `Viewing <name>`.
- `drop` dropping a file on `main` opens it.
- `bad-file` an invalid file shows an error toast.

## How to get to it (user POV)

- Click `Open GLB` and pick a file.
- Drag a file onto the viewer.

## Driving it with verify-browser

Preconditions:

- The instance passed `doctor.sh`, and `verify-browser.mjs start` has run.

- **Open.** `node $B upload 'input[type=file]' client/public/models/911-transformed.glb`. The subtitle reads `Viewing 911-transformed.glb`.
- **Proof.** subtitle text and screenshot.

## Gotchas

- The file input is visually hidden; use `upload`, not a click.
