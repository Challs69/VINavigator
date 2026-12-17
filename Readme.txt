Current Functionality
•	100% Free & Browser-Based: Runs entirely inside a mobile web browser using html5-qrcode, the built-in Web Speech API (listening + speaking), and BarcodeDetector—no paid APIs, servers, or app installs required.
•	High-Contrast, Accessible UI: Full-screen black background with bright yellow text and a single "Tap on screen to start listening" entry point to satisfy mobile browser audio/mic permissions.
•	Continuous Voice Commands (Work Anytime):
o	"Start my camera" — Opens the rear camera and announces "Camera started."
o	"Don't start camera" — Keeps the camera off and announces "Camera not started."
o	"Stop my camera" — Closes the camera and announces "Camera stopped."
o	"Stop listening" — Pauses speech recognition until you tap the screen again.
o	"Guide me" — Starts finding your current QR code (or asks where you want to go if your location is already known).
o	"I have done walking" — Triggers camera-movement guidance if you've walked the steps but haven't scanned the next QR code yet.
•	QR-Seeking Assistant (Directional Guidance): When searching for a QR code, NaVI detects whether the code is off to your left, right, or ahead but too far, and tells you to turn, move closer, or move your camera slowly if nothing is visible.
•	Active Navigation Task Memory: Tracks your finalDestination, current step, and next expectedQR in the background (with a small task badge on screen).
•	Mid-Route Checkpoint Verification: Supports multi-leg routes like Entrance → Corridor → Kitchen. Scanning the hidden midpoint (corridor) silently verifies you're on track and automatically speaks the next instruction.
•	Wrong-Checkpoint & Cooldown Protection: Warns you if you accidentally scan an unexpected room mid-task, vibrates on every valid scan, and uses a 4-second cooldown so the same QR code isn't repeated nonstop.
How to Use NaVI (Step-by-Step Guide)
1.	Open the App (Over HTTPS): Launch your hosted index.html on Chrome (Android) or Safari (iOS) over https:// (or localhost).
2.	Start Listening: Tap anywhere on the screen once to unlock voice and mic. NaVI will ask: "Do you wanna start camera?"
3.	Turn On the Camera: Say "Start my camera." Once you hear "Camera started," hold your phone upright pointing forward at chest height.
4.	Start Navigation: Say "Guide me."
o	If your location isn't known yet, NaVI will search for a QR code and guide you ("left," "right," "move closer," or "try moving your camera around slowly").
o	Once scanned, it vibrates and says "You are in [location]. Where do you wanna go?"
5.	Choose a Destination: Speak the room name (e.g., "Kitchen" or "Toilet"). NaVI starts the task and reads out the first step.
6.	Follow Checkpoints to Your Goal:
o	Walk the given steps. When you pass a mid-route QR code (like corridor), NaVI verifies it silently and gives the next turn.
o	If you finish walking and no QR code has scanned yet, say "I have done walking" and slowly pan your camera until it catches the code.
o	Scanning the final destination QR confirms "You have reached [destination]." and clears the task.
7.	Pause Anytime: Say "Stop my camera" to turn off the video feed, or "Stop listening" to pause the mic (tap the screen whenever you're ready to resume).
