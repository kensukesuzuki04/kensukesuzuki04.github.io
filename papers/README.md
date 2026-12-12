# Papers

Drop research paper PDFs here (e.g. `jmp.pdf`, `paper_trade_2025.pdf`) and link them
from the Research section of `../index.html`.

## Job market paper (Doi & Suzuki)

Current title (since 2026-12-12): *Occupational Allocation and the Regional Implications
of Foreign Employment in Japan*. Earlier title: *Gains from Foreign Employment in Japan:
Regional and Sectoral Implications*.

The same PDF is served under two filenames:

| File | Status |
|---|---|
| `foreignemployment_doi_suzuki.pdf` | Main file. `index.html` links here. The name does not depend on the title, so it can stay when the title changes. |
| `gains_foreign_employment_jmp.pdf` | Old name, kept so that existing links (CV, applications, etc.) still work. Remove later. |

Source: `draft/out/main_wp.pdf` in the `foreignlabor` repo.

To update the paper:

1. Copy the new `main_wp.pdf` over **both** files above (they must stay identical).
2. If the title changed, edit the `title` of the JMP entry in `PAPERS.working` in `../index.html`.
3. Commit and push.

Before deleting `gains_foreign_employment_jmp.pdf`, check that nothing still links to the
old URL (CV, job applications, other websites).

Other copies: the old site (`MyGoogleSite` repo, served from its **`gh-pages`** branch at
`https://kensukesuzuki04.github.io/MyGoogleSite/`) also holds `JMP_KSuzuki_latest.pdf`
and `CV_KensukeSuzuki.pdf`. Old links may point there, so replace those two files too
when the paper or the CV changes. The CV itself links to
`papers/foreignemployment_doi_suzuki.pdf` on this site.
