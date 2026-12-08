# asopposedtowhat.com

Hugo source for https://asopposedtowhat.com (theme: [hugo-paper](https://github.com/nanxiaobei/hugo-paper),
a git submodule in `themes/paper`).

Two folders, one GitHub repo:

| Folder                    | Branch        | What it is                                        |
|---------------------------|---------------|---------------------------------------------------|
| `asopposedtowhat.com.src` | `hugo-source` | this source; edit here                            |
| `asopposedtowhat.com`     | `master`      | generated site served by GitHub Pages; don't edit |

## Preview

    hugo server -D          # or ./.gohugo; open http://localhost:1313/

`-D` includes drafts. Posts with `draft: true` or a future `date:` are never published.

## Write a post

    ./.mknewpost my post title      # creates content/posts/my-post-title.md (draft: true)
    ./.edit                         # pick a file to edit by number

Edit the file and set `draft: false` when it's ready. Images go in `static/images/`
and are linked as `/images/name.jpg` (always start with `/`).

## Publish

    git add -A && git commit -m "New post"
    ./deploy.sh --dry-run   # optional: build and list what would change
    ./deploy.sh             # build, copy into ../asopposedtowhat.com, commit, ask before pushing
    ./deploy.sh --yes       # same, but push (go live) without asking

`deploy.sh` refuses to run if anything is uncommitted. It keeps a bundle of every
build in `dist/` (git-ignored; delete old ones any time).

## Where things live

| Path                           | Purpose                                                  |
|--------------------------------|----------------------------------------------------------|
| `config.toml`                  | site settings, menu, Google Analytics ID, footer text    |
| `content/posts/`               | posts                                                    |
| `content/about.md`             | About page                                               |
| `layouts/partials/head.html`   | theme head + Libre Baskerville font link                 |
| `layouts/partials/footer.html` | footer (`{year}` in `copyright` becomes the current year) |
| `assets/custom.css`            | site CSS (font, JS-free phone nav, footer)               |
| `static/`                      | copied as-is: `images/`, `videos/`, `CNAME`, icons (`favicon.ico`, `apple-touch-icon.png`, `theme.png` = header icon) |
| `originals/`                   | image source files (e.g. `.xcf`); not published or in git |

Keep customizations out of `themes/` so the theme can be updated:

    git submodule update --init                 # after a fresh clone
    git -C themes/paper pull origin main        # update the theme, then test and commit

Files over 100 MB can't go to GitHub. `SteveHughes.mp4` lives in
`../asopposedtowhat.com.video/` for that reason; the site links the `.webm`.
