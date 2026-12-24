GUEST ROOM PLANNER — INSTALLATION GUIDE

WHAT'S INCLUDED
- Four-room booking calendar and register
- Guest name, GR/room number (1–4), check-in/check-out dates, ETA, ETD and notes
- Inclusive booked-date count and clash prevention (both check-in and check-out dates count as booked)
- Date-range availability checker
- Tap any calendar date to see that day’s guest bookings and the booked/available status of all four rooms
- Edit/cancel bookings from the Bookings register and search guests
- JSON backup/restore and CSV export
- Offline app shell after first successful visit

PUBLISH FREE USING GITHUB PAGES
1. On your iPhone or a computer, create/sign in to a GitHub account at https://github.com
2. Create a NEW repository. Name it: guest-room-planner
3. If asked about visibility, choose Public (GitHub Pages free hosting works with a public repository).
4. Upload the contents of this ZIP (not the ZIP itself): index.html, manifest.webmanifest, service-worker.js, the icons folder and this README.
5. In the repository, open Settings > Pages.
6. Under Build and deployment, choose Deploy from a branch. Select branch main and folder /(root), then Save.
7. Wait for GitHub to publish. Your address will look like:
   https://YOUR-GITHUB-USERNAME.github.io/guest-room-planner/
   Use the exact link shown by GitHub Pages.

ADD TO YOUR IPHONE 17 PRO
1. Open the published https:// link in Safari (not inside another app's browser).
2. Tap Share (square with upward arrow).
3. Choose Add to Home Screen.
4. Turn on Open as Web App if that option appears, then tap Add.
5. Open Guest Room Planner from its new Home Screen icon.

USING IT
- Calendar: browse months; tap any date to see the bookings and room status for that date. Calendar taps do not open the editor.
- Add booking: enter guest, GR number, check-in date and ETA, check-out date and ETD. Times are optional.
- Check-out date is counted as booked. A room cannot be assigned to another booking on the same check-out date. The booked-date count includes both the check-in and check-out dates.
- Availability: enter a date range to see which rooms are free.
- Bookings: search, edit or cancel existing entries.
- Backup: download a JSON backup regularly. CSV is for viewing the register in spreadsheet apps.
- Restore: select a previous JSON backup. Restore replaces the bookings currently on this iPhone.

IMPORTANT DATA NOTE
Bookings are stored locally in this browser on this iPhone using IndexedDB. They are not uploaded to GitHub or synced to other devices. Do not clear Safari website data for this site unless you have a backup. Keep JSON backups in Files/iCloud Drive or another safe place. If you change phones, install the app and restore your JSON backup.

PRIVACY
The app does not include analytics, advertising, accounts, or a booking server. GitHub hosts the app files; guest booking records remain in the browser's local database on your device.
