# Kyle-Riss.github.io

Personal academic website for **Yubeen Ha** — incoming M.S. student at Hanyang University ERICA (March 2027), with a confirmed placement in the Human-centered Physical Intelligence (HPI) Lab, advised by Prof. Sujin Jang. Research focuses on Vision-Language-Action (VLA) models and robot manipulation.

Live site: https://kyle-riss.github.io

## Stack

Plain static HTML/CSS/JS, no build step.

- `index.html` — page content and structure
- `style.css` — colors, typography, and responsive layout
- `script.js` — current footer year

## Local preview

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy (GitHub Pages)

1. Push to the `main` branch of `Kyle-Riss/Kyle-Riss.github.io`.
2. Repo → **Settings → Pages**.
3. **Build and deployment → Source**: `Deploy from a branch`.
4. Branch: `main`, folder: `/ (root)`.
5. Wait 1–2 minutes, then open https://kyle-riss.github.io.

## Editing

All content lives in `index.html`, organized by section:

- Hero (`#top`)
- About (`#about`)
- Research interests (`#research`) — includes a callout linking to the Ma-VLA research program
- Selected projects (`#projects`)
- Publications (`#publications`)
- Experience & education (`#experience`)
- Honors & awards (`#awards`)
- Contact (`#contact`)

Colors, fonts, and spacing are controlled in `style.css`, with color variables under `:root`.

Publication titles, authors, venues, and research links follow https://ma-vla.github.io/publications.html (checked December 7, 2026). Lab and advisor names follow https://hpi-lab.org/ and https://hpi-lab.org/people/. The incoming status, March 2027 start, and confirmed lab placement were supplied by Yubeen Ha.

Published paper titles link to verified article records where available: JKSCI → KCI (`ART003405867`), KSCI → DBpia (`NODE12931567`). For ICCR 2026 (T055), the author supplied the 9-page paper and 12-slide presentation, hosted as `assets/papers/iccr-2026-t055-lora-merge-defects.pdf` and `assets/presentations/iccr-2026-t055-presentation.pdf`. These are the only newly added PDFs; the existing KSCI presentation remains available.

The ICCR journal extension is listed separately as in preparation for submission to IEEE Transactions on Automation Science and Engineering (T-ASE), as supplied by Yubeen Ha. Its current title is explicitly a working title; its author list and draft PDF are not yet specified. The entry links to the conference version.

Education is listed together, with the incoming March 2027 master's entry immediately above the 2020–2027 bachelor's entry (expected graduation: February 2027), followed by undergraduate research experience from 2025 to 2026. Kangnam University remains the current affiliation through February 2027; Hanyang University ERICA is the next affiliation from March 2027. These dates were supplied by Yubeen Ha. The master's field was supplied as 로봇인공지능융합공학 and rendered as “Robotics and AI Convergence Engineering”; an official English program name was not independently confirmed.

Award dates and results follow the author's two-page `수상내역.pdf` (Computer Engineering Academic Festival, 최우수상, November 13, 2025; Artificial Intelligence Academic Festival, 장려상, November 25, 2025) and the linked Kangnam University news report (LI-BOT, 대상, November 27, 2026). Team Leader roles for every award were explicitly supplied by Yubeen Ha. Award and competition names are English renderings of the Korean source names.

Award project descriptions and evidence are collapsed under “Details & evidence.” LI-BOT links to the official university news report and award photo. SignGlove links to the official department award record (`encMenuBoardSeq=52108889e57981122b6623966eeeb95f`), and the AI festival award links to its official department record (`encMenuBoardSeq=7deaba866304b17a0786adc6a81400ca`). The supplied certificate PDF is hosted at `assets/awards/2025-academic-festival-certificates.pdf`; page 1 supports SignGlove and page 2 supports the AI festival award. Official web records take priority, with the certificates available on click.

## Related

- Research project page: https://ma-vla.github.io
- GitHub: https://github.com/Kyle-Riss
- Hugging Face: https://huggingface.co/Kyle-Riss
