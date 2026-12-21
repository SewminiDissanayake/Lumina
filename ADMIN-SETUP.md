# Lumina admin: setup guide

The website reads its text, photos, films and links from the `content/` folder.
Pages CMS gives the client a simple form to edit those files, with no coding.

## One-time setup (Sew)

1. Upload the whole `lumina-website` folder to a GitHub repository.
   Include the hidden file `.pages.yml`.
2. Turn on GitHub Pages: repository > Settings > Pages > Deploy from branch > `main` / root.
3. Go to https://app.pagescms.org and sign in with GitHub.
4. Install the Pages CMS app on the repository when it asks, then open the repository.
   The sidebar shows: Contact and social links, Hero and About text, Services,
   Films, Photography, Drone footage, Packages, FAQ, Client reviews, Behind the scenes.
5. Invite the client: open the project > Collaborators > invite by email.
   He does not need a GitHub account.

## How the client edits (Kalana)

1. Open `yourdomain/admin` (or https://app.pagescms.org) and sign in with the emailed link.
2. Pick a section in the sidebar, change it, and press **Save**.
3. The live site updates in about 1 to 2 minutes. Refresh the page to see it.

## Tips

- **Photos:** upload in the Photo field. Resize to about 2000px on the long side
  and under 1 MB first, so the site stays fast.
- **Videos:** paste a **YouTube link**. GitHub limits files to 100 MB,
  so big video files should not be uploaded.
- **Reviews:** only real words from real clients, with their permission.
  The reviews section stays hidden while it is empty.
- **FAQ:** turn off "Show sample answers note" once the answers are checked.
- Everything can be undone: every save is kept in the GitHub history.
