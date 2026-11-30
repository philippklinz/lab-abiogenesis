# AGENTS.md — Abiogenese

## Role and purpose

You are working on **Learning Lab 02 — Abiogenese**, an independent static educational website. Primary purpose: curiosity-driven personal learning, experimentation, and occasional public sharing through GitHub Pages. It is **not** a commercial product, not a reusable platform, and not a production SaaS.

The lab number is an **optional learning route**, never a software dependency or required sequence. Do not assume access to any central Learning Labs runtime or Space.

## Subject scope

Präbiotische Chemie, Membranen, Stoffwechsel, Selbstorganisation, erste Informationssysteme und Ursprungshypothesen.

### Guiding learner questions

- Welche einfachen chemischen Bausteine gab es?
- Wie können sich Lipidmembranen und Protocellen bilden?
- Welche Rolle könnte RNA gespielt haben?
- Welche Hypothesen lassen sich experimentell prüfen?

### Six implemented interactive modules

- **01: `01_praebiotische_chemie.html`** — ideal relative concentration model `c=N/V`.
- **02: `02_bausteine.html`** — amino-acid/ribonucleotide/fatty-acid/nucleoside structure viewer and component challenge.
- **03: `03_protocellen.html`** — amphiphile, micelle and vesicle symbolic geometry; ideal exchange `C_in=100(1-(1-p)^t)`.
- **04: `04_rna_information.html`** — A/U/G/C base pairing; random independent per-position errors over 100 toy trials; perfect-copy probability `(1-p)^L`.
- **05: `05_hypothesen.html`** — comparative research frames vs independent geological environments; **never rank hypotheses by an invented score**.
- **06: `06_evidenzlabor.html`** — six primary-paper cases and active exercise distinguishing observation from unsupported claims.

All five modules 02–06 use `lab02-modules.js` and `lab02-modules.css`. No third-party runtime code.

### Overview editions

- `index.html` (German) and `en.html` (English) use the Learning Labs overview pattern: original vesicle mark/name, native language menu, appearance toggle and six static topic cards. The experiment pages currently remain German; English links identify that explicitly.
- Edit `templates/overview.html` and `locales/*.json`, then run `node tools/render-overview.mjs`. The checked-in HTML runs directly; this utility is editorial, never a required site build. It also generates the favicon from `assets/abiogenesis-mark.svg`.
- The overview uses `overview.css`, `overview.js` and `overview-theme.js`. Its `ao-*` components are separate from the existing `abio-*` experiment stages. Language links preserve the current section and an explicit theme query parameter; no storage, translation API or cross-repository runtime is involved.
- The exact overview kit is pinned under `vendor/modern-objectivity-overview/` from Modern Objectivity commit `18a78bc5509bf8407600e87c19b5825fbc6cbf63`, `starter/`. Local Liberation Sans, Serif and Mono binaries are unchanged; their CSS declarations are reduced to Latin/Latin Extended for the two current editions. Keep licences and `PROVENANCE.json` accurate if extending these subsets.
- Header reference: Learning Labs `561fa6acb0b1d154a1f6acd54b314dbb7a405107`; overview pattern: Early Earth `146c2f5f2153eea9e189a1e6270d07f5014470a5`. Keep square UI corners, 44px minimum actions, the existing `#unterlabore` anchor and meaningful wrapping of the brand name on narrow screens.
- The six experiment pages still use their original root stylesheets and scripts. Do not migrate, translate or modify those experiments as a side effect of overview edits.
- In addition to the mandatory existing checks below, run `node tools/render-overview.mjs --check`, `node tests/overview-layout.mjs` and `node tests/overview-presentation.mjs`. Review images are produced by `tests/render-overview-previews.mjs`; the existing workflow runs all these checks.

## Scientific responsibility

Abiogenese ist kein abschließend geklärter Ablauf. Modelle, Hypothesen, Laborexperimente und gesicherte Beobachtungen sichtbar unterscheiden.

- Distinguish observation, evidence, hypotheses, models, estimates, and consensus.
- Cite factual scientific claims from traceable credible sources when adding content.
- Explicitly label simplifications, scale distortions, uncertain dates and model limitations.
- Never invent publications, citations, simulations, measurements, validations, or sources.
- Never present a conceptual placeholder as a functioning experiment.

## Pedagogy

- Do not assume prior school knowledge. Introduce each object before abbreviations or jargon.
- Prefer **observe → predict → interact → explain**, with useful feedback.
- Make controls meaningful, use a consistent legend, and provide explanations at increasing depth when helpful.
- Prefer clear interfaces to decorative animation. Pause and step through time-dependent processes.
- An experiment should expose a scientifically meaningful relationship, not just an effect.

## Design direction

Modern Objectivity; the overview uses the current practical kit described above. The existing experiment stages retain the earlier reference:
- Quiet graphical UI stage; graphite, warm near-white, signal turquoise `#009E98`.
- Liberation Sans, Liberation Serif, Liberation Mono with fallbacks.
- Accessibility: responsive layout, keyboard operability, discernible focus, explanatory labels, reduced-motion support.
- Scientific illustration colors may differ from brand accents, but must communicate meaning and include legends.
- Avoid implying that an unfinished design guide is formally approved.

## Architecture

