# Attribution and licence

The Diodorus OCR Model weights are the **PP-OCRv5** text detection and
recognition models from **PaddleOCR** by the PaddlePaddle team
(Baidu), redistributed unmodified under the Apache License 2.0.

- Upstream project: https://github.com/PaddlePaddle/PaddleOCR
- Light-tier weights in the release, fetched from the upstream model
  hub by the mirror workflow in `.github/workflows/mirror.yml`:
  - `PP-OCRv5_mobile_det` — https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_det
  - `en_PP-OCRv5_mobile_rec` — https://huggingface.co/PaddlePaddle/en_PP-OCRv5_mobile_rec
  - `PP-OCRv5_mobile_rec` — https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_rec
- High-accuracy tier (`PP-OCRv5_server_det`, `PP-OCRv5_server_rec`)
  and the document vision engine (PaddleOCR-VL, 0.9B) are fetched by
  the Diodorus app from the upstream hosts on request; they are not
  mirrored in this repository's release.
- Licence: Apache License 2.0 (full text in `LICENSE`)
- Benchmark sources: the PP-OCRv5 detection/recognition tables at
  https://www.paddleocr.ai/v3.0.0/en/version3.x/pipeline_usage/OCR.html
  and the PaddleOCR-VL model card / technical report (OmniDocBench).

Diodorus branding, the Rust CLI, the layout/table reconstruction and
this packaging are by Americo Simoes (OLYSSIPO). The weights
themselves remain Apache 2.0; anyone may use them commercially with
attribution.
