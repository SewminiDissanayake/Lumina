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

1. Open `/admin` on the live site.
2. Paste the token, keep "Keep me signed in on this device" ticked, and click **Open editor**.

## 3. Give Kalana access

Send him the token privately (in person, or a private message you delete afterwards).
Never post it in a group, an email to others, or inside any file in the repo.
If it is ever shared by mistake, delete it on GitHub (same page as step 1) and make a new one.

## Editing

- Pick a section on the left, edit, and press **Save changes** (or Ctrl + S).
- The live site updates in about 1 to 2 minutes.
- **Photos** are resized automatically (max 2000px) before upload, so the site stays fast.
- **Videos:** paste a **YouTube link**. Big video files should not go to GitHub.
- **Drone places:** "Map location" comes from Google Maps: right-click the place, click the numbers at the top to copy them, paste.
- **Reviews:** only real words from real clients, with their permission.
- Every save is kept in the GitHub history, so any mistake can be undone.
