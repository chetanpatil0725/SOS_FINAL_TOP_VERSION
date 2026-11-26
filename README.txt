SafeGuard SOS - updated GTU exhibition demo (v2)

Files:
- index.html: home page, Quick Help, dashboard, contacts, emergency history, safety tips
- people-safety.html: People Safety SOS (pick the emergency type, then press SOS)
- vehicle-emergency.html: Vehicle Emergency SOS
- script.js: SOS, countdown, siren, GPS, contacts and history logic
- style.css: shared responsive styling

Run:
1. Keep all project files in the same folder.
2. Open with a local server (recommended for browser geolocation), e.g. VS Code Live Server.
3. Add emergency contacts from the home page.
4. Use Quick Help, People Safety SOS or Vehicle Emergency SOS.

New in v2:
- Quick Help cards (Women, Child, Senior Citizen, Disaster, Earthquake) with one-tap call
- Helpline numbers grid and Safety Tips section
- Emergency siren (button on every page + banner while it is on)
- Floating "Call 112" button on every page
- SOS countdown (5 seconds, then the alert is prepared automatically)
- Emergency type picker on the People Safety page
- Alert each saved contact by WhatsApp, SMS or call
- Slightly different (deep indigo) background colours

Important limitations:
- Data is stored in browser localStorage on the same browser/device only.
- SOS alerts prepare messages for the user to send; they do not automatically dispatch emergency services.
- The siren needs one tap to start because browsers block sound until the user interacts with the page.
- Helpline numbers should be re-checked before the exhibition, because they can change.
- This is a college project demo, not a replacement for emergency services.
