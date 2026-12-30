# Lumina admin: setup guide

The website reads its text, photos, films, prices and drone places from the `content/` folder.
The editor at **/admin** (for example `https://sewminidissanayake.github.io/Lumina/admin/`) edits those
files through GitHub, using a GitHub access token.

## 1. Create a token (Sew, once a year)

1. GitHub > your photo (top right) > **Settings** > **Developer settings** (bottom left)
2. **Personal access tokens** > **Fine-grained tokens** > **Generate new token**
3. Token name: `Lumina editor`. Expiration: **1 year** (set a reminder to renew it).
4. Repository access: **Only select repositories** > **Lumina**
5. Permissions > Repository permissions > **Contents: Read and write**. Leave everything else as it is.
6. **Generate token** and copy it (it starts with `github_pat_`). GitHub shows it only once.

## 2. Sign in to the editor

**First time on a device**
1. Open `/admin` on the live site.
2. Paste the token and create a **secret code** (at least 6 characters), then type it again.
3. Click **Open editor**. The token is saved on this device, locked with the secret code.

**Every time after that**
- Open `/admin` and type only the **secret code**.
- After 5 wrong tries, the saved token is removed for safety. Paste the token again and make a new secret code.
- **Sign out** locks the editor again. **Use a different token** removes the saved token from this device.
- Forgot the secret code? Click **Use a different token**, paste the token, and create a new code.

## 3. Give Kalana access

Send him the token privately (in person, or a private message you delete afterwards).
Never post it in a group, an email to others, or inside any file in the repo.
If it is ever shared by mistake, delete it on GitHub (same page as step 1) and make a new one.

## Editing

- Pick a section on the left, edit, and press **Save changes** (or Ctrl + S).
- The live site updates in about 1 to 2 minutes.
- **Photos** are resized automatically (max 2000px) before upload, so the site stays fast.
- **Photo shoots:** in Photography, one item is one shoot. "Cover photo" shows in the box on the website. "All photos from this shoot"
  opens as a lookbook page: choose many JPG photos at once, use the arrows to change the order (the first one is the biggest). PSD files don't work.
- **Quote:** optional. Your own words, or a real client's words with their permission. If it is empty, nothing shows.
- **Samples:** delete the sample shoots and films you don't need. Empty categories disappear by themselves.
- **Videos:** paste a **YouTube link**. Big video files should not go to GitHub.
- **Drone places:** "Map location" comes from Google Maps: right-click the place, click the numbers at the top to copy them, paste.
- **Reviews:** only real words from real clients, with their permission.
- Every save is kept in the GitHub history, so any mistake can be undone.
