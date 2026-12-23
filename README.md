# AV Training Guide

A static, Markdown-driven guide for the Sound, Projection, and Lights teams.

## Run locally

The guide loads its Markdown files with `fetch`, so serve the project over HTTP instead of opening the HTML file directly. With Python 3 installed, run this from the project root:

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000/>.

## Update the guide

Edit the area guides in [docs/](./docs/):

- [Sound](./docs/sound.md)
- [Projection](./docs/projection.md)
- [Lighting](./docs/lighting.md)

Use a level-one heading for the guide title, level-three headings for topics, level-four headings for procedures, and level-five headings for detail pages. The page renders paragraphs, lists, bold, italic, inline code, and images.

Add image files to [images/](./images/) and reference them with relative Markdown paths, for example:

```md
![Record button](../images/record-button.png)
```

Missing images show an in-page placeholder with the image name and the location where the file belongs. See [images/README.md](./images/README.md) for the filenames used by the guides.

## Publish with GitHub Pages

1. Push the repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and the `/(root)` folder, then save.
4. Open the published URL shown on the Pages settings screen. Project sites are usually available at `https://OWNER.github.io/REPOSITORY/`.

The root `index.html` is the Pages entry point. The `.nojekyll` marker keeps the Markdown source files available for the browser to load, and the guide uses relative paths so it also works when published beneath a repository name.
