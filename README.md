# COATI website

[Website](https://shankswang953.github.io/COATI_website/) · [Tutorials](https://shankswang953.github.io/COATI_website/tutorials.html) · [COATI package](https://github.com/shankswang953/COATI)

This repository contains the source for the COATI documentation and animations.
The [COATI repository](https://github.com/shankswang953/COATI) contains the Python
package, experiments and executable notebooks.

## Structure

```text
docs/                 Website pages and saved tutorial outputs
assets/               Logo, overview figures and videos
animations/           Reusable animation source
scripts/              Website build and notebook-copy helpers
requirements.txt      Website-only build dependencies
package-ref.txt       COATI commit used for the API and notebook content
.github/workflows/    Public GitHub Pages deployment
```

## Local preview

Keep the two checkouts next to each other:

```bash
git clone https://github.com/shankswang953/COATI.git
git clone https://github.com/shankswang953/COATI_website.git
cd COATI_website
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ../COATI
python -m pip install -r requirements.txt
python scripts/build_website.py --serve
```

Open <http://127.0.0.1:8000/>. HTML is generated under `docs/_build/html/`.
Use `--package-root /path/to/COATI` when the checkouts are not siblings.
The build copies saved notebook outputs and renders the API documentation;
it does not execute notebook cells or run any training.

## Publication

Push changes to this repository's `main` branch to publish the website.
The **Publish documentation** workflow installs the COATI revision recorded in
`package-ref.txt`, builds the documentation and deploys it to GitHub Pages.
Pushing to the package repository alone does not update the site.

To refresh package documentation, update `package-ref.txt` to the desired COATI
commit and rebuild with the matching package checkout. Commit the refreshed
`docs/tutorials/` copies here alongside any prose changes.
