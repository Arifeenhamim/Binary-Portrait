01 Binary Portrait

Turn any photo into a living portrait made of binary digits (0s and 1s). The digits type themselves onto the screen, grow into a face, then blink and follow your cursor with their eyes.

Everything runs in your browser. Your photo is never uploaded anywhere.

<!-- Add a screenshot or GIF here once you have one: --> <!-- ![Demo](assets/demo.gif) -->
✨ Features
Binary rendering: each part of the photo becomes a 0 or 1, and digit size follows brightness
Typing intro animation: digits appear in sequence and "pop" in with an ease-back effect
Eye-tracking: the irises and a slight head turn follow your mouse (or finger on touch screens)
Natural blinking: random blinks, sometimes double blinks, with eyelash shading
Idle wandering: when you stop moving the cursor, the eyes look around on their own
Colour or matrix-green mode: keep the photo's colours or switch to a classic green terminal look
Adjustable detail: 50–200 columns of digits
Save as PNG: export the current frame
Private: no server and no tracking; the image stays in the browser
Zero dependencies: one self-contained HTML file with plain JavaScript and Canvas 2D
🚀 Getting Started
Run locally

No build step and no install. Either:

bash
# Option 1: just open the file
open index.html            # macOS
start index.html           # Windows
xdg-open index.html        # Linux

# Option 2: serve it (recommended)
python -m http.server 8000
# then visit http://localhost:8000
Live demo (GitHub Pages)
Push this repo to GitHub.
Go to Settings → Pages.
Under Source, choose Deploy from a branch, then select main and / (root).
Your site will be live at https://<your-username>.github.io/<repo-name>/.
🖱️ How to Use
Click Choose a photo, drag and drop an image, or paste one with Ctrl/Cmd + V.
Watch the digits type in and form the portrait.
Press C (or the Set eyes & chin button) and click, in order:
one eye
the other eye
the chin
Blinking and eye-tracking switch on. Move your cursor around.

Tip: Front-facing photos with clearly visible eyes and a plain background work best.

Keyboard shortcuts
Key	Action
C	Calibrate (set eyes & chin)
B	Blink manually
R	Replay the intro animation
H	Hide / show the toolbar
Toolbar
Control	What it does
New photo	Load a different image
Set eyes & chin	Start calibration
Detail slider	Number of digit columns (50–200)
Colour: on/off	Toggle photo colours / green matrix style
Save PNG	Download the current frame
Replay intro	Restart the typing animation
🧠 How It Works
Sampling: the photo is drawn onto a hidden, supersampled canvas, and its pixels are read once.
Grid: the screen is divided into a grid of cells about twice as tall as they are wide, so they suit monospace digits.
Brightness to size: each cell's luminance sets the size of its digit. Very dark cells are skipped, which makes the background disappear.
Warping, not redrawing: for the face animation, each cell's sampling point is moved instead of the image itself:
Head turn: a small shift inside an elliptical face region, weighted by smoothstep
Iris movement: a stronger shift inside each eye ellipse, toward the gaze direction
Eyelids: during a blink, cells inside the eye sample skin from just above it, and a darker "lash" line is drawn at the lid edge
Batching: digits are grouped into 18 size buckets so the canvas font changes only 18 times per frame, which keeps rendering at about 30 FPS.
📁 Project Structure
binary-portrait/
├── index.html      # the entire app (HTML + CSS + JS)
├── README.md
├── LICENSE
└── assets/
    └── demo.gif    # screenshot / demo for the README (optional)
🌐 Browser Support

Works in any modern browser with Canvas 2D support (Chrome, Edge, Firefox, Safari). Touch devices are supported for eye-tracking.

📜 License

Released under the MIT License.

👤 Author

Sultanul Arifeen Hamim Lecturer, Department of Computer Science, American International University-Bangladesh (AIUB)
