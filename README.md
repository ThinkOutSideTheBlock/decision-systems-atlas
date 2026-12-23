# Decision Systems Atlas

An interactive portfolio map by Sajjad Khoshakhlagh, connecting projects across DeFi, Operations Research, AI and Decision Science.

## Run locally

No build step or external JavaScript dependency is required. Extract this folder and open `index.html` in a browser.

## Deploy with GitHub Pages

1. Create a **public** repository named `decision-systems-atlas` under `ThinkOutSideTheBlock`.
2. Extract this ZIP and upload the **contents of this folder** (`index.html`, `README.md`, `PROFILE_README.md`, and `assets/`) to the repository root — do not upload the containing folder as a nested directory.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then save.
5. After the Pages deployment completes, open `https://thinkoutsidetheblock.github.io/decision-systems-atlas/`.
6. To show it on the GitHub profile, create a public repository named exactly `ThinkOutSideTheBlock` and put the contents of `PROFILE_README.md` into its root as `README.md`.

## Current project map

- Capital & Markets: Factora, ValueGuard Token, Expiry-Aware Deployability.
- Operations & Capacity: MEPO, MedSource Resilience Lab, LoopOps, ZK-Shapley OR branch.
- AI & Intelligence: ZK-Sentry, Decentralized Federated Learning.
- Decision Science: AU-MCDM, MCDA Robustness Framework, Shapley-Fair.

ZK-Shapley links specifically to the `OR` branch, not the repository's default branch. The project cards and cross-links represent topical relationships, not software dependencies.

## Design and accessibility

- Four interactive lenses and twelve project nodes.
- Project dossiers include summaries, methods, research questions, status and related projects.
- Keyboard-operable controls, visible focus states and `prefers-reduced-motion` support.
- Mobile layout avoids the desktop orbital map and uses a compact responsive presentation.

## Editing project information

Project descriptions and relationships are defined near the end of `index.html` in the `PROJECTS` and `DOMAINS` data objects. Update the project metadata there when milestones change.
