# Birla Opus Colour Matcher

A full-stack web application that identifies the closest **Birla Opus** paint shades from an uploaded image or RGB value using perceptual color difference (**CIEDE2000 / ΔE00**).

---

## Overview

The repository is split into two parts:

- **`birla_opus_matcher/`** — A Python/Flask REST API that extracts the dominant color from an uploaded image (or accepts raw RGB values), converts it to CIE $L^*a^*b^*$ (D65), and ranks the closest matches across **2,394** Birla Opus shades using the CIEDE2000 ($\Delta E_{00}$) metric.
- **`birla_opus_ui/`** — A React + Vite + Tailwind CSS frontend offering drag-and-drop image upload, color swatch previews, confidence scores, and top-K shade recommendations.

---

## Project Structure

```text
Colour-matcher/
├── README.md
├── birla_opus_matcher/               # Flask backend & color matching engine
│   ├── app.py                        # Flask app factory, CORS setup, /api blueprint
│   ├── config.py                     # Paths & upload size limit (10 MB)
│   ├── requirements.txt              # Python dependencies
│   ├── data/
│   │   ├── birla_opus_shades_full.csv # Raw shade catalogue (RGB, LRV, finish, URL, etc.)
│   │   └── birla_opus_shades_lab.csv  # Precomputed CIE Lab shade dataset (2,394 shades)
│   ├── scripts/
│   │   └── build_lab_dataset.py      # Generates birla_opus_shades_lab.csv from raw CSV
│   ├── src/
│   │   ├── api/
│   │   │   └── routes.py             # /api/health, /api/match, /api/match_rgb
│   │   └── core/
│   │       ├── color_math.py         # sRGB -> XYZ (D65) -> CIE Lab & CIEDE2000
│   │       ├── confidence.py         # Sigmoid confidence mapping from ΔE00
│   │       ├── image_processing.py   # OpenCV decoding & dominant RGB extraction
│   │       ├── matcher.py            # Top-K shade ranking (capped at 1–20)
│   │       └── shade_database.py     # CSV loader for Shade records
│   └── tests/
│       ├── test_color_math.py        # (Placeholder - currently empty)
│       └── test_matcher.py           # (Placeholder - currently empty)
└── birla_opus_ui/                    # React + Vite frontend
    ├── index.html
    ├── package.json
    ├── tailwind.config.js
    └── src/
        ├── App.jsx                   # Upload UI, API integration, match cards
        ├── App.css
        ├── index.css
        └── main.jsx
```

---

## How the Matching Pipeline Works

1. **Image Decoding & Color Extraction** (`src/core/image_processing.py`):
   - Validates and decodes the uploaded image via OpenCV (`cv2.imdecode`), requiring a minimum size of `20×20` pixels.
   - Takes a **50% center crop** of the image to focus on the primary subject.
   - Applies a `5×5` **median blur** (`cv2.medianBlur`) to reduce sensor noise and computes the mean RGB value.
2. **Color Space Conversion** (`src/core/color_math.py`):
   - Converts sRGB (`0–255`) to linear RGB, then to CIE XYZ (D65 / 2°), and finally to **CIE $L^*a^*b^*$**.
3. **Perceptual Matching & Confidence** (`src/core/matcher.py`, `src/core/confidence.py`):
   - Computes **CIEDE2000 ($\Delta E_{00}$)** against every shade in `birla_opus_shades_lab.csv`.
   - Returns the top $K$ matches (default `5`, clamped between `1` and `20`) sorted by lowest $\Delta E_{00}$.
   - Maps $\Delta E_{00}$ to a `[0, 1]` confidence score using a tuned sigmoid curve:
     $$\text{confidence} = \frac{1}{1 + e^{(\max(0, \Delta E_{00}) - 3.0) / 1.2}}$$

---

## Getting Started

### Prerequisites

- **Python 3.10+**
- **Node.js 18+** & **npm**

### 1. Run the Backend (`birla_opus_matcher`)

```bash
cd birla_opus_matcher

# Create and activate a virtual environment
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

Start the Flask API server (runs on `http://127.0.0.1:5000`):

```bash
python app.py
```

*(Optional)* If you update `data/birla_opus_shades_full.csv` and need to regenerate the CIE $L^*a^*b^*$ dataset:

```bash
python -m scripts.build_lab_dataset
```

### 2. Run the Frontend (`birla_opus_ui`)

In a new terminal:

```bash
cd birla_opus_ui
npm install
npm run dev
```

Open the local Vite URL printed in the terminal (typically `http://localhost:5173`). By default the UI sends requests to `http://127.0.0.1:5000/api/match?k=5`; set `VITE_API_URL` in production to point to your deployed backend URL.

---

## API Reference

All routes are mounted under `/api` with CORS enabled and a `10 MB` max upload limit.

### `GET /api/health`

Health check returning the number of loaded shades.

```json
{
  "status": "ok",
  "shades_loaded": 2394
}
```

### `POST /api/match?k=5`

Matches an uploaded image (`multipart/form-data` with field name `image`) against the shade catalogue.

- **Query Parameters:** `k` (optional integer, default `5`, clamped to `1–20`).
- **Response (`200 OK`):**

```json
{
  "input_rgb": { "r": 196, "g": 200, "b": 224 },
  "input_lab": { "L": 80.97, "a": 3.33, "b": -12.36 },
  "best_match": {
    "shade_id": "BB5000",
    "shade_name": "Into the light",
    "rgb": { "r": 196, "g": 200, "b": 224 },
    "delta_e_2000": 0.0,
    "confidence": 0.9241,
    "shade_url": "https://www.birlaopus.com/colour-catalogue/blue-wall-paint-colours/into-the-light"
  },
  "top_matches": [ ... ]
}
```

### `POST /api/match_rgb`

Matches a raw RGB color (`0–255`) directly.

- **Request Body (`application/json`):**

```json
{
  "r": 238,
  "g": 224,
  "b": 139,
  "k": 5
}
```

- **Response (`200 OK`):** Same JSON structure as `POST /api/match`.

---

## Tech Stack

- **Backend:** Python, Flask, Flask-CORS, Gunicorn, OpenCV (`opencv-python-headless`), NumPy, Pandas
- **Frontend:** React 19, Vite 7, Tailwind CSS 3

---

## Notes

- **Lighting & Image Quality:** Matching accuracy depends on camera white balance, shadows, and ambient lighting in the uploaded photo.
- **Tests:** `birla_opus_matcher/tests/test_color_math.py` and `test_matcher.py` are currently empty placeholders.
