# predict-structure-slides

Public, static slide decks (and audio) for the **BV-BRC Protein Structure Prediction** service
and for **structure tools for vaccine design**.

**Live:** see the repo's GitHub Pages site (Settings → Pages), e.g. `https://wilke.github.io/predict-structure-slides/`.

## Contents
- `index.html` — landing page linking every deck + the audio.
- `predict_structure_{seminar,conference,lightning}.html` — the structure-prediction talk (3 lengths).
- `vaccine_{scientists,strategy,short}.html` — the vaccine-design talk (3 audiences).
- `images/` — figures (structure renders from RCSB PDB; UI screenshots).
- `audio/` — two-host podcast + single-narrator voiceover, per story, rendered with Kokoro and ElevenLabs.

Decks are self-contained HTML (all CSS/JS inline, system fonts, relative asset paths) — no build step.
Navigation: ← / → / Space, number + Enter to jump, `?` for help.

> Source (markdown → HTML build pipeline, design after `claude-code-101`) lives in the private
> ProteinStructurePrediction repo; this repo is the published static output only.
