# Franz

A minimal, fully modular framework for building vision-language AI agents on Windows. Four independent files. Zero coupling. Any brain you write works out of the box.

---

## Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': 'transparent', 'primaryColor': '#1e1e24', 'primaryTextColor': '#e8e8f0', 'primaryBorderColor': '#2a2a35', 'lineColor': '#4a9eff', 'secondaryColor': '#16161a', 'tertiaryColor': '#0d0d0f', 'edgeLabelBackground': 'transparent', 'clusterBkg': 'transparent', 'titleColor': '#e8e8f0', 'nodeTextColor': '#e8e8f0', 'fontFamily': 'monospace'}}}%%
flowchart TD
    DEV(["👨‍💻 Developer"])

    subgraph INDEPENDENT ["Independent processes — run in any combination"]
        direction TB

        subgraph PANEL ["panel.py  ·  persistent HTTP server  ·  port 1236"]
            direction LR
            P1["POST /v1/chat/completions\npop region\nstrip actions\ndispatch actions\ncapture screenshot\nwait for annotation\nforward to VLM\nreturn response"]
            P2["GET /events\nSSE stream\nkeepalive every 25s"]
            P3["GET /\nserve panel.html"]
        end

        subgraph BROWSER ["panel.html  ·  Chrome  ·  auto-reconnects SSE"]
            direction LR
            B1["receive annotate event\nrender overlays via OffscreenCanvas\nPOST /result with annotated PNG"]
            B2["receive vlm_done event\ndisplay VLM response\nupdate history strip"]
            B3["receive step event\nupdate step counter"]
        end

        subgraph WIN32 ["win32.py  ·  pure Win32 subprocess tool"]
            direction LR
            W1["capture  →  PNG bytes stdout\nclick / double_click / right_click\ndrag  ·  type_text  ·  press_key\nhotkey  ·  scroll_up / scroll_down\ncursor_pos  ·  select_region"]
        end

        subgraph BRAINS ["Brain files  ·  any number  ·  fully independent"]
            direction LR
            BN1["brain_mspaint_new.py\nMS Paint benchmark\n15 fixed steps"]
            BN2["brain_aimbot_new.py\nhead detection loop\ncontinuous"]
            BN3["your_brain.py\nanything you want"]
        end

        subgraph VLM ["VLM server  ·  OpenAI-compatible API  ·  port 1235"]
            V1["POST /v1/chat/completions\nreturns choices[0].message.content"]
        end
    end

    DEV -->|"python panel.py"| PANEL
    DEV -->|"open browser"| BROWSER
    DEV -->|"python brain_*.py\n(optional)"| BRAINS

    BRAINS -->|"POST /v1/chat/completions\n{ region, messages, actions, overlays }"| PANEL
    PANEL -->|"win32.py capture --region"| WIN32
    PANEL -->|"win32.py click/drag/..."| WIN32
    WIN32 -->|"PNG bytes"| PANEL
    PANEL -->|"SSE: annotate\n{ request_id, raw_b64, overlays }"| BROWSER
    BROWSER -->|"POST /result\n{ request_id, annotated_b64 }"| PANEL
    PANEL -->|"POST /v1/chat/completions\nclean OpenAI body + annotated image"| VLM
    VLM -->|"{ choices[0].message.content }"| PANEL
    PANEL -->|"OpenAI response"| BRAINS
    PANEL -->|"SSE: vlm_done / step"| BROWSER
```

---

## What makes this special

Every component is a completely independent process. There is no shared state, no imports between files, no orchestrator. The system only exists when all parts run together — but none of them require the others to start.

- **panel.py** does not know what a brain is. It receives HTTP requests and serves them.
- **win32.py** does not know what panel is. It receives CLI commands and executes them.
- **panel.html** does not know what a brain is. It renders whatever SSE events arrive.
- **A brain** does not know how panel works internally. It POSTs standard HTTP and reads standard HTTP responses.
- **The VLM** does not know Franz exists. It receives a clean OpenAI-compatible request.

This means you can replace any component independently. Swap the VLM. Rewrite the browser UI. Write a brain in any language. Nothing breaks.

---

## OpenAI API compatibility

Panel exposes `POST /v1/chat/completions` and forwards requests to a downstream VLM at `http://127.0.0.1:1235/v1/chat/completions`. Before forwarding, panel:

1. **Pops** the top-level `"region"` field — Franz-specific, never reaches the VLM
2. **Strips** all `{"type": "actions"}` content parts from messages — Franz-specific, never reaches the VLM
3. **Replaces** empty `image_url.url` with the actual captured and annotated screenshot

The body that reaches the VLM is a valid OpenAI chat completions request. Any OpenAI-compatible VLM (llama.cpp server, Ollama, LM Studio, vLLM, the real OpenAI API) works as the downstream without modification.

The response returned to the brain is the raw VLM response, unmodified. Brains receive a standard OpenAI response object.

---

## Coordinate system

