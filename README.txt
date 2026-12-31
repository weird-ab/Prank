GITHUB PAGES & CLOUDFLARE PAGES SETUP GUIDE

1. FOLDER STRUCTURE:
   - index.html        (Main birthday card webpage)
   - music/            (Folder where your audio files live)
     └── birthday.wav  (Pre-boosted test audio included)

2. ADD YOUR OWN 10-15 SECOND AUDIO:
   - Put your .mp3 or .wav file inside the 'music' folder (e.g., music/prank.mp3).
   - Open 'index.html' in Notepad and change:
     const audioFile = "./music/birthday.wav";
     to:
     const audioFile = "./music/prank.mp3";

3. MAXIMUM LOUDNESS ENGINE:
   - Local Testing (double-clicking index.html): Plays at 100% browser volume (1.0).
   - Live Hosting (GitHub Pages / Cloudflare Pages): Automatically engages a 10x Web Audio API GainNode amplifier (BOOST_MULTIPLIER = 10.0) for maximum speaker output.

4. DEPLOY TO GITHUB PAGES:
   - Create a public repository on GitHub.
   - Upload BOTH 'index.html' and the 'music' folder (keeping the folder intact).
   - Go to Settings -> Pages -> Branch: 'main' -> Save.
