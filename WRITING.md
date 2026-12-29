# How I write and publish a post

Pick a section first:

- [ml-journey](https://github.com/StrikerEureka34/StrikerEureka34.github.io/tree/main/content/ml-journey): new things I learned
- [dev-journey](https://github.com/StrikerEureka34/StrikerEureka34.github.io/tree/main/content/dev-journey): open source and CNCF
- [trial-and-error](https://github.com/StrikerEureka34/StrikerEureka34.github.io/tree/main/content/trial-and-error): things I tried

## On github.com

1. Open the section's folder from the list above.
2. Click Add file, then Create new file.
3. Name it with the date and a short name, like `2027-01-05-fixed-a-thing.md`.
4. Paste the template below and write. The Preview tab shows roughly how it will look.
5. Click Commit changes and commit to `main`.

It's live in a minute or two. The date and link come from the file name, so this one ends up at strikereureka34.github.io/fixed-a-thing/. Its section lists it by itself, newest first.

## On my computer

The first time, install Hugo and get a copy of the blog:

```
winget install Hugo.Hugo.Extended
git clone https://github.com/StrikerEureka34/StrikerEureka34.github.io
```

Then for each post, open a terminal in that folder:

```
git pull
hugo new dev-journey/2027-01-05-fixed-a-thing.md
hugo server
```

`hugo new` makes the file in `content/dev-journey` with the template already in it. `hugo server` shows the blog at http://localhost:1313 and updates every time I save. Ctrl+C stops it.

When it looks right, publish it:

```
git add .
git commit -m "add post about X"
git push
```

## Template

```
---
title: "How I fixed a thing"
description: "One line for the home page"
---

A line or two on what this is and why I bothered.

## What I wanted

## What went wrong

## How it works

## What I'd do next
```

Only the title is required, and the headings are just a suggestion. The page adds the title and date at the top for me.

To save a post without showing it yet, add `draft: true` under the description. `hugo server -D` shows drafts too.

## Pictures

Put the picture in [static/images](https://github.com/StrikerEureka34/StrikerEureka34.github.io/tree/main/static/images), then add this to the post with the right file name:

```
![what it shows](/images/tree.png)
```

## Fix, delete or undo

To fix a post, open its file on GitHub, click the pencil, edit and commit. To delete it, pick Delete file from the three-dot menu.

To undo the last thing I published:

```
git pull
git revert HEAD --no-edit
git push
```

If that was a pull request, open it on GitHub and press Revert instead.

## When a post doesn't show up

Look at the newest "Publish site" run in the [Actions tab](https://github.com/StrikerEureka34/StrikerEureka34.github.io/actions). A red cross means the old version is still up, and the error inside names the file to fix. It's usually one of these:

- there's an extra `"` inside the title (single quotes are fine: `"The 'easy' fix"`)
- the title is missing
- the file name doesn't start with the full date
- the file isn't inside one of the three folders

If the tick is green, check that the file name ends in `.md` and that `draft: true` is gone.

## Change a section

Each folder has an `_index.md` with the section's name, its one-line description, and a `weight` that sets the order of the options at the top (1 comes first). The home page opens the section with the newest post. A new folder in `content` with its own `_index.md` becomes a new section.
