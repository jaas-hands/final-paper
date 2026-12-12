# Before submission

Edit `main.tex`; `main.pdf` is the current build. Status as of `93caff3` (PRs #1–#3 merged).

## Open

- **Page limit:** the main text ends on page 9, but the limit is 8 pages. A trimming list for Section 5 onward has gone to Simon. It covers:
  - the overlap between Figures 2 and 3;
  - Table 2;
  - repeated caveats in Sections 5.4–6.
- **Simon:** confirm which results to keep for submission. The recorded-intent results use NH2 (Table 5). The task-policy results use the 100 shipped episodes with policy seeds 1–3 (Tables 6 and 7). Extra calls per step are a separate diagnostic, not an equal-compute comparison.
- **Simon:** confirm the two 499-run denominators and the ten recovered B-new seed 0 failures in NH2.
- **Everyone:**
  - check the author order, NetIDs, contributions and the AI disclosure;
  - confirm what details of the privately supplied policy may appear in the report.

## Resolved

- **Recipes:** CF-3e, B-new + tail, BW-1 and RT-1 are described in Section 4.3. RT-1 is reported as a recipe; B-new + tail is the delivered decoder. RT-1 uses its raw step-100,000 snapshots for seeds 0 and 2.
- **New-hand policy evaluations:** complete and in Table 6, which covers seven external hands and Wuji.
- **RT-1 closed-loop fine-tune:** it ran on `get-ur-kite` branch `train/clft-rt1` and did not pass its offline gate. Section 4.3 reports it as a diagnostic.
- **Shadow B3/B4:** the data budgets and starting heads are in Table 1, Table 3 and Section 5.1.
- **Fresh episodes:** the final LEAP set (s13000000) is the untouched confirmation set. The collision-settings limitation is in Section 6.

`RESULT_SOURCES.md` points to the readouts behind the reported results.
