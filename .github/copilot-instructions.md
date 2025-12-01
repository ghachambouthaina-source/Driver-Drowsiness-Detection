# Driver Drowsiness WebApp - AI Agent Instructions

## Project Overview
A real-time driver drowsiness detection system using **browser-based client-side processing**. The app uses MediaPipe FaceMesh to detect facial landmarks, calculates Eye Aspect Ratio (EAR) to identify drowsiness, and triggers audio/visual alerts when detected. This is NOT a server-side CV application—all processing happens in the browser.

## Architecture

### Technology Stack
- **Backend**: Flask (minimal—only serves static files and renders templates)
- **Frontend**: Vanilla JavaScript + MediaPipe JS libraries (CDN)
- **Detection Algorithm**: Eye Aspect Ratio (EAR) from facial landmarks
- **Styling**: CSS (custom, in `static/` and root `style.css`)

### File Organization
```
app.py                    # Flask app—only 2 routes, serves index.html
templates/index.html      # Full monitoring page with all JS logic
static/                   # Static assets (CSS, alert.wav)
  ├─ style.css
  └─ alert.wav           # Alert sound file (referenced in JS)
```

## Key Architectural Decision: Client-Side Detection

The app has been migrated from **server-side OpenCV** to **client-side browser processing**. This means:
- **No server-side vision processing**: Flask does NOT import cv2 or MediaPipe Python libraries
- **All detection logic lives in `templates/index.html`**: JavaScript handles camera, face mesh, EAR calculation, and drowsiness logic
- **Minimal Flask role**: `app.py` is purely a static file server; routes just render `index.html`
- **MediaPipe loaded via CDN**: FaceMesh, CameraUtils, and DrawingUtils come from jsDelivr CDN

## Core Algorithm: Eye Aspect Ratio (EAR)

**Location**: `templates/index.html`, `eyeAspectRatio()` function

**How it works**:
1. MediaPipe FaceMesh returns 468 facial landmarks, including 6 per eye (indices in `LEFT_EYE` and `RIGHT_EYE` arrays)
2. Calculate two vertical distances (A, B) and one horizontal distance (C)
3. EAR = (A + B) / (2.0 * C)
4. If EAR < **0.25** (threshold) for **15+ consecutive frames**, trigger drowsiness alert

**Key parameters** (in `index.html`):
```javascript
const EAR_THRESHOLD = 0.25;      // Drowsiness detection threshold
const CONSEC_FRAMES = 15;         // Frames before alert triggers
```

These values are tuned for typical driving scenarios; adjust if alerts are too sensitive/lenient.

## Development Workflow

### Local Setup
1. Activate the virtual environment:
   ```powershell
   & .\env\Scripts\Activate.ps1
   ```
   (or `.\.venv\Scripts\Activate.ps1` if using .venv instead)

2. Install dependencies (if needed):
   ```
   pip install flask
   ```
   MediaPipe and other CV libraries are NOT required (they're client-side now).

3. Run the Flask server:
   ```
   python app.py
   ```
   Server runs at `http://127.0.0.1:5000/`.

4. Open browser:
   - Navigate to `http://localhost:5000/`
   - Grant camera permissions when prompted
   - Click "Start Monitoring" to begin detection

### Testing Drowsiness Detection
- The system detects drowsiness via closed/nearly-closed eyes
- Visual feedback: status changes from "ATTENTIVE" (green) to "DROWSY" (red)
- Audio alert: `alert.wav` plays when drowsiness is confirmed
- Frame counter: Only triggers after 15 consecutive frames below EAR threshold (prevents false positives)

## Common Tasks

### Modifying Detection Logic
- **Threshold adjustment**: Edit `EAR_THRESHOLD` in `templates/index.html` (line ~38)
- **Sensitivity tuning**: Adjust `CONSEC_FRAMES` (currently 15) to require more/fewer frames
- **Eye indices**: Verify `LEFT_EYE` and `RIGHT_EYE` arrays match MediaPipe FaceMesh spec (468-point face model)

### Adding New Features
- **Additional alerts**: Add logic in `onResults()` function (e.g., head pose, mouth opening)
- **UI improvements**: Edit `index.html` HTML structure or `static/style.css`
- **Audio changes**: Replace `alert.wav` in `static/` and update `playAlert()` function URL

### Debugging
- **Camera not working**: Check browser console for permission errors; ensure HTTPS or localhost
- **Face not detected**: Verify lighting and camera quality; adjust `minDetectionConfidence` (line ~85)
- **False alerts**: Lower `CONSEC_FRAMES` or raise `EAR_THRESHOLD` to reduce sensitivity

## Static Asset Serving

Flask serves static files from `static/` with the path `/static/`:
- CSS: `/static/style.css` in HTML `<link>` tags
- Audio: `/static/alert.wav` referenced in JavaScript `new Audio('/static/alert.wav')`

If adding new static assets, place them in `static/` and reference with `/static/` prefix in HTML/JS.

## Dependencies & Libraries

### Browser-Side (CDN)
- `@mediapipe/face_mesh@0.4` – Face landmark detection
- `@mediapipe/camera_utils@0.3` – Camera stream handling
- `@mediapipe/drawing_utils@0.3` – Canvas drawing helpers

### Server-Side (Python)
- `Flask` – Web framework (only needed to serve static files)

**NOT required**: OpenCV, MediaPipe Python, NumPy (these were used in old server-side approach)

## Route Structure

- `GET /` → Renders `templates/index.html`
- `GET /start` → Renders `templates/index.html` (same page; `/start` route is legacy/unused in practice)

Both routes serve the same monitoring page. No API endpoints needed; all logic is client-side.

## Ongoing Refactoring: TODO Items

See `TODO.md` for migration progress. Current focus: full client-side implementation. Server-side CV dependencies should be removed (not needed anymore).

## Performance Notes

- **Frame processing**: Runs at camera frame rate (~30 FPS on modern browsers)
- **CPU usage**: Browser handles all processing; server CPU load is minimal
- **Browser compatibility**: Requires modern browser with:
  - WebRTC support (camera access)
  - Canvas API (landmark drawing)
  - ES6+ JavaScript

## Quick Tips for AI Agents

1. **Client-side first**: Any changes to detection logic go in `templates/index.html`, NOT `app.py`
2. **Test in browser**: Open DevTools console to debug; `console.log()` statements help track detection flow
3. **MediaPipe limits**: Max 1 face by default (`maxNumFaces: 1`); adjust in `faceMesh.setOptions()` if needed
4. **Landmarks are normalized**: MediaPipe returns landmarks as (0-1) coordinates relative to video dimensions; no pixel conversion needed for EAR math
5. **State management**: `monitoring` boolean controls detection pause/resume; `frameCounter` tracks consecutive low-EAR frames
