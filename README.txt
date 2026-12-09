GymFlow V4 — local-first update

What's new:
- Strength exercises grouped by muscle; Legs B Smith squats and hip thrusts together.
- Squats removed from warm-up; side planks replaced by side-lying leg raises.
- Mat exercises presented round by round, with forearm plank last when included.
- Timed plank duration calculated from actual Start to Stop.
- Edit completed sets in the active session and workout history.
- Previous set values and estimated one-rep maximum displayed; offline rule-based Coach tab.

Important: The Coach tab is NOT a hosted generative AI agent. Cloud sync, Apple Health, and Google Health are NOT connected. Those require additional secure backend/native integration and account setup.

Data safety:
- Existing GymFlow V3 localStorage key gymflow_v2 is reused; records are not reset by the code.
- Before updating your live app, export a backup from V3 History and keep it safe.
- Do not clear Safari/Home Screen web-app data or uninstall the old app until verifying V4.
- On a different device or browser storage partition, open V4 History > Import backup and select your exported JSON.
- DO NOT upload personal backup JSON to your public GitHub repository. It is private workout history.
- Import replaces current local data, so export first if the destination has existing records.
- If a workout is currently active, finish it before deploying: changing exercise order affects set indices.

Deployment: upload index.html, sw.js, manifest.webmanifest, and icons/ contents to GitHub Pages repo root. Test the app, History, and backups before relying on it.

Illustrations: 71 compact SVG files in exercise-art/. Tap an exercise illustration to enlarge. These are simplified diagrams, not precise movement instructions.
When deploying, upload the ENTIRE exercise-art folder along with the other app files.
