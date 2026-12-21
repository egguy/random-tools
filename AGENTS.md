# AGENTS.md

## What this repository is

A collection of small tools and experiments. Each one is a simple, self-hostable web app: plain HTML, CSS and JavaScript, plus WebAssembly when needed. There is no backend.

## Layout

Each tool is a pair of files at the repository root:

- `<name>.html`: the whole app in a single file.
- `<name>.md`: its description, starting with YAML frontmatter:

  ```markdown
  ---
  title: Human-readable title
  description: One-line summary.
  tags:
    - some-tag
  ---

  # Title

  What it does, how to use it, how it works, limits.
  ```

Example: `theremin.html` + `theremin.md`.

## Principles

- **Simple:** one HTML file per tool where possible. No framework, no build step, no `npm install`.
- **Self-hosted:** an app should run from a plain static file server. Prefer storing its assets (JS modules, `.wasm`, models) in the repository over loading them from CDNs. If a tool still loads something from the web, say so in its `.md` under "Limits".
- **Small:** build the core feature first and leave out the extras.
- **Browser APIs first:** Web Audio, `getUserMedia`, Canvas, WebGL/WebGPU, WebAssembly.

## Running locally

```bash
python3 -m http.server 8123
```

Then open `http://localhost:8123/<name>.html`. Camera and microphone access only work on `localhost` or HTTPS, not on `file://`.

## Adding a tool

1. Create `<name>.html` and `<name>.md` as described above.
2. Check that it loads with no console errors from the local server.
3. Commit both files together.
