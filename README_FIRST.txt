RICSTATE ANDROID APP — PHONE-ONLY CLOUD BUILD

This is an Android Studio source project with a GitHub Actions workflow to build the APK in the cloud.
It is not itself a compiled APK.

BUILD USING ONLY YOUR PHONE (free GitHub account required):
1. Download this ZIP and extract it in Samsung My Files.
2. In Chrome, open https://github.com and sign in or create a free account.
3. Create a NEW PUBLIC repository named ricstate-android. Public repositories get free GitHub Actions minutes.
4. Open the new repository. Choose Add file > Upload files.
5. Upload the CONTENTS of the extracted RICSTATE_Android_Project folder (including the hidden .github folder). If the mobile site hides .github, switch Chrome to Desktop site.
6. Commit the files to the main branch.
7. Open the repository's Actions tab. Select "Build RICSTATE APK" if shown, or open the latest workflow run.
8. Wait for the workflow to finish successfully.
9. Under Artifacts, download "RICSTATE-APK". Extract the downloaded artifact ZIP to get app-debug.apk.
10. Tap app-debug.apk to install. Android may ask to allow installs from Chrome or My Files.

If the workflow does not appear automatically:
- Actions > Build RICSTATE APK > Run workflow.

APP:
- Offline order entry, editing, deletion and search
- Customer phone and delivery address
- Item, colour, size, quantity and price
- Payment method/status
- Courier and tracking number
- Order status and sales overview
- CSV import/export

IMPORTANT DATA NOTE:
Orders are stored locally inside the app on this phone. Export CSV backups regularly.
No subscription or paid hosting is needed for this build path. GitHub public repositories and their standard included Actions usage are free within GitHub's current usage limits.
