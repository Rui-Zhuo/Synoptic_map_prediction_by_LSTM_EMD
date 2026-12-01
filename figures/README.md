# Figure provenance

The five README images were extracted on 2026-11-18 from the author-supplied English publisher PDF, [Zhuo et al. (2024)](../paper/Zhuo_et_al_2024_SCES.pdf), DOI [10.1007/s11430-023-1354-4](https://doi.org/10.1007/s11430-023-1354-4). Copyright: Science China Press 2024, as stated in the article. No new figure license is asserted.

They are published reference results, not a rerun of this checkout. Figures were rendered with Poppler at a longest-page dimension of 2400 pixels and cropped around the original panels; axes, legends, and scientific content are retained. Captions in the README are summaries; consult the PDF for full original captions and interpretation.

| Original figure | PDF page (1-based) | Image | Crop x, y, width, height (pixels) |
| --- | --- | --- | --- |
| 10 | 12 | [figure_10_lstm_workflow.png](figure_10_lstm_workflow.png) | (350, 205, 1110, 640) |
| 11 | 12 | [figure_11_sunspot_prediction.png](figure_11_sunspot_prediction.png) | (140, 920, 1510, 900) |
| 12 | 13 | [figure_12_emd_lstm.png](figure_12_emd_lstm.png) | (205, 720, 1375, 1380) |
| 14 | 15 | [figure_14_predicted_maps.png](figure_14_predicted_maps.png) | (235, 210, 1315, 595) |
| 15 | 16 | [figure_15_map_validation.png](figure_15_map_validation.png) | (235, 210, 1365, 1520) |

Example extraction from the repository root (Poppler):

```bash
pdftoppm -f 12 -l 12 -scale-to 2400 -x 350 -y 205 -W 1110 -H 640 -singlefile -png paper/Zhuo_et_al_2024_SCES.pdf figures/figure_10_lstm_workflow
```

The external local RESULT archive contains historical plot exports. The curated README set uses the publication PDF to keep the displayed figures consistent with the cited paper.

## Journal issue cover

[science_china_earth_sciences_2024_67_8_cover.jpg](science_china_earth_sciences_2024_67_8_cover.jpg) is the published cover of **Science China Earth Sciences, Volume 67, Issue 8 (August 2024)**, displayed at the top of the repository README.

- Publisher issue page: https://link.springer.com/journal/11430/volumes-and-issues/67-8
- Publisher cover preview (used to verify the issue): https://media.springernature.com/w685/springer-static/cover/journal/11430/67/8.jpg
- Stored image source: the original-resolution cover image attached to Figure 1 of the Peking University announcement below (1240 × 1654 pixels).
- The [Peking University research announcement](https://sess.pku.edu.cn/info/1291/4509.htm) identifies this work as the issue's cover article and describes the cover in its Figure 1 caption.
- Retrieved on 2026-12-01 and stored unchanged. The cover retains its original publisher/creator rights; no new license is asserted.
