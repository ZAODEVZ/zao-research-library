---
topic: baidu-unlimited-ocr-scanned-pdfs
type: research
status: draft
last-validated: 2026-11-05
related-docs: [2411]
original-query: "Zaal DM (5 Nov 2026): Instagram reel by kayvon.ai, https://www.instagram.com/reel/DehD9WBq0Qb/, Baidu 'Unlimited OCR', free, runs on your own computer, reads a whole scanned PDF in one shot. Research"
tier: standard
---
# 2422 - Baidu Unlimited-OCR: free model that turns scanned PDFs into markdown; whole-PDF mode needs a big NVIDIA GPU
**Verdict:** TRY. Free demo now for non-private scans. On IMan's PC it runs on CPU through llama.cpp (no Python, same family as our whisper.cpp), but only one page at a time. The "whole PDF in one shot" part needs an NVIDIA GPU and Python. Nothing to pay for. For a handful of pages, Claude Code already reads scans; Unlimited-OCR is for bulk and private stacks.
From IMan, 5 Nov 2026

## What it is
- Real name: **Unlimited-OCR** ("Unlimited OCR Works"), by Baidu. The reel's name is right. https://huggingface.co/baidu/Unlimited-OCR
- v1 out 22 June 2026. **Unlimited-OCR-2** out 27 Oct 2026, after the reel, same size. https://github.com/baidu/Unlimited-OCR
- Built on DeepSeek-OCR. A new attention trick (R-SWA) lets it "transcribe dozens of pages of documents in a single forward pass" within 32K tokens. https://arxiv.org/abs/2606.23050
- v2 adds SR-SWA: memory and speed stay nearly flat as the document grows. https://huggingface.co/baidu/Unlimited-OCR-2
- Not PaddleOCR-VL. That is a different Baidu model: 0.9B, Apache-2.0, 109 languages, page by page. https://huggingface.co/PaddlePaddle/PaddleOCR-VL
- Popular: about 4.75M downloads last month (v1), GitHub about 30.6k stars. https://huggingface.co/baidu/Unlimited-OCR, https://github.com/baidu/Unlimited-OCR

## The facts Zaal asked for
| Question | Answer | Source |
|---|---|---|
| Size | 3B parameters, BF16 | https://huggingface.co/baidu/Unlimited-OCR |
| Licence | MIT: free, commercial use allowed | https://huggingface.co/baidu/Unlimited-OCR |
| Languages | tagged "multilingual", no list published | https://huggingface.co/baidu/Unlimited-OCR-2 |
| Input | page images or a PDF rendered to images (PyMuPDF, 300 DPI in the examples) | https://huggingface.co/baidu/Unlimited-OCR |
| Pages per pass | no hard cap; server mode splits into 10-page windows by default, one setting turns that off | https://github.com/baidu/Unlimited-OCR |
| Output | text with a page marker per page, converted to clean markdown; demo also shows layout boxes | https://huggingface.co/spaces/baidu/Unlimited-OCR-2/blob/main/app.py |
| Tables | not documented; test on our own forms | https://github.com/baidu/Unlimited-OCR |
| Official hardware | NVIDIA A800 80 GB, CUDA; no minimum and no CPU path in the official docs | https://github.com/baidu/Unlimited-OCR |
| Official install | Python 3.10 to 3.12, torch, transformers, or a custom SGLang / vLLM server | https://huggingface.co/baidu/Unlimited-OCR-2 |

## Free demo
- v1: https://huggingface.co/spaces/baidu/Unlimited-OCR (one page per GPU call; a PDF is split into pages). https://huggingface.co/spaces/baidu/Unlimited-OCR/blob/main/app.py
- v2: https://huggingface.co/spaces/baidu/Unlimited-OCR-2 (whole PDF, up to 20 pages per run). https://huggingface.co/spaces/baidu/Unlimited-OCR-2/blob/main/app.py
- Both run on free shared GPUs (ZeroGPU, A10G). Free quota is small: 2 min a day signed out, 5 min signed in. Same app.py.
- Uploads go to Hugging Face servers. Fine for public paperwork, not for signed forms with names, addresses or bank details.

