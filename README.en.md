# AURORAL Nostalgia v1.3

> Krea 2 cinematic-light LoRA — fixed outfit artifacts and split-face lighting defects; cleaner, more orderly image quality.

**Free for everyone since 2026-12-23** — all four tiers are available below.
[简体中文](README.md) ｜ English

## Download

| Tier | File (GitHub Release, ASCII name) | Size | SHA-256 |
| --- | --- | ---: | --- |
| r128 (full) | `krea2_auroraNostalgia-AURORAL-1.3.safetensors` | 872 MB | `DC87705D07C57DAB54591730E9DD5671F24E39D568625EAE3170AA49EC89CE4F` |
| r64 | `krea2_auroraNostalgia-AURORAL-1.3_r64.safetensors` | 436 MB | `EE9CB6A9D137D3D62E4041C0020EE5D5F0A2A27CAD136EAE3F716EABBD15ADBA` |
| r32 | `krea2_auroraNostalgia-AURORAL-1.3_r32.safetensors` | 218 MB | `A4134FC0B6FF4EFDC8FD7B0D89338DA7B8ED64CFD1D638A6ACF3FD195019171A` |
| r16 | `krea2_auroraNostalgia-AURORAL-1.3_r16.safetensors` | 109 MB | `92E512E5C7095D39E9F31F73C738E4F720F83E01816C8F9CF1845B1EA4CC3A7C` |

**Load exactly one file — do not stack them. r128 (full weights) is recommended for best quality.**

Where to download:
- **GitHub Release** (ASCII filenames, same SHA-256 as above): <https://github.com/AURORAL793/AURORAL-Nostalgia-v1.3/releases/tag/v1.3>
- **Hugging Face** (original Chinese filenames): <https://huggingface.co/wangyunf/AURORAL-Nostalgia-v1.3> ｜ China mirror: <https://hf-mirror.com/wangyunf/AURORAL-Nostalgia-v1.3>
- **Civitai**: <https://civitai.com/models/3001800?modelVersionId=3518667>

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
| **v1.3** | **Outfit / split-face fixes + quality upgrade** | **Free (since 2026-12-23)** |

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
