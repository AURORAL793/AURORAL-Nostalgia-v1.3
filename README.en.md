# AURORAL Nostalgia v1.3

> Krea 2 cinematic-light LoRA — fixed outfit artifacts and split-face lighting defects; cleaner, more orderly image quality.

[简体中文](README.md) ｜ English

## Status: Early access (2026-12-16 → 2026-12-22)

- **Early access window**: 2026-12-16 through 2026-12-22, **2500 Buzz** on Civitai;
- **Free from 2026-12-23**: the four weight tiers will be published in this repository (Release + docs) on that date;
- **This repository currently contains no weight files** — only documentation and usage notes. During early access, get v1.3 on Civitai.

### Where to get it

- **Civitai (2500 Buzz during early access; free from 12-23)**: <https://civitai.com/models/3001800?modelVersionId=3518667>
- **Store (China, Alipay / WeChat Pay, easier file delivery)**: <https://auroral.wsells.com/>
- **Xiaohongshu / RED**: search 「云霄天宫」 → <https://xhslink.com/o/4DNdcv0H70L>
- **Direct from the author**: message [@qingjiubenqing](https://civitai.com/user/qingjiubenqing) on Civitai, or QQ / email 1907927628@qq.com

> Buying during early access = supporting the author + getting v1.3 seven days early. Otherwise just wait for the free release on 2026-12-23.

## Fixes & improvements in v1.3

- Fixed **clothing / outfit artifacts** — more accurate garment structure and detail
- Fixed **split-face lighting artifacts** — even facial lighting, no harsh half-face shadow
- Improved **image quality** — cleaner, tidier, more orderly composition

> Note: split-face lighting issues and uneven facial lighting mainly come from the base model (Krea 2) itself, not from this LoRA; v1.3 mitigates and improves them.

## Versions at a glance

| Version | Focus | Price |
| --- | --- | --- |
| v1.0 | Original dual-style (anime / realistic) | Free |
| v1.1 | Dual-style refinement (recommended free version) | Free |
| v1.2 | Semi-realism locked variant | 1000 Buzz |
| **v1.3** | **Outfit / split-face fixes + quality upgrade** | **2500 Buzz early access; free from 2026-12-23** |

## File tiers (available from 2026-12-23)

| Tier | Size | Notes |
| --- | ---: | --- |
| r128 | 872 MB | Full weights; best for large images / close-ups |
| r64 | 436 MB | Recommended daily driver; half the size, visually almost identical |
| r32 | 218 MB | Light tier for low VRAM / batches |
| r16 | 109 MB | Smallest; drafts / very low VRAM |

Load exactly one file — do not stack them.

## Usage (Krea 2)

- Base model: Krea 2 Turbo `krea2_turbo_nvfp4` (or any Krea 2 base)
- Text encoder: `qwen3vl_4b` (`type=krea2`); VAE: `qwen_image_vae`
- LoRA node: `LoraLoaderModelOnly`, `strength_model = 1.0` (1.0–1.5)
- Sampler: euler / simple / 10 steps / CFG 1.0 / short side 1024
- Negative prompt: leave empty
- Prompt: six-block long-form (subject → shot → light → background → palette → style); no trigger words required

Beginner tutorial (Bilibili, Chinese, general workflow): [极光旧梦 1.1 使用教程](https://www.bilibili.com/video/BV15zk9zeEpU/)

## Docs

- Older versions (v1.0 / v1.1 / v1.2) docs and downloads: <https://github.com/AURORAL793/AURORAL-Nostalgia>
- Prompt guide, version comparison and checksums: see `docs/` in the old repo

## License

- **Allowed**: commercial renders, derivatives, merging/editing, client work
- **Not allowed**: reselling or redistributing the model files (or derived weights)
- No credit required for renders, but tagging the model name is appreciated
