Voter Slip Printer (PWA)
========================

How to use:
1. Unzip the folder.
2. Serve the folder with a local static server OR open index.html in a Chromium browser.
   - For full PWA & Web Serial functionality, serve over HTTP(s) (you can use a simple local server like 'python -m http.server' from the folder).
3. The app is offline-capable after first load thanks to the service worker.
4. Use the search box to lookup voters by कार्ड क्र or मतदाराचे नाव.
5. To print to a thermal printer via USB/Bluetooth (if your printer exposes a serial port), use the Web Serial connect button (Chrome/Edge on desktop).