All positions in actions and overlays use a **normalized 0–1000 coordinate space** relative to the selected region. `0,0` is top-left, `1000,1000` is bottom-right. win32.py handles the conversion to real screen pixels. This means brain logic is completely resolution-independent.

---

## How to run

### 1. Start the VLM server

Any OpenAI-compatible server on port 1235. Example with llama.cpp:

```
llama-server --model your-model.gguf --port 1235
```

### 2. Start panel

```
python panel.py
```

Panel starts a persistent HTTP server on `http://127.0.0.1:1236`. It runs until you press Ctrl+C.

### 3. Open the browser

Navigate to `http://127.0.0.1:1236` in Chrome. The panel UI connects via SSE and stays connected. If panel restarts, the browser reconnects automatically within seconds.

### 4. Run a brain (optional)

In a separate console:

```
python brain_mspaint_new.py
```

or

```
python brain_aimbot_new.py
```

Each brain starts with a region selection UI. Drag to select the screen area the brain should observe and control. Press Escape to cancel. The brain then runs its loop, posting requests to panel. You can run multiple brains simultaneously or none at all.

### Get region coordinates manually

If you want to know the normalized coordinates of a screen region without running a brain:

```
python win32.py select_region
```

Prints `x1,y1,x2,y2` to stdout.

---

## Available actions

All coordinates are normalized 0–1000 relative to the selected region.

| Action | Required fields | Description |
|---|---|---|
| `click` | `x`, `y` | Left click |
| `double_click` | `x`, `y` | Double left click |
| `right_click` | `x`, `y` | Right click |
| `drag` | `x1`, `y1`, `x2`, `y2` | Click-hold drag from point to point |
| `type_text` | `text` | Type a string via keyboard events |
| `press_key` | `key` | Press a single key by name |
| `hotkey` | `keys` | Press a key combination e.g. `"ctrl+z"` |
| `scroll_up` | `x`, `y`, `clicks` | Scroll wheel up at position |
| `scroll_down` | `x`, `y`, `clicks` | Scroll wheel down at position |
| `cursor_pos` | — | Fire-and-forget cursor position query (see known issues) |

Valid key names for `press_key` and `hotkey`: `enter`, `escape`, `tab`, `backspace`, `delete`, `insert`, `home`, `end`, `pageup`, `pagedown`, `up`, `down`, `left`, `right`, `ctrl`, `alt`, `shift`, `win`, `space`, `f1`–`f12`, `a`–`z`, `0`–`9`.

---

## Overlay format

Overlays are 2D polygon objects rendered on the screenshot in the browser before the image is sent to the VLM. They let the brain annotate what it sees or intends to do — giving the VLM visual context about previous detections, planned actions, or regions of interest.

Each overlay is a polygon defined by a list of `[x, y]` points in normalized 0–1000 coordinates:

```json
{
  "type": "overlay",
  "points": [[x1, y1], [x2, y2], ...],
  "stroke": "#ff4455",
  "stroke_width": 2,
  "closed": false
}
```

| Field | Type | Description |
|---|---|---|
| `points` | `[[x,y], ...]` | Polygon vertices in normalized 0–1000 coords |
| `stroke` | CSS color string | Stroke color e.g. `"#ff4455"` |
| `stroke_width` | integer | Line width in pixels |
| `closed` | boolean | Whether to close the polygon (connect last point to first) |
| `fill` | CSS color string | Optional fill color |

Overlays are passed inside the `actions` array alongside action objects. Panel separates them: objects with `"type": "overlay"` go to the browser for rendering, all others are dispatched to win32.py.

---

## Brain template

Copy this file to `your_brain.py` and uncomment the sections you need.

```python
import json
import subprocess
import sys
import urllib.request
from pathlib import Path
from typing import Any

_ENDPOINT: str = "http://127.0.0.1:1236/v1/chat/completions"
_MODEL: str = "qwen3.5-0.8b"
_WIN32: Path = Path(__file__).resolve().parent / "win32.py"
_SYS: str = "Describe what you see in one sentence."

_region: str = ""


def _step(obs: str, step_num: int) -> str:
    actions: list[dict[str, Any]] = []
    overlays: list[dict[str, Any]] = []

    # --- ACTIONS (uncomment what you need) ---

    # actions.append({"type": "click", "x": 500, "y": 500})
    # actions.append({"type": "double_click", "x": 500, "y": 500})
    # actions.append({"type": "right_click", "x": 500, "y": 500})
    # actions.append({"type": "drag", "x1": 100, "y1": 100, "x2": 900, "y2": 900})
    # actions.append({"type": "type_text", "text": "hello"})
    # actions.append({"type": "press_key", "key": "enter"})
    # actions.append({"type": "hotkey", "keys": "ctrl+z"})
    # actions.append({"type": "scroll_up", "x": 500, "y": 500, "clicks": 3})
    # actions.append({"type": "scroll_down", "x": 500, "y": 500, "clicks": 3})

    # --- OVERLAYS (uncomment what you need) ---

    # Line / open polyline
    # overlays.append({
    #     "type": "overlay",
    #     "points": [[100, 100], [900, 900]],
    #     "stroke": "#4a9eff", "stroke_width": 2, "closed": False,
    # })

    # Closed rectangle
    # overlays.append({
    #     "type": "overlay",
    #     "points": [[200, 200], [800, 200], [800, 800], [200, 800]],
    #     "stroke": "#3ecf8e", "stroke_width": 2, "closed": True,
    # })

    # Filled rectangle (highlight region)
    # overlays.append({
    #     "type": "overlay",
    #     "points": [[200, 200], [800, 200], [800, 800], [200, 800]],
    #     "stroke": "#f0a000", "stroke_width": 1, "closed": True, "fill": "rgba(240,160,0,0.15)",
    # })

    # Crosshair at a point
    # x, y = 500, 500
    # overlays.append({"type": "overlay", "points": [[x-20, y], [x+20, y]],
    #                  "stroke": "#ff4455", "stroke_width": 2, "closed": False})
    # overlays.append({"type": "overlay", "points": [[x, y-20], [x, y+20]],
    #                  "stroke": "#ff4455", "stroke_width": 2, "closed": False})

    # Approximate circle (octagon)
    # x, y, r = 500, 500, 40
    # overlays.append({
    #     "type": "overlay",
    #     "points": [[x-r,y],[x-r+10,y-17],[x,y-r],[x+10,y-r+17],
    #                [x+r,y],[x+r-10,y+17],[x,y+r],[x-10,y+r-17],[x-r,y]],
    #     "stroke": "#c084fc", "stroke_width": 2, "closed": False,
    # })

    # Arrow (line + arrowhead triangle)
    # overlays.append({"type": "overlay", "points": [[200, 500], [750, 500]],
    #                  "stroke": "#4a9eff", "stroke_width": 2, "closed": False})
    # overlays.append({"type": "overlay", "points": [[800, 500], [750, 480], [750, 520]],
    #                  "stroke": "#4a9eff", "stroke_width": 2, "closed": True, "fill": "#4a9eff"})

    body = json.dumps({
        "model": _MODEL,
        "temperature": 0.3,
        "max_tokens": 256,
        "stream": False,
        "region": _region,
        "messages": [
            {"role": "system", "content": _SYS},
            {"role": "user", "content": [
                {"type": "text", "text": f"[STEP {step_num}] Prior observation: {obs}"},
                {"type": "image_url", "image_url": {"url": ""}},
                {"type": "actions", "actions": actions + overlays},
            ]},
        ],
    }).encode()

    req = urllib.request.Request(
        _ENDPOINT, data=body,
        headers={"Content-Type": "application/json", "Accept": "application/json"},
        method="POST",
    )
    try:
        with urllib.request.urlopen(req, timeout=120) as resp:
            obj = json.loads(resp.read())
        choices: list[Any] = obj.get("choices", [])
        return choices[0].get("message", {}).get("content", "").strip() if choices else ""
    except Exception as exc:
        return f"ERROR: {exc}"


def run() -> None:
    obs: str = ""
    n: int = 0
    while True:
        n += 1
        obs = _step(obs, n)


if __name__ == "__main__":
    proc = subprocess.run([sys.executable, str(_WIN32), "select_region"], capture_output=True, text=True)
    if proc.returncode == 2:
        raise SystemExit(0)
    _region = proc.stdout.strip()
    run()
```

---

## Known issues

**`cursor_pos` returns nothing to the brain.** Panel dispatches `cursor_pos` to win32.py as a fire-and-forget subprocess call. win32.py prints the normalized coordinates to stdout, but panel does not capture or return that output. If your brain needs cursor position, this action currently has no effect from the brain's perspective.

**`top_k` and `presence_penalty` are not OpenAI standard fields.** The included brains send these fields in the request body. They pass through to the VLM unchanged. Standard OpenAI API servers will ignore unknown fields. Local VLM servers (llama.cpp, Ollama) may or may not support them depending on the backend.

**`scroll_down` has no overlay example in the brain template.** The action is fully supported by panel and win32.py but was omitted from the template overlays section for brevity. Use the same pattern as `scroll_up`.

**No streaming support.** All brains set `"stream": false`. Panel does not implement streaming response forwarding. The VLM must return a complete response.

---

## Files

| File | Role | Run directly |
|---|---|---|
| `panel.py` | HTTP server, screenshot capture, SSE, VLM proxy | `python panel.py` |
| `panel.html` | Browser UI, overlay renderer, SSE client | served by panel.py |
| `win32.py` | Win32 input/capture subprocess tool | `python win32.py <command>` |
| `brain_mspaint_new.py` | MS Paint benchmark brain, 15 steps | `python brain_mspaint_new.py` |
| `brain_aimbot_new.py` | Head detection loop brain, continuous | `python brain_aimbot_new.py` |
