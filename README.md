# Worker Register

A single-page web app for worker details. Names, photos and Aadhaar files are stored in a folder called "Worker Register" in the signed-in person's own Google Drive. There is no server. The whole app is `index.html`.

## Put it on GitHub Pages

1. Create a repository on GitHub. A private repository works if your plan allows Pages for it.
2. Upload `index.html` and this `README.md` to the repository root.
3. Open Settings > Pages. Under "Build and deployment" choose "Deploy from a branch", select the `main` branch and the `/ (root)` folder, then save.
4. After a minute the site is live at `https://<your-github-name>.github.io/<repository-name>/`.

## Allow that address in Google

The Google sign-in only works from addresses you list.

1. Open Google Cloud Console > APIs and Services > Credentials and open the OAuth client whose ID is in `index.html`. It must be of type "Web application".
2. Under "Authorized JavaScript origins" add `https://<your-github-name>.github.io` (no path, no trailing slash). Add `http://localhost:8000` too if you want to test locally.
3. Open APIs and Services > Library and enable "Google Drive API" for the same project.
4. Open OAuth consent screen. While the app is in "Testing" status, add every Google account that will use it under "Test users". Test users see a warning screen the first time. Choose Continue.

The app asks only for the `drive.file` permission. That lets it see only the files it created itself, never the rest of your Drive.

## How the data is stored

- `Worker Register/workers.json` holds all worker details and small photo thumbnails.
- Each full photo and each Aadhaar file is a separate file in the same folder.
- Anyone who can open that Drive folder can read the Aadhaar files. Do not share the folder.
- Use the "Drive and backup" tab to save a full backup file or restore one.

## Notes

- Two people editing at the same time can overwrite each other. The last save wins. Use "Reload from Drive" to pick up changes made elsewhere.
- Sign-in lasts about an hour. If a save fails after that, sign out on the Drive tab, sign in again and save once more.
