# Mapengo Innovations: GitHub organisation setup

Do the steps in order. Everything you paste is in a code block. Menu names are as GitHub shows them at the time of writing; GitHub occasionally renames menus, so if one is missing, use the search box at the top of the settings sidebar.

## What is in this package

| Folder | What it is |
|---|---|
| `dot-github-repo/` | The complete contents of your `.github` repository: profile README, all SVG artwork (dark and light), security/support/contributing defaults |
| `upload-only-png/` | Two PNG files used ONLY for upload boxes that refuse SVG (see "Why two PNGs" below). Never used in any README |

## Step 1. Create the organisation

1. Sign in to GitHub with your personal account.
2. Click **+** (top right) > **New organization**.
3. Choose the **Free** plan.
4. **Organization account name** (this becomes `github.com/<handle>`). Try, in this order, until one is free: `mapengo`, `mapengo-innovations`, `mapengoinnovations`, `mapengo-za`. Write down the one you get. Call it YOUR-HANDLE.
5. **Contact email:** `info@MapengoInnovations.co.za`
6. **This organization belongs to:** **A business or institution**, and in the box that appears type `Mapengo Innovations`.
7. Complete the captcha, accept the terms, click **Next**, then skip the "invite members" step.

## Step 2. Fill in the organisation profile

Go to your org page > **Settings** > **Profile** (first page). Fill in exactly:

| Field | Paste / upload |
|---|---|
| Organization display name | `Mapengo Innovations` |
| Email (will be public) | `info@MapengoInnovations.co.za` |
| Description | `Software engineering company in Johannesburg. We build the systems businesses run on: web, mobile and the systems behind them.` (126 of 160 characters) |
| URL | `https://www.mapengoinnovations.co.za` |
| X (Twitter) username | Only if you own it. Your site data lists `mapengotech`. Leave blank if that account does not exist yet |
| Location | `Johannesburg, South Africa` |
| Profile picture | Upload `upload-only-png/org-avatar-2048.png` (see "Why two PNGs") |

Click **Update profile**.

> GitHub organisations have **no banner/background image** setting. The banner lives inside the profile README (Step 4). That is what Supabase and similar companies do too.

## Step 3. Create the `.github` repository

1. **+** > **New repository**.
2. **Owner:** Mapengo Innovations (the organisation, not your personal account).
3. **Repository name:** `.github` (exactly, with the dot).
4. **Description:** `Organisation profile and default community files for Mapengo Innovations`
5. **Visibility: Public.** It must be public or nobody can see the profile README.
6. Leave "Add a README" unticked. Click **Create repository**.

## Step 4. Set your handle, then upload

Open `dot-github-repo/profile/README.md` in any editor (VS Code, Notepad) and use Find and Replace (Ctrl+H):

- Find: `YOUR-ORG-HANDLE`
- Replace with: your real handle from Step 1 (for example `mapengo`)
- Replace All, save.

(Or send me the handle and I will give you the finished files.)

Then upload. **Option A, browser:** in the new repo click **Add file > Upload files**, open `dot-github-repo`, select everything inside it (the folders `profile` and `brand` plus the four `.md` files) and drag them into the page. Commit message: `Add organisation profile`. Click **Commit changes**.

**Option B, terminal:**

```bash
cd dot-github-repo
git init -b main
git add .
git commit -m "Add organisation profile"
git remote add origin https://github.com/YOUR-HANDLE/.github.git
git push -u origin main
```

Open `https://github.com/YOUR-HANDLE`. The README appears at the top of the organisation page. Check it once in dark mode and once in light mode (GitHub profile menu > Appearance).

## Step 5. Lock the organisation down (do this before any client repo exists)

Org **Settings**:

1. **Authentication security** > tick **Require two-factor authentication for everyone in your organization**.
2. **Member privileges** > **Base permissions** = **No permission**.
3. **Member privileges** > **Repository creation**: tick **Private** only, untick **Public**. Then every client repo is private by default and a public repo is a deliberate decision.
4. **Member privileges**: untick **Allow forking of private repositories**.
5. **Verified and approved domains** > **Add a domain** > `mapengoinnovations.co.za`. GitHub shows a DNS TXT record (a host name starting `_github-challenge-` and a value). Add it at your domain provider's DNS page, wait a few minutes, click **Verify**. You get the **Verified** badge on the profile.
6. After verifying, go back to **Settings > Profile** and confirm the public email is still `info@MapengoInnovations.co.za`.

## Step 6. Repository standard (use for every repo from now on)

- **Name:** lowercase, hyphenated, descriptive, e.g. `client-name-portal` (private) or `engineering-standards` (public). Never `test` or `testing`.
- **Description:** one line, no full stop, says what it is.
- **Private** for all client work. Public only when you deliberately choose it.
- For public repos: Settings > **Social preview** > upload `upload-only-png/social-preview-2560x1280.png` (or a variant), add **Topics**, add a LICENSE, and a README in the same style as the profile.

## Step 7. Your existing website repo

Your uploaded repo is called `testing`. Before you move it into the organisation:

1. Rename it: repo **Settings > General > Repository name**, e.g. `mapengoinnovations-website`.
2. Move it: **Settings > Danger Zone > Transfer ownership** > the organisation.
3. Keep it **Private** unless you choose to open-source the website.
4. In `assets/data/site.json`, the `social.github` value points at a personal repo (`Nhlobo/frontend-ecommerce`). Replace it with `https://github.com/YOUR-HANDLE` and link the same address from the site footer.
5. `.github/workflows/deploy.yml` deploys to GitHub Pages. Pages from a private repo needs a paid plan. If your site is hosted elsewhere, delete that file so failed runs do not show up.
6. The repo's own `README.md` still describes a folder called `testing/` and uses a pasted screenshot. When you are ready I will rewrite it to match the profile.

## Why two PNGs

You asked for SVG only, and every image in the README, the banner, the cards and the buttons is SVG. SVG is vector: it has no pixel resolution, so it is sharp at any size, including 8K and 16K screens, and the file stays small. GitHub's **profile picture upload** and **social preview upload** only accept PNG, JPG or GIF, so those two uploads cannot be SVG. I supplied them as large renders of the same vector artwork (2048 px and 2560 x 1280 px, far above what GitHub displays), used for upload only. The master vectors are `brand/avatar.svg` and `brand/social-preview.svg`.

## Next

LinkedIn company page, same format. Tell me when you are ready.
