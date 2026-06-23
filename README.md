# Richman H5 Demo

This repository contains the Godot Web / H5 build of the Richman demo.

## Play Online

After GitHub Pages is enabled, the demo will be available at:

https://zxlppkdc123.github.io/richman/

## Run Locally

```bash
git lfs pull
python3 -m http.server 8000
```

Open `http://localhost:8000/` in a browser.

Do not open `index.html` by double-clicking it; Godot Web needs HTTP to load `index.wasm` and `index.pck`.
