# WebGPU Diary

A daily diary of the changes landing in [hbeyri/webgpu](https://github.com/hbeyri/webgpu),
published with GitHub Pages at **<https://hbeyri.github.io/webgpu-diary/>**.

It is a plain [Jekyll](https://jekyllrb.com) site using the default `minima`
theme. A GitHub Actions workflow builds and deploys it on every push to `main`.

## Adding an entry

One entry covers one day of commits to `hbeyri/webgpu`. Days are counted in
`America/Chicago` time (UTC-6), where the commits are made; change `timezone`
in `_config.yml` if that stops being true.

1. Create `_posts/YYYY-MM-DD-short-title.md`.
2. Start it with front matter: `title`, `date` (e.g. `2026-12-05 23:00:00 -0600`), `summary` (shown on the index), optional `compare: <commit before the day>...<last commit of the day>`, and optional `commits:` (a list of `sha` + `message`, rendered with links under the entry).
3. Write the entry below it in Markdown: what changed, why, and anything worth remembering.
4. Commit and push to `main` (or merge a pull request). The site updates in a minute or two.

To list a day's commits in that format, run this in a clone of `hbeyri/webgpu`:

```sh
DAY=2026-12-05
git log --reverse --date=short --format='%ad|%H|%s' \
  | awk -F'|' -v d="$DAY" '$1==d { gsub(/"/, "\\\"", $3); print "  - sha: " $2 "\n    message: \"" $3 "\"" }'
```

## Layout

| Path | What it is |
| --- | --- |
| `_posts/` | The diary entries, one file per day |
| `_layouts/post.html` | Entry page: date, commit count, diff link, commit list, previous/next links |
| `index.html` | Home page listing entries newest first, grouped by month |
| `about.md` | About page |
| `_config.yml` | Site settings, including `source_repo` used for commit links |
| `.github/workflows/pages.yml` | Builds with Jekyll and deploys to GitHub Pages |

## Previewing locally

With Ruby and Bundler installed: `bundle install`, then `bundle exec jekyll serve`, and open <http://localhost:4000/webgpu-diary/>.

## One-time GitHub setup

In the repository's **Settings → Pages**, set **Source** to **GitHub Actions**. The workflow does the rest.
