# Miguel Cuan — Resume

**Live resume:** [mcuan.github.io/resume](https://mcuan.github.io/resume/) · **PDF:** [MiguelCuan_resume.pdf](MiguelCuan_resume.pdf)

[![Resume preview](img/MiguelCuan_resume.png)](https://mcuan.github.io/resume/)

## How it works

- `index.html` + `styles.css` are the single source of truth for the resume (responsive web page, print-optimized for one US Letter page).
- On every push to `master`, the [GitHub Actions workflow](.github/workflows/pages.yml) renders `MiguelCuan_resume.pdf` from `index.html` with headless Chrome and deploys the site to GitHub Pages.
- To update the resume, edit `index.html` (and `styles.css` if needed), then rebuild locally:

```sh
google-chrome --headless=new --no-pdf-header-footer --print-to-pdf="$PWD/MiguelCuan_resume.pdf" "file://$PWD/index.html"
pdftoppm -png -r 150 MiguelCuan_resume.pdf img/MiguelCuan_resume && mv img/MiguelCuan_resume-1.png img/MiguelCuan_resume.png
```

The previous LaTeX version (Awesome CV template) lives in the git history.
