# KhubaibOS — portfolio

A desktop-OS-style portfolio for Muhammad Khubaib Imtiaz. Plain HTML/CSS/JS with no build step.

## Files
- `index.html`: the whole site. All content is in the **DATA** block at the top of the `<script>`:
  `ME`, `EXP`, `PROJECTS`, `SKILLS`, `PLUGINS`, `REVIEWS`, `ARTICLES`, `CONFIG`.
- `resume.pdf`: the original resume (Resume app → "Original PDF", plus download).
- `og-image.png`: the 1200×630 preview image used when the link is shared on LinkedIn, WhatsApp or X.

## Before you deploy, set `CONFIG` (top of the script)
| Setting | What it does |
|---|---|
| `siteUrl` | Your live URL. Also update the `og:image` meta tag in `<head>` if it isn't `https://khubaibkhan4.github.io`. |
| `formspreeId` | Create a free form at formspree.io and paste its ID. Mail messages then go straight to your inbox; without it, Mail opens the visitor's email app. |
| `plausibleDomain` | Optional privacy-friendly analytics (plausible.io). Leave empty to disable. |

## Adding LinkedIn recommendations
Add entries to `REVIEWS` with `src:'LinkedIn'` (an example is commented in the code). They appear in the Reviews app and the Recruiter view.

## Run locally
```bash
python3 -m http.server 5178
```
Then open http://localhost:5178. The one-page recruiter version is at http://localhost:5178/?view=simple

## Deploy (GitHub Pages)
1. Create a repo named `KhubaibKhan4.github.io` and push these files to `main`.
2. The site goes live at https://khubaibkhan4.github.io
3. Optional custom domain: add a `CNAME` file containing e.g. `khubaib.dev` and point the domain's DNS to GitHub Pages.

## Apps
About · Projects (with case studies) · Plugins (JetBrains, live download counts) · Career · Reviews (Upwork) · Articles (Medium) · Emulator (Portfolio / GitHub / LinkedIn screens) · Terminal · Resume · Ask Khubaib (chat) · Mail · GitHub · LinkedIn · Skill Monitor · Bug Hunt (mini game) · Settings (time-of-day wallpaper) · Trash
