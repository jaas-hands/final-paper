# Final report

Edit `main.tex`; `main.pdf` is the current build (9 pages; the main text ends on page 8, within the 8-page limit; references on page 9). This folder is the working report source from now on. The Google Doc is a separate review copy and does not sync automatically.

- `references.bib`: research citations.
- `figures/`: architecture diagram, repeated-call plot, and result figures (`figures/result_figures/`).
- `corl_2024.sty` and `corlabbrvnat.bst`: course template files; keep unchanged.
- `REVIEW_NOTES.md`: open and resolved items before submission.
- `RESULT_SOURCES.md`: readouts behind the reported results.

## Build and review

Open `main.tex` in the local editor for a PDF preview. To refresh the PDF stored here, run from this folder with Tectonic installed:

```sh
tectonic -X compile main.tex --outdir . --keep-logs
```

Check the PDF before committing both source changes and the updated PDF. Keep the final submission within 4–8 pages. Overleaf is optional; no ZIP is needed for this workflow.

The current draft includes the B0–B4 KITE baselines, RT-1 contact and task policy results, the completed new-hand policy evaluations, Shadow recorded-intent runs, and the collision settings limitation. The RT-1 closed-loop fine-tune did not pass its offline gate and is reported as a diagnostic. The Google Doc contains the same report text and tables; its review highlighting and page layout differ from the submission PDF.
