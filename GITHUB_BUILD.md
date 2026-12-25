# Build the Android APK online (free, no Android tools on your laptop)

GitHub will build the game for you on its own computers. You only need a web browser.

## 1. Make a free GitHub account
Go to https://github.com , click **Sign up**, and follow the steps (email, password, a username).
Verify your email when GitHub asks.

## 2. Make a repository (a folder online)
1. Click the **+** at the top right > **New repository**.
2. Name: `pitchlife`. Choose **Private** (only you can see it; private repositories get free build minutes too).
3. Do **not** tick "Add a README". Click **Create repository**.

## 3. Upload the game
1. On your laptop, unzip `PitchLife Godot v0.9.2.zip`. Open the folder `pitchlife_godot`.
2. On the new repository page click **uploading an existing file**.
3. Select **everything inside** the `pitchlife_godot` folder (Ctrl+A) and drag it into the browser window. The folders
   `data`, `scenes`, `scripts` and `tests` must go up as folders, and `project.godot` must sit at the top level.
   (If your browser skips the hidden `.github` folder, that is fine: step 4 adds it.)
4. Wait until all the files show, then click **Commit changes**.

## 4. Add the build recipe (only if `.github` did not upload)
1. In the repository click **Add file > Create new file**.
2. In the name box type exactly: `.github/workflows/android.yml`
   (typing the slashes makes the folders).
3. Open the file `.github/workflows/android.yml` from the unzipped folder in Notepad, copy everything, and paste it in.
4. Click **Commit changes**.

## 5. Run the build
1. Click the **Actions** tab. If GitHub asks, click "I understand my workflows, enable them".
2. Click **Build Android APK** on the left, then **Run workflow** > **Run workflow**.
3. Wait about 10 to 15 minutes. A green tick means it worked, a red cross means something broke:
   click the failed step, copy the last 20 lines of red text, and send them to me.
4. Click the finished run and scroll down to **Artifacts**. Download **PitchLife-apk** (a zip), unzip it, and you have
   `PitchLife.apk`.

## 6. Put it on your phone
Send the APK to your phone (WhatsApp to yourself, Google Drive, or a USB cable), open it, and allow installing from
that source when Android asks. It is a debug build for testing, which is fine for you and friends.

Every time I send you a new version, upload the new files over the old ones (step 3) and run the build again.
