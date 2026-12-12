# Regression checklist

Every landed fix, with the number that proves it still holds. Check the whole list after any change, not just the section touched. Measured at 1280x720 unless stated.

| # | Fix | What proves it |
|---|-----|----------------|
| 1 | Hero question mark placed from his mock | `img.pf-fx-mark` at 805/98, 62x94, from `assets/mark-curious.png` |
| 2 | Hero head size | avatar stage image 506 wide at 695/119 |
| 3 | Brands intro band pinned by real children | `.pf-brands-lockup` 16/0, `.pf-brands-statcell` 544/44, `.pf-brands-para` 857/58 |
| 4 | Brands grid | `.pf-brandtrack` 1116 wide, six cells at 175.6, gap 12.5 |
| 5 | Latest Projects headings | label 90/90, heading 90/116 |
| 6 | Latest Projects chips hug their labels | chips row starts 90/191, ends 1083, one line each |
| 7 | Latest Projects stage | `.pf-cav-clip` 56/244, 1185x338 |
| 8 | Latest Projects arrows outside the clip | arrows at 1048/627 and 1169/627, not clipped |
| 9 | Latest Projects counter | `01 / 12` on the arrows' line, 1080..1167 |
| 10 | Fan spacing | centre card 591 wide at 1280, side cards visible and clear of the frame edge |
| 11 | About export | section 1280x720, `assets/about-full.png` at 100% 100%, no frame drawn |
| 12 | About copy column | heading left 462, body 461/223 at 452 wide |
| 13 | About motto | 116/578 |
| 14 | Contact panel | 58/51, 1163x576, divider at x 530, his `contact-bg.png` as a centred cover |
| 15 | Contact left column | `avatar-idea.png` head 236 wide, lit bulb clear of the hair, chips inside the column (right edge < divider x) |
| 16 | Contact right column | step label 521/19, tiles 521/183 576 wide, Next 521/371, pills 521/469, email 521/517 |
| 17 | Snap offset | every section lands at 76 on a nav click and on a fresh hash load |
| 18 | One scroll offset | `scroll-padding-top:76px` on `#root`, all `scroll-margin-top` 0 |