## Can it run on IMan's PC (Windows, no big GPU, no Python)?
- Yes, page by page. llama.cpp added v1 on 24 June 2026 (PR 24969, merged). https://github.com/ggml-org/llama.cpp/pull/24969
- llama.cpp ships ready Windows builds, including CPU-only and Vulkan zips. No Python, no compile. https://github.com/ggml-org/llama.cpp/releases
- Files: Q4_K_M model 1.82 GiB plus vision file 0.77 GiB, about 2.6 GiB total. https://huggingface.co/sahilchachra/Unlimited-OCR-GGUF
- Catch: llama.cpp ignores the special attention, so the whole-PDF-in-one-pass mode is not there; that is in an open follow-up PR. https://github.com/ggml-org/llama.cpp/pull/24969
- Speed: one GGUF publisher reports 6 to 10 s per page, hardware not named. Expect slower on IMan's CPU. https://huggingface.co/42ailab/Unlimited-OCR-GGUF
- Dense pages can loop; use temp 0 and repeat penalty 1.05. Stay at Q4_K_M or higher for accuracy. https://huggingface.co/sahilchachra/Unlimited-OCR-GGUF
- Ollama: some cards give an Ollama command, but support is not confirmed. Skip Ollama. https://huggingface.co/42ailab/Unlimited-OCR-GGUF

## Next to what we already use
| Tool | Runs where | Install | Good for |
|---|---|---|---|
| whisper.cpp (ours, audio) | IMan's PC, CPU | one exe, no Python | calls and Spaces audio |
| Unlimited-OCR via llama.cpp | IMan's PC, CPU | one zip plus 2.6 GiB of files, no Python | private scans, many pages, offline |
| Unlimited-OCR official | NVIDIA GPU | Python, torch, transformers or SGLang | whole PDF in one pass |
| Claude Code (already paid) | in a session | nothing | a few pages, read and acted on at once. https://docs.claude.com/en/docs/build-with-claude/pdf-support |

## Where it helps the ZAO
| Use | Path | Why |
|---|---|---|
| Signed artist licence forms (Jango play-rights form for ZAO MixZ) | local llama.cpp | signatures and personal data stay on the PC; text goes into the rights sheet |
| Contracts and receipts for zao-finance | local llama.cpp | private money data never leaves the PC |
| ZAOstock paperwork (venue, vendor, permit forms) | demo for public forms, local for signed ones | gets searchable markdown into the organizing record |
| Old scanned PDFs for the ZAOfractal whitepaper bibliography | v2 demo, 20 pages a run | public papers, markdown quotes and page refs for citations |

## Cheapest path
1. Now, free: drop one public scan into the v2 demo and check tables and handwriting.
2. If it reads our forms well: download the llama.cpp Windows CPU zip and the Q4_K_M plus mmproj files, run it on one Jango form.
3. Skip the GPU and Python route until we have hundreds of pages a month. No paid tool beats Claude Code here.

Sources: https://huggingface.co/baidu/Unlimited-OCR, https://huggingface.co/baidu/Unlimited-OCR-2, https://github.com/baidu/Unlimited-OCR, https://arxiv.org/abs/2606.23050, https://huggingface.co/spaces/baidu/Unlimited-OCR, https://huggingface.co/spaces/baidu/Unlimited-OCR-2, https://github.com/ggml-org/llama.cpp/pull/24969, https://github.com/ggml-org/llama.cpp/releases, https://huggingface.co/sahilchachra/Unlimited-OCR-GGUF, https://huggingface.co/42ailab/Unlimited-OCR-GGUF, https://huggingface.co/PaddlePaddle/PaddleOCR-VL
