PLATE UP: SETUP
===============
Your Firebase project (plate-up-36d9c) is already connected inside the app.
Do these steps on a computer.

1) PROTECT THE DATABASE (do this first)
   Firebase console > Build > Firestore Database > Rules tab.
   Delete everything there, paste in the whole firestore.rules file from this folder, click Publish.
   This makes braylonlarocque4@gmail.com the owner and keeps everyone's private data private.

2) PUT IT ONLINE FOR FREE (GitHub Pages)
   a. Make a free account at github.com.
   b. Click + (top right) > New repository. Name it plate-up, set it to Public, click Create repository.
   c. Click "uploading an existing file". Unzip this folder, then drag EVERYTHING inside it
      (index.html, sw.js, the js and lib folders, the icons, etc.) onto the page. Click Commit changes.
   d. In the repository: Settings > Pages > Source: Deploy from a branch > Branch: main, folder: / (root) > Save.
   e. Wait 1 to 2 minutes. Your app is live at: https://YOUR-GITHUB-NAME.github.io/plate-up/

3) LET FIREBASE ACCEPT YOUR SITE
   Firebase console > Build > Authentication > Settings tab > Authorized domains > Add domain:
   YOUR-GITHUB-NAME.github.io

4) MAKE YOUR OWNER ACCOUNT
   Open your link, tap "New here? Sign up", use braylonlarocque4@gmail.com and a strong password.
   Open the verification email, tap the link, go back and tap "I verified it, continue".
   Pick your username. You'll see the purple Owner badge and Admin tools in Settings.
   (Owner powers only turn on after the email is verified.)

5) PUT IT ON YOUR PHONE
   iPhone: open the link in Safari > Share > Add to Home Screen.
   Android: open the link in Chrome > menu > Install app.

6) OPTIONAL: ANDROID APK
   Go to pwabuilder.com, paste your link, choose Android, download the package.

UPDATING LATER
   When Claude gives you a new version, upload the changed files to the same GitHub repository
   (it replaces the old ones). People get the update the next time they open the app.

Exercise data and GIFs from ExerciseDB (exercisedb.dev): free for non-commercial use with credit.
Photos and steps from Free Exercise DB (github.com/yuhonas/free-exercise-db).
