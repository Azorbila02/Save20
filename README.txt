SAVE 20 — iPhone installable app starter

WHAT IT DOES
- Records daily earnings in GH₵ and calculates 20% savings / 80% remaining.
- Stores entries in IndexedDB on the device, so closing Safari or restarting the iPhone does not clear them.
- Shows total saved, total earned, monthly savings, goal progress and dated history.
- Lets you edit/delete entries and export/restore a JSON backup.
- Works offline after the first successful load.

IMPORTANT
- Data is stored on this iPhone/browser profile, not in a cloud account. If website data is cleared or the app is removed, local records may be lost. Use Backup regularly.
- This starter does not yet send its own scheduled 7 PM push notification. iOS web push requires a push server and permission from a Home Screen web app. Keep your existing 7 PM SAVE 20 reminder active until that is added.
- It is an installable web app (PWA), not yet an App Store native app.

HOW TO PUBLISH
1. Upload all files in this folder to a static HTTPS host such as GitHub Pages or Netlify.
2. Open the published HTTPS address in Safari on your iPhone.
3. Tap Share > Add to Home Screen. Enable "Open as Web App" if shown, then tap Add.
4. Open SAVE 20 from the Home Screen and enter your earnings.

BACKUP
Tap Backup inside the app to save save20-backup.json somewhere safe. Use Restore backup to import it later.

NEXT UPGRADE
For cross-device cloud sync and dependable 7 PM notifications, connect a secure backend and push-notification service. For an App Store release, a native iOS build can be made in the cloud without owning a Mac, but Apple Developer Program membership is currently USD 99/year.
