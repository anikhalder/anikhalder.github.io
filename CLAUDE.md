# anikhalder.github.io — Anik Halder's academic website

Work from this folder. It is a git clone, branch `main`, remote
`git@github.com:anikhalder/anikhalder.github.io.git`. GitHub Pages builds and
deploys it about a minute after a push. There is no Gemfile, so there is no
local Jekyll build: check the live pages after pushing instead.

## Who I am

Anik Halder, Collegiate Postdoctoral Associate at Jesus College and the
Institute of Astronomy, Cambridge. PhD LMU Munich, February 2024.
ORCID 0000-0002-0352-9351. Two research threads: the integrated 3-point
correlation function (i3PCF), which I built during my PhD, and pop-cosmos,
generative galaxy population modelling applied to weak lensing surveys.

The fellowship applications and the CV live in a separate tree,
`~/Career applications`, under its own `CLAUDE.md`. That is the place for CV
and application context. This file is only about the website.

## Layout

| Path | What |
|---|---|
| `index.md` | home, researcher profile |
| `research.md` | five research sections, each with a key figure |
| `talks.md` | talks, grouped by topic |
| `teaching.md` | teaching and supervision |
| `outreach.md` | outreach and interdisciplinary work |
| `cv.md` | positions, education, collaborations, publication links |
| `_config.yml` | minima theme, classic skin, nav order, social links |
| `_layouts/my-page.html`, `_includes/footer.html` | the only theme overrides |
| `images/` | all figures and photos |

## Decisions to keep

- Do not link or host the CV PDF anywhere on the site.
- No upcoming talks on the talks page. Remote talks are included and marked
  as remote; they show international reach.
- Home page is a researcher profile. Do not name pop-cosmos or the i3PCF
  there. The agreed wording is "I develop and apply generative models of the
  galaxy population".
- Research page: no Bachelor's/Master's/PhD narrative. Five sections, each
  with a key figure, papers newest first:
  1. Understanding galaxy populations for LSS cosmology
     (opens with why, then pop-cosmos as the how; say star-forming
     sub-population, never "contaminants"): only Halder+2026, Leistedt+2026,
     Thorp+2025. Key figure: Fig. 3, third row, panels 3 and 4 (sSFR, dust) of
     Halder+2026, showing the dusty star-forming LRGs. No need to mention Alsing+2024.
  2. Integrated 3PCFs. The DES Y3 second/third-order shear paper is removed.
  3. PDF of cosmic density fluctuations.
  4. Intrinsic alignments and baryonic feedback, figure from
     Lucie-Smith+2025. The Peiris/Pontzen thermostats paper is left out
     because my contribution was minor.
  5. Quantifying cosmological information, last: C3NN.
- CV page: positions, education, collaborations, publication links. No
  service section.
- Outreach page order: *Earth, a Cosmic Spectacle* with Louise Beer, Artist
  in Residence at the IoA; then *Beyond the Telescope*, the reading group
  with Dr Jaco de Swart in History and Philosophy of Science; then
  *life | TIME*, the panel series I convene with Dr Miranda Robbins, a
  neuroscientist at Cambridge and Jesus College, funded by the Jesus College
  Intellectual Forum; then college talks. Delivered work leads, forthcoming
  work follows.
- *Beyond the Telescope* is a **reading group**. It is not a confirmed Kavli
  Focus Meeting and must never be called one.
- Captions: photos take "picture courtesy: NAME", figures on the research
  page take "figure courtesy: SOURCE". Photos are credited to John Hooper
  and to Young.
- Keep the Alumni Donor Party off the site. Louise Beer's Nature Astronomy
  piece *Earth, a cosmic spectacle* (2026), on which I am a co-author, goes
  under outreach only: it leads the Earth, a Cosmic Spectacle section of the
  outreach page. Never put it in the CV page's publications.
- Always use journal publication years, not arXiv years.

## Consistency

The talks page, the CV page and the CV repo at `~/Career applications/AnikHalder_CV/` carry the
same content in different formats. Drift between them is the main risk.
After changing talks or publications here, check the CV, and the other way
round.

## Workflow

- Ask me before every commit and push. Commit messages end with the
  Co-Authored-By line.
- After pushing, wait about a minute and check the live page, for example
  `curl -s https://anikhalder.github.io/outreach.html | grep ...`. The deploy
  is not instant and a stale read is not a failure.
- Verify publication details against Crossref (`api.crossref.org/works/DOI`)
  or INSPIRE before changing them.
- Do not resolve a contradiction between sources optimistically. If an
  announcement and an email disagree about whether something is confirmed,
  say so and ask.

## Open items

- Add the random matrix covariance paper (Halder & Friedrich) to research
  section 5 when it appears on arXiv.
- Confirm Euclid Consortium membership on the CV page.
