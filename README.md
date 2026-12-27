# GIFT City Atlas

An interactive 3D map of GIFT City in Gandhinagar, India. Search for a street, inspect a building’s source, switch to the night view or follow the simulated metro across the Sabarmati.

## Local preview

Run this command in the repository root with Python 3 installed.

```sh
python3 -m http.server 8001 --bind 127.0.0.1
```

Open [the explorer](http://127.0.0.1:8001/) in a browser. Use a local server so the browser can fetch the map data and WebAssembly renderer. Drag to pan, right-drag to orbit and scroll to zoom. Press `/` to search.

## What the map shows

The December 2026 snapshot includes 615 models inside or crossing the district boundary. Of these, 43 are illustrative construction models. Under **Layers**, turn off **Construction models** to hide them. Heights, façades, vehicles and landscaping include estimates. Transit and vehicles are simulated.

[Map data and coverage](sources.html) documents the sources and limitations. See [licences](assets/licenses.txt) for attribution.

## Repository contents

This is the runnable static export recovered from `GIFT-City-Atlas-v2.car`. The archive includes bundled JavaScript and a compiled WebAssembly module. The original build project and renderer source were unavailable in the export.

| Path | Contents |
| --- | --- |
| [index.html](index.html) and [style.css](style.css) | Map interface and layout |
| [app.js](app.js) | Bundled application logic |
| [assets/](assets/) | Renderer, geographic data, textures, font and artwork |

The original IPFS directory has CID `bafybeibesitld7duupi7euwq6zudxr3xuvdkmsbw23gsvxtblxgmkzks2i`. The repository adds this README and a Git ignore file.
