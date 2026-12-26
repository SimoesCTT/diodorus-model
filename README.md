# Diodorus OCR Model

![Diodorus](docs/cover.png)

The reading models behind **Diodorus**, the OCR tool that turns PDFs
and photos into Markdown, tables and JSON — offline, on your own
machine.

**Download the light-tier weights:** [latest release](https://github.com/SimoesCTT/diodorus-model/releases/latest)
**Get the app:** [Diodorus OCR](https://github.com/SimoesCTT/diodorus-ocr)
**Page:** https://simoesctt.github.io/diodorus-model/

## Model card

| | Light tier (default, in the release) | High-accuracy tier (Pro) | Vision engine (Pro) |
|---|---|---|---|
| Detection | 4.7 MB, 79.0 Hmean | 84.3 MB, 83.8 Hmean | — |
| Recognition | English ~14 MB, 85.3 avg accuracy; multilingual 16 MB, 81.29 | 81 MB, 86.38 avg accuracy | 0.9B vision-language model |
| Document parsing | Lines + boxes; Diodorus rebuilds headings, paragraphs, tables | Same, more accurate | Whole-page layout, tables, formulas, charts to Markdown/JSON |
| Benchmark | Published detection/recognition tables | Published tables | 97.44 OmniDocBench v1.6; 94.67 on photographed pages |
| Licence | Apache License 2.0 | Apache License 2.0 | Apache License 2.0 |

Languages: English, Simplified and Traditional Chinese, Japanese in the
main recognition models; per-script models for Latin scripts, Korean,
Cyrillic, East Slavic, Arabic, Devanagari, Thai, Greek, Tamil and
Telugu. Handwriting, vertical text and rare characters are supported,
with accuracy varying by scenario.

## Download

Release assets:

- `diodorus-light-weights.zip` — detection model plus English and
  multilingual recognition models (inference files, unmodified)
- `LICENSE` — Apache License 2.0
- `ATTRIBUTION.md` — upstream attribution
- `SHA256SUMS.txt` — checksums

```bash
curl -LO https://github.com/SimoesCTT/diodorus-model/releases/latest/download/diodorus-light-weights.zip
unzip diodorus-light-weights.zip
```

Most people should not download weights by hand: install
[Diodorus](https://github.com/SimoesCTT/diodorus-ocr) and run
`diodorus setup`; it fetches the runtime and models for you.

## Use it

The easy way is the **Diodorus CLI**: point it at a PDF or photo and
get Markdown back. Free demo: one file at a time, 3 files a day, first
3 pages, English. **Diodorus Pro US$9/month** for batch folders,
unlimited pages, JSON/CSV export, the high-accuracy tier, the vision
engine and every language. **Subscribe to Diodorus Pro (US$9/month):** [Stripe checkout](https://buy.stripe.com/bJe3co42r7G10xj0nhbbG0B) or [Payhip](https://payhip.com/b/BoiKl). Your monthly unlock code is emailed after payment.
No refunds.

Developers may use the weights under Apache 2.0, including
commercially, keeping the licence and attribution notices.

## Honest limits

- These are the upstream models, mirrored and packaged unmodified —
  not a retrain. See `ATTRIBUTION.md`.
- Benchmark figures are the model publisher's published measurements,
  not independent testing by Diodorus.
- The vision engine is large and wants a GPU for comfortable speed.
- Handwriting and complex merged-cell tables remain hard; check
  important documents.

Built and packaged by Americo Simoes (OLYSSIPO). Support:
amexsimoes@gmail.com
