# AV and livestream signal flow

- `index.html`: the page
- `diagram.mmd`: the Mermaid source (edit this to change the diagram)

## Deploy with GitHub Pages
1. Create a repository and upload these files to its root.
2. Go to Settings → Pages.
3. Under "Build and deployment", choose "Deploy from a branch", then `main` and `/ (root)`, and save.
4. After a minute or two the site is at `https://<username>.github.io/<repo>/`.

## Preview locally
Opening `index.html` directly won't work, because browsers block loading `diagram.mmd` from disk. Run:

    python3 -m http.server 8000

Then open http://localhost:8000
