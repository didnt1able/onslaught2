# Onslaught 2 (Godot web build)

Play it in your browser: **https://didnt1able.github.io/onslaught2/**

This repository hosts the Godot 4 HTML5/WebAssembly export of Onslaught 2, served by GitHub Pages from the `main` branch root.

The binary files (`index.wasm`, `index.pck`, `index.png`) are stored base64-encoded in `b64/` and are decoded and committed to the root by the `Restore web binaries` GitHub Actions workflow.
