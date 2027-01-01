# denisse.cc

My personal website, built with Jekyll and hosted on GitHub Pages. GitHub rebuilds it automatically about a minute after every commit.

## Where to change things

| What | File |
|---|---|
| Name, email, Scholar/LinkedIn links, footer sign-off | `_config.yml` |
| About text | `index.html` (top section) |
| Publications (and which 3 show on the homepage) | `_data/publications.yml` |
| CV highlights (homepage) | `_data/cv.yml` |
| Policy work | `_data/policy.yml` |
| Invited talks | `_data/talks.yml` |
| Photo | replace `assets/img/profile.jpg` (a square photo works best) |
| Colors and fonts | top of `assets/css/style.css` |
| The little drawings | `assets/img/critters/` (used in `index.html`, `work/index.html`, `blog/index.html`, `_layouts/post.html`) |
| Work page (Policy, Patents, Invited talks, Publications) | `work/index.html` |
| Blog landing page | `blog/index.html` |
| What a single post looks like | `_layouts/post.html` |
| Blog posts | `_posts/` (see `HOW-TO-POST.md`) |

## Important

Keep the `CNAME` file in the repo. It holds `denisse.cc`, and deleting it disconnects your domain.