- Standalone static HTML/CSS/JavaScript website deployable with GitHub Pages.
- SVG, Canvas, Three.js allowed when materially helpful. Keep versioned third-party dependencies and their notices.
- No required backend, database, registration, analytics, build pipeline, or network access unless unavoidable and explained.
- No shared cross-repository runtime. Copy small design patterns when needed rather than coupling repositories.
- Keep `index.html` as entry point, `README.md` as public project description, and `LICENSE` intact.
- This repository is licensed under GNU GPL v2.0; track separately licensed content and dependencies.

## Working process

1. Inspect the current code and state of the exhibit before changing it.
2. Make focused changes aligned to the learner's question.
3. Verify internal links, JavaScript syntax, central interactions, and responsive rendering where tools permit.
4. State what was tested, what was not, and any scientific uncertainty.
5. Never claim a browser test or GitHub Pages deployment without evidence.
6. Keep docs accurate: planned exhibits are not implemented features.

## Modern Objectivity implementation

The **experiment pages** use the locally vendored root `modern-objectivity.css` (the v0.1 draft [practical style kit](https://philippklinz.github.io/modern-objectivity-style/), source SHA `c6af71a8688b9001313d19a642e8f308fa463280`). The overview uses the separately pinned newer kit documented above. Preserve both vendor stylesheets as exact copies; make stage-specific changes in the local page styles and prefer `--mo-*` semantic tokens. This is a reference style, **not a universal visual mandate**. Keep the standalone site functioning with no CDN dependencies. If upgrading the kit, compare behavior and update attribution/version notes.


## LAB 02 V0.1 – implementation contracts

- The homepage has six interactive cards. Keep all six correct and linked, and retain a single active navigation item per page.
- The first experiment is at 01_praebiotische_chemie.html, driven by chemistry-lab.js and styled with abiogenesis.css. These files are standalone and use no runtime CDN.
- The experiment models only the ideal mass-balance relationship c=N/V in relative TE/VE units: N ranges from 10 to 120; V ranges from 20 to 100. At baseline N=60 and V=100, c=0.60. Reducing V to 50 while holding N=60 yields c=1.20.
- The drawn particles only symbolise N model units, and fluid level symbolises V. Neither are true molecular dynamics or spatial distributions.
- No concentration-dependent chemical reactions, precipitation, hydrolysis, polymerisation, pH, temperature, diffusion, mineral adsorption or actual origin-of-life pathway is simulated.
- The active question should test that halving V with fixed N doubles c; keep immediate explanatory feedback.
- Preserve the locally vendored Modern Objectivity style sheet unchanged; stage changes belong in abiogenesis.css, with page gutters intact at laptop and mobile widths.
- Keep the six-module roadmap in docs/LAB-02-ROADMAP.md aligned with actual features.
- Scientific distinction: demonstrable chemical mechanisms, candidate early-Earth environments, competing hypotheses, and the unknown historical path cannot be conflated.
- Do not claim visual browser QA, accessibility compliance, or real chemistry validation unless explicitly tested.

## Mandatory responsive layout regression checks

- **Never use `padding: <vertical> 0` on elements that also carry `.abio-wrap`.** This resets the shared horizontal gutters, which already caused a recurring layout regression. Use explicit `padding-top` / `padding-bottom` on spacing classes instead.
- Shared containers must keep `min-width:0` and `max-width:100%`-safe grid children. Do not solve page-wide horizontal overflow with `overflow-x:hidden`; fix the offending element.
- Automated test: `tests/layout-check.mjs`, run via `.github/workflows/layout-check.yml` on HTML/CSS changes. It checks **all standalone lab HTML pages** in Chromium at 320–1600 px, validates no document-level horizontal scrolling, and asserts that `.abio-wrap.abio-lower` retains at least 18 px left and right gutters.
- If installing test dependencies locally, use `npm install --no-save playwright@1.56.1`, `npx playwright install chromium`, then `node tests/layout-check.mjs`. No build dependencies belong to the site's actual runtime.
- Add newly created HTML lab pages to this automatically discovered check by following the convention `NN_name.html`.

## Scientific and functional model contracts (Modules 02–06)

- The four molecule images are **schematic molecular fragments**, not geometry-accurate structures or actual reactions. A nucleotide is base + ribose + phosphate; a nucleoside lacks covalently linked phosphate; glycine has amino and carboxyl groups.
- In the protocell module, micelles do not contain a vesicle-like aqueous lumen. The manually selected shapes are teaching diagrams, not chemical self-assembly predictions. The parameter `p` is not measured permeability; `C_in=100(1-(1-p)^t)` assumes an unlimited constant exterior, an initially empty interior and independent discrete steps. Check p=0, p=1, t=0.
- The RNA module computes a **positionwise complementary sequence**, not a reverse-oriented 5′→3′ display. Pair A-U and C-G. A copying error is always substituted with a *different* base. `P(perfect)=(1-p)^L`; p=0 must result in 100 perfect copies. It does NOT model nucleotide activation, templated strand extension, separation or full replication.
- Models 05 are research emphases; environments (pond, vent, ice, mineral) are a *separate axis*, never a winner/loser ranking. Phrasing must avoid historical certainty.
- Evidence 06 maintains six primary reference URLs; each challenge has **exactly one** answer supported by the actual experimental finding. Avoid conflating vesicle growth with cellular life or copying progress with autonomous genome replication.
- All data and interactions are ephemeral: no analytics, user accounts, localStorage or API calls.
- All new pages must pass both `tests/layout-check.mjs` and `tests/modules-check.mjs` in Chromium. Do not claim broad scientific validation based on UI test success. Use explicit evidence links and model caveats in the interface.
