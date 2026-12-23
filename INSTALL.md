# Install and publish the Decision Systems Atlas

## Preview on your computer

1. Download and extract `decision-systems-atlas-v4.zip`.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. Select a lens on the left, then select a project node. Use the related-project buttons to jump between connected projects.

No Node.js, Python, npm or build process is needed.

## Publish using GitHub Pages

1. On GitHub, create a **public** repository under `ThinkOutSideTheBlock` named `decision-systems-atlas`.
2. In the new repository, choose **Add file → Upload files**. Drag in the extracted files and folders from this package so that `index.html` sits at the repository root.
3. Commit to the `main` branch.
4. Open **Settings → Pages**. Set **Source** to **Deploy from a branch**, select `main` and `/(root)`, and save.
5. Wait for the Pages deployment to finish (check the Pages section or Actions tab), then visit `https://thinkoutsidetheblock.github.io/decision-systems-atlas/`.
6. For the GitHub profile itself, create a separate public repository named exactly `ThinkOutSideTheBlock`; add `PROFILE_README.md` content as its `README.md`.

## What belongs where

- `index.html`: the interactive website.
- `assets/atlas-mark.svg`: browser tab icon.
- `README.md`: installation and deployment notes for the website repository.
- `PROFILE_README.md`: content for the special GitHub profile repository.
