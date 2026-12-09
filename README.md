# Worker Register

A single-page web app for worker details. It works without any sign-in: workers, photos and Aadhaar files are saved in the browser on the device you use. Two optional backups sit on top of that:

- **Folder on this device.** Chrome or Edge on a computer can write a backup file into a folder you choose, automatically after every change.
- **Google Drive.** After you tap "Connect Google Drive", a copy is kept in a "Worker Register" folder in your Drive, and other devices can load the same workers.

There is no server. The whole app is `index.html`.

## Put it on GitHub Pages

1. Create a repository on GitHub. A private repository works if your plan allows Pages for it.
2. Upload `index.html` and this `README.md` to the repository root.
3. Open Settings > Pages. Under "Build and deployment" choose "Deploy from a branch", select the `main` branch and the `/ (root)` folder, then save.
4. After a minute the site is live at `https://<your-github-name>.github.io/<repository-name>/`.

## Allow that address in Google (only for the Drive option)

The app runs fine without this. Do it only if you want Google Drive sync.

1. Open Google Cloud Console > APIs and Services > Credentials and open the OAuth client whose ID is in `index.html`. It must be of type "Web application".
2. Under "Authorized JavaScript origins" add `https://<your-github-name>.github.io` (no path, no trailing slash). Add `http://localhost:8000` too if you want to test locally.
3. Open APIs and Services > Library and enable "Google Drive API" for the same project.
4. Open OAuth consent screen. While the app is in "Testing" status, add every Google account that will use it under "Test users". Test users see a warning screen the first time. Choose Continue.

The app asks only for the `drive.file` permission. That lets it see only the files it created itself, never the rest of your Drive.

## How the data is stored

- **On the device:** in the browser's own storage. Clearing browser data for the site erases it, so set up a backup.
- **Folder backup:** `Worker-Register-latest.json` plus one dated copy per day. The file contains the Aadhaar files, so keep that folder private. After closing the browser, Chrome asks for folder permission again in the next session. Tap "Allow folder access" on the Backup tab.
- **Google Drive:** `Worker Register/workers.json` holds the details and small thumbnails. Each full photo and Aadhaar file is a separate file in that folder. Anyone who can open that Drive folder can read the Aadhaar files. Do not share it.
- **Backup file:** the Backup tab can also save and restore one `.json` file by hand. This works in every browser.

## Notes

- With Drive connected, each worker is compared by its last-saved time. The newer copy wins, and deletions are passed on to the other devices. Phone clocks that are wrong can make the wrong copy win.
- Google sign-in lasts about an hour. When it lapses, tap anywhere in the app or press "Sync now" and it reconnects.
- Phones: saving into a folder is not available in most mobile browsers. Use Google Drive or "Save backup file" there.
