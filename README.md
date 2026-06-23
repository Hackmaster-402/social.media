# Sociogram — Single-File Social Media App

## ⚠️ Why you got the GitHub Pages 404

GitHub Pages needs **`index.html` at the ROOT of your repository** (not inside a zip, not inside a folder).

The error "For root URLs you must provide an index.html file" means GitHub looked at your repo root and did not find `index.html` there.

## ✅ Correct upload steps (do EXACTLY this)

1. **Extract this zip file on your computer first.** You should see two files: `index.html` and `README.md`.
2. Create a new GitHub repository (e.g. `sociogram`). Make it **Public**.
3. Click **Add file → Upload files**.
4. Drag **`index.html`** (the file itself, NOT the zip, NOT a folder) into the upload area.
5. Click **Commit changes**.
6. Go to **Settings → Pages**.
7. Under **Source**, choose **Deploy from a branch**.
8. Branch: **`main`**, Folder: **`/ (root)`**. Click **Save**.
9. Wait ~1 minute. Refresh the Pages settings page — you'll see:
   `Your site is live at https://<your-username>.github.io/<repo-name>/`
10. Open that link. The app loads. ✅

## Common mistakes that cause 404

- ❌ Uploaded the `.zip` file instead of extracting it first.
- ❌ Uploaded a folder named `sociogram-app` so the file ends up at `/sociogram-app/index.html` instead of `/index.html`.
- ❌ Selected `/docs` folder in Pages settings instead of `/ (root)`.
- ❌ Repo is Private (Pages requires Public on free accounts).
- ❌ Filename is `Index.html` or `index.HTML` — must be lowercase `index.html`.

## Running locally (no GitHub needed)

Just **double-click `index.html`** — it opens in your browser and works fully.

## Demo login

- Email: `alice@demo.com`
- Password: `demo1234`

Or click **Sign up** to create a new account. All data is saved in your browser's localStorage.

## Features

Auth · Profiles (avatar, cover, bio) · Posts with images · Likes · Comments · Hashtags · @Mentions · Follow/Unfollow · Notifications · Search · Explore · Dark mode · Edit/Delete posts · Edit profile
