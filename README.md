# AV Training Guide

A static, Markdown-driven guide for the Sound, Projection, and Lights teams.

**Live guide:** [https://greenbeanshoots.github.io/AV-Training/](https://greenbeanshoots.github.io/AV-Training/)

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

This repository builds and deploys with Jekyll through [`.github/workflows/static.yml`](./.github/workflows/static.yml). The workflow publishes the generated site and copies the original Markdown guides into the Pages artifact so the browser can load them.

### One-time setup

1. Push the workflow to the `main` branch on GitHub.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Open the **Actions** tab and select **Deploy Jekyll site to GitHub Pages**. If the run triggered by the push failed before Pages was enabled, choose **Run workflow** and select `main`.
5. When the run completes, open the URL shown in the Pages deployment or under **Settings → Pages**. The project URL is usually `https://greenbeanshoots.github.io/AV-Training/`.

### Publish later updates

Push changes to `main` to start another deployment. Check the workflow run in **Actions** if the page does not update; the deploy step shows the published URL and any build errors.

The workflow has the Pages permissions it needs. It builds `index.html` with Jekyll, then copies the raw files from `docs/` into the output because the guide fetches and parses those Markdown files in the browser. The guide uses relative asset paths, so it works under the repository's `/AV-Training/` URL.
