# pbvs-workshop.github.io
PBVS workshop website on GitHub Pages.

- Root pages are the current edition (PBVS 2027). All of them share `css/pbvs.css`; there is no framework or build step.
- Past editions are frozen copies under `history/<year>/` and are listed on `history.html`.
- Yearly rollover: copy the site (excluding `.git`, `history/` and `history.html`) into `history/<year>/`, point that copy's History nav link at `../../history.html`, add the edition and its keynotes to `history.html`, then update the root pages.
