# My blog

This is how I publish on https://strikereureka34.github.io. Each post is one file in `_entries`.

## Publish a post on github.com

1. Open [_entries](https://github.com/StrikerEureka34/StrikerEureka34.github.io/tree/main/_entries).
2. Click Add file, then Create new file.
3. Name it with the date and a short name, like `2027-01-05-fixed-a-thing.md`.
4. Paste the template below and write. The Preview tab shows roughly how it will look.
5. Click Commit changes and commit to `main`.

It goes live by itself, usually in a minute or two. The date and link come from the file name, so this one ends up at strikereureka34.github.io/fixed-a-thing/. The home page lists it too, newest first.

## Or publish from my computer

The first time, get a copy of the blog:

```
git clone https://github.com/StrikerEureka34/StrikerEureka34.github.io
```

After that, open a terminal in that folder and run `git pull` to get the latest version. Add the post to `_entries`, then send it:

```
git add .
git commit -m "add post about X"
git push
```

## Post template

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

Only the title is required. The headings are a suggestion, so I can drop any that don't fit. The page puts the title and date at the top for me.

## Pictures

Upload the picture to [images](https://github.com/StrikerEureka34/StrikerEureka34.github.io/tree/main/images) first (Add file, then Upload files). Then put this in the post, with the right file name: `![what it shows](/images/tree.png)`

## Code with curly brackets

Jekyll swallows anything inside `{{ }}` or `{% %}`, which shows up in GitHub Actions and template code. Put these two lines around it:

```
{% raw %}
the code goes here
{% endraw %}
```

## Fix or delete a post

To fix one, open its file on GitHub, click the pencil, edit and commit. To delete one, open its file, then pick Delete file from the three-dot menu.

To undo the last change I published, whatever it was:

```
git pull
git revert HEAD --no-edit
git push
```

If the last change was a pull request, open it on GitHub and press Revert instead.

## When something doesn't show up

Look at the newest "Publish site" run in the [Actions tab](https://github.com/StrikerEureka34/StrikerEureka34.github.io/actions). A red cross means the site didn't build, so the old version is still up. Open the run to see the error. The usual cause is an extra `"` inside the title. Single quotes are fine: `"The 'easy' fix"`. On a pull request, a green tick only means the site builds. It goes live once merged.

If the tick is green but the post is missing or looks wrong, check these in the post's file:

- The name starts with the full date and ends in `.md`.
- There is a `---` line at the very top and another one under the description.

## What lives where

| Where | What it is |
| --- | --- |
| `_entries/` | my posts. The Santa one is an `.html` file, so it can have its own demos |
| `images/` | pictures for posts |
| `_config.yml` | site name and settings |
| `index.md` | the intro on the home page |
| `_layouts/post.html` | what goes around every post: date, title, link back |
| `assets/style.css` | how the whole site looks |
| `_includes/`, `santa/` | pictures the Santa post uses |
| `taskmate/` | sends people to my TaskMate project, leave it alone |
| `.github/workflows/jekyll.yml` | publishes the site |
