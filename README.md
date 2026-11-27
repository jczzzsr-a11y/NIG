# NEXUS INFRASTRUCTURE GROUP — `NE > < US`

Color-coded JSON + Python 3D pipeline with a **preview / non-preview toggle** and automated output deployment (`build_staging` for fast previews, `dist/` for full deploy).

## 1. Color-Coded JSON Config (`nexus_3d_pipeline.json`)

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

## 2. Python 3D Script with Preview Toggle & Self-Deploy (`pipeline_3d.py`)

Install dependencies first:

```bash
pip install numpy matplotlib imageio imageio-ffmpeg
```

Save
