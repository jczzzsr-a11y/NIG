# NEXUS INFRASTRUCTURE GROUP — `NE><US`

Static `README.md` files don't execute interactive buttons, so use **`index.html`** for the live **Preview / Non-Preview toggle button** and visual interface behavior, paired with `nexus_3d_pipeline.json` and `pipeline_3d.py`.

## 1. Interactive Web Interface with Live Preview Toggle (`index.html`)

Save this as `index.html` and open it in a browser or host it on your site (`nexusinfrastructuregroup.com` / GitHub Pages). Clicking the **Preview Toggle** button switches between **Preview Mode** (`wireframe_fast` / staging) and **Non-Preview / Deploy Mode** (`shaded_surface` / `dist/`), updating the live visual
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NEXUS INFRASTRUCTURE GROUP — NE &gt; &lt;
preveiw code = true
 US</title>
  <style>
    :root {
      --bg: #090d16;
      --panel: #111827;
      --border: #263248;
      --text: #f8fafc;
      --muted: #94a3b8;
      --cyan: #38bdf8;
      --amber: #f59e0b;
      --green: #10b981;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      display: grid;
      place-items: center;
      padding: 20px;
    }

    .shell {
      width: 100%;
      max-width: 720px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 24px;
    }

    .top-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
    }

    .brand {
      font-weight: 800;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      font-size: 1.05rem;
    }

    .mark {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 12px;
      border-radius: 999px;
      background: #0b1220;
      border: 1px solid rgba(56, 189, 248, 0.45);
      font-weight: 700;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      font-size: 0.85rem;
    }

    .bolt {
      color: var(--cyan);
      display: inline-block;
      animation: pulseBolt 1.4s ease-in-out infinite;
    }

    @keyframes pulseBolt {
      0%, 100% { transform: scale(1); filter: drop-shadow(0 0 4px var(--cyan)); }
      50% { transform: scale(1.25); filter: drop-shadow(0 0 12px var(--cyan)); }
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
    }

    button#previewToggleBtn {
      cursor: pointer;
      border: none;
      border-radius: 10px;
      padding: 12px 18px;
      font-weight: 800;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      font-size: 0.9rem;
      transition: transform 0.12s ease, opacity 0.15s ease;
    }

    button#previewToggleBtn.is-preview {
      background: var(--amber);
      color: #090d16;
    }

    button#previewToggleBtn.is-deploy {
      background: var(--green);
      color: #06130d;
    }

    button#previewToggleBtn:active {
      transform: scale(0.98);
    }

    .mode-status {
      font-size: 0.9rem;
      color: var(--muted);
    }

    .mode-status strong {
      color: var(--text);
      text-transform: uppercase;
    }

    .stage {
      border: 1px solid var(--border);
      border-radius: 12px;
      background: #070b12;
      padding: 16px;
      display: grid;
      place-items: center;
      min-height: 220px;
      margin-bottom: 16px;
    }

    pre {
      margin: 0;
      background: #070b12;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      color: #cbd5e1;
      font-size: 0.82rem;
      overflow-x: auto;
    }
  </style>
</head>
<body>
  <div class="shell">
    <div class="top-bar">
      <div class="brand">NEXUS INFRASTRUCTURE GROUP</div>
      <div class="mark">
        <span>NE</span>
        <span class="bolt">⚡</span>
        <span>US</span>
        <span>·</span>
        <span>NE &gt; &lt; US</span>
      </div>
    </div>

    <div class="controls">
      <button id="previewToggleBtn" class="is-preview" type="button">
        Preview Mode: ON
      </button>
      <div class="mode-status">
        Active Render Pass: <strong id="renderPassLabel">WIREFRAME_FAST (STAGING)</strong>
      </div>
    </div>

    <div class="stage">
      <svg id="renderPreviewSvg" width="200" height="200" viewBox="0 0 200 200" aria-label="3D Render Mode Preview">
        <circle cx="100" cy="100" r="62" fill="none" stroke="#38bdf8" stroke-width="2" stroke-dasharray="6 4" id="coreShape" />
        <ellipse cx="100" cy="100" rx="84" ry="30" fill="none" stroke="#f59e0b" stroke-width="2" id="orbitShape" />
        <circle cx="184" cy="100" r="6" fill="#f59e0b" id="nodeDot" />
      </svg>
    </div>

    <pre id="liveConfigJson"></pre>
  </div>

  <script>
    const state = {
      project: "NEXUS INFRASTRUCTURE GROUP",
      mark: "NE > < US",
      preview_mode: true,
      deploy_target: "dist/nexus_3d_reel.mp4",
      color_routing: {
        "#38BDF8": { role: "primary_3d_core", preview_style: "wireframe_fast", deploy_style: "shaded_surface" },
        "#F59E0B": { role: "secondary_orbit", preview_style: "points_fast", deploy_style: "surface_glow" }
      }
    };

    const btn = document.getElementById("previewToggleBtn");
    const passLabel = document.getElementById("renderPassLabel");
    const coreShape = document.getElementById("coreShape");
    const orbitShape = document.getElementById("orbitShape");
    const jsonBox = document.getElementById("liveConfigJson");

    function renderUI() {
      const isPreview = state.preview_mode;
      btn.textContent = isPreview ? "Preview Mode: ON" : "Preview Mode: OFF (DEPLOY)";
      btn.className = isPreview ? "is-preview" : "is-deploy";

      if (isPreview) {
        passLabel.textContent = "WIREFRAME_FAST (24 FRAMES -> BUILD_STAGING)";
        coreShape.setAttribute("fill", "none");
        coreShape.setAttribute("stroke-dasharray", "6 4");
        coreShape.setAttribute("stroke-width", "2");
        orbitShape.setAttribute("stroke-dasharray", "4 4");
      } else {
        passLabel.textContent = "SHADED_SURFACE (90 FRAMES -> DIST/ DEPLOY)";
        coreShape.setAttribute("fill", "rgba(56, 189, 248, 0.22)");
        coreShape.removeAttribute("stroke-dasharray");
        coreShape.setAttribute("stroke-width", "3");
        orbitShape.removeAttribute("stroke-dasharray");
      }

      jsonBox.textContent = JSON.stringify(state, null, 2);
    }

    btn.addEventListener("click", () => {
      state.preview_mode = !state.preview_mode;
      renderUI();
    });

    renderUI();
  </script>
</body>
</html>
```

## 2. Color-Coded JSON Config (`nexus_3d_pipeline.json`)

```json
{
  "project": "NEXUS INFRASTRUCTURE GROUP",
  "mark": "NE > < US",
  "preview_mode": true,
  "deploy_target": "dist/nexus_3d_reel.mp4",
  "color_routing": {
    "#38BDF8": {
      "role": "primary_3d_core",
      "preview_style": "wireframe_fast",
      "deploy_style": "shaded_surface"
    },
    "#F59E0B": {
      "role": "secondary_orbit",
      "preview_style": "points_fast",
      "deploy_style": "surface_glow"
    }
  },
  "animation": {
    "preview_frames": 24,
    "deploy_frames": 90,
    "fps": 30
  }
}
```
 render and JSON state right on the page:
