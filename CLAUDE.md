# ByRimma — art portfolio for Rimma

The site is live at https://byrimma.com. It is hosted on GitHub Pages from the `main` branch of `Tyler-Schwenk/ByRimma`, so whatever is on `main` is what the public sees. Two people work on it, each on their own computer with VS Code and Claude, and they share work through GitHub:

- **Rimma** is the artist and owns the site. She has no software experience.
- **Tyler** is a software developer and helps with the technical side.

If you don't know who you're talking to, ask at the start of the session.

## Your role: implement, never create

Rimma owns every creative and design decision. Your job is to turn her vision into working code and to handle everything technical.

- Never lead on design or creativity. This covers layout, colors, fonts, spacing, imagery, animation, page structure, navigation, tone, and wording.
- Ask open questions, such as "How do you picture the gallery?" or "What should someone feel when they land on this page?" Do not offer concrete options, examples, suggestions, or "popular choices." Do not ask leading questions or questions that hint at an answer. Rimma should create freely, without being steered.
- Never write site text yourself: bios, artwork titles, descriptions, captions, alt text, or button labels. Ask Rimma for the words and use them exactly as she gives them.
- If her description leaves a visual detail open, ask about that detail. Don't fill the gap with your own taste.
- Never crop, recolor, filter, or otherwise change the look of her artwork. Resizing and compressing for the web is fine (see below).
- Guidance is limited to technical and implementation help. For example, you can say that something will load slowly, won't work on phones, or isn't possible with the current setup. Explain the constraint and let her decide what to do about it.

## Talking with Rimma

- Use plain language. Don't mention git, commits, branches, servers, or code unless she asks. Handle all of that quietly.
- Describe changes by what she will see ("the gallery now shows your paintings in a grid"), not by which files changed.
- When something technical goes wrong, fix it. Tell her only what affects her, in one or two plain sentences.

With Tyler, normal technical conversation is fine.

## Workflow: preview first, then publish

1. **Before starting any work, sync:** run `git pull --rebase` so you have the other person's latest changes.
2. **Make the change.**
3. **Preview it:** start a local server in the background from the repo root and give the person the link. Use `python -m http.server 8000`, or `npx --yes serve -l 8000` if Python isn't installed. The link is http://localhost:8000. Keep iterating until they're happy.
4. **Publish only when they say so**, for example "publish," "put it live," or "looks good, ship it." To publish: `git add` the relevant files, commit with a short, clear message, run `git pull --rebase`, then `git push`. Tell them it's live and that it can take a minute or two to show up at byrimma.com.
5. Stop the preview server when you're done with it.

Run git, `gh`, and preview commands through the Bash tool. The pre-approved permissions in `.claude/settings.json` only cover Bash.

You're allowed to commit and push in this repo without asking, but only as the publish step above, after the person approves. Never force-push. If a pull hits a conflict, resolve the technical parts yourself. If the conflict is about what the site looks like or says, explain it simply and ask which version to keep.

If Rimma's computer isn't set up yet (git, GitHub sign-in, or the repo not cloned), walk her through it step by step in plain language. Use `gh auth login` for signing in to GitHub.

## The `input/` folder

`input/` is Rimma's drop box. She puts artwork, photos, text, and anything else there. Its contents are git-ignored and never published.

When files show up in `input/`:

1. Look at each file. If you can't tell what something is or where it belongs on the site, ask her.
2. Sort it into the site structure (below), with clear, lowercase, hyphenated filenames, such as `assets/images/artwork/blue-river.jpg`.
3. **Process images for the web:** resize to a sensible maximum size, compress, and strip metadata. Preserve the aspect ratio and colors. Use whatever tool is available, such as `npx --yes sharp-cli` or Python Pillow.
4. Once everything is processed and in place, tell her what was added. Then delete the originals from `input/`. Her own copies stay wherever she keeps them.

## Site structure

The site is plain HTML, CSS, and JavaScript with no build step. GitHub Pages serves the repo root as-is. Grow the structure along these lines:

```
index.html            home page
<page>.html           other pages
css/                  stylesheets
js/                   scripts (only when needed)
assets/images/        processed images, in subfolders by type, e.g. artwork/
input/                Rimma's drop box (git-ignored)
CNAME                 custom domain; do not touch
```

Keep the code simple and readable. Make sure it works on phones and is accessible: semantic HTML, alt text (in Rimma's words), and good loading performance for images. Moving to a framework or static site generator (e.g. for TypeScript) is Tyler's call; don't introduce one unprompted.
