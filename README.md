# Portfolio

A one-page portfolio: name, photo, about, contact, and tabbed lists of writing, editing and digital media with blurbs.

## Make it yours

1. Click **Use this template → Create a new repository** (top right on GitHub). Make it public.
2. In your new repo: **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**. The site goes live at `https://YOUR-USERNAME.github.io/REPO-NAME/` within a minute or two.
3. Replace `photo.jpg` with your own (square works best).

## Editing with Claude

Clone your repo and open it with Claude Code (or any Claude with GitHub access). `CLAUDE.md` tells Claude how the site is structured and which design rules to keep, so you can just say things like:

- "Change the name to … and the about line to …"
- "Add this piece to writing: [title], [publication], [year], [link], [blurb]"
- "Move the third editing entry to the top"

Then ask it to commit and push; the site updates automatically.

## Editing by hand

Everything is in `index.html`. Your content is in three lists near the bottom of the file (`writing`, `editing`, `media`). Copy an existing line and change the fields.

## Custom domain

Settings → Pages → Custom domain, then add the DNS records GitHub shows you.
