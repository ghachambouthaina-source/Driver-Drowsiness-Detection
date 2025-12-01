# TODO: Client-Side Driver Drowsiness WebApp Migration

## Steps from Approved Plan:

- [ ] Step 1: Prepare static directory and move alert.wav to static/alert.wav for browser access.
- [ ] Step 2: Simplify app.py - Remove all OpenCV/MediaPipe imports and server-side detection logic. Update routes to serve static index.html properly. Ensure static files are served.
- [ ] Step 3: Update style.css - Add styles for video player, canvas overlay, status text, controls, and responsive/fullscreen layout.
- [ ] Step 4: Transform index.html - Convert to full monitoring page. Add video element for camera, canvas for landmarks overlay, buttons (start/stop), MediaPipe FaceMesh JS via CDN, JavaScript for getUserMedia, face mesh processing, EAR calculation (mirroring Python logic), drowsy detection, visual alerts, and audio playback using alert.wav.
- [ ] Step 5: Test the implementation - Run `python app.py`, open http://localhost:5000, grant camera permission, verify real-time detection, EAR-based alerts (visual + sound), no server blocking.
- [ ] Step 6: Cleanup - Update README.txt if needed, kill unnecessary terminals, confirm no server-side CV deps required.

**Next Step:** Proceed with Step 1.
