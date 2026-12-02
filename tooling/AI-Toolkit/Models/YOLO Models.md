---
aliases:
  - You Only Look Once
  - YOLO
date_created: 2026-11-30
date_modified: 2026-12-02
expanded_acronym: You Only Look Once
tags:
  - AI-Model-Series
  - AI-Models
  - Computer-Vision
cf_last_run: 2026-12-02T05:58:03.483Z
cf_last_run_model: Perplexity sonar-pro
cf_retrieved_source_count: 6
cf_last_run_retrieval: 2026-12-02T05:58:03.483Z
---

[[Vocabulary/Computer Vision|Computer Vision]]
[[Tooling/AI-Toolkit/Data Augmenters/Ultralytics|Ultralytics]]

## Value Proposition & Features

YOLO Models refers to Ultralytics’ real-time computer-vision model family and surrounding software platform, rather than a standalone company; Ultralytics describes YOLO as supporting open-source development, model training, annotation, and deployment. [^7teokl] The current product positioning emphasizes fast, practical vision inference across edge devices, cloud workflows, and enterprise deployments. [^7teokl]

Core capabilities include object detection, instance and semantic segmentation, image classification, pose estimation, oriented bounding boxes, and monocular depth estimation. [^n332nm] The model family spans nano through extra-large variants, trading inference speed and resource consumption against accuracy. [^7teokl]

- Real-time object detection and tracking [^7teokl]
- Instance and semantic segmentation [^n332nm]
- Image classification [^n332nm]
- Human-pose estimation [^n332nm]
- Oriented bounding-box detection for aerial and top-down imagery [^n332nm]
- Monocular depth estimation [^n332nm]
- Training, validation, prediction, and export workflows [^9ookav]
- Deployment on cloud, GPUs, edge accelerators, and embedded devices [^n332nm] [^z3rslt]

## Product Roadmap / Announcements

As of December 1, 2026,

- **November 27, 2026:** Ultralytics announced YOLO26-[[Vocabulary/OCR|OCR]], which performs optical-character recognition in a single pass. [^en6cqc]
- **November 26, 2026:** Ultralytics v8.4.219 updated architecture and fine-tuning guidance to align documentation with YOLO26 configurations and trainer behavior. [^wp7zsy]
- **November 20, 2026:** Ultralytics v8.4.216 added YOLO support for STM32 devices through ST Edge AI export and addressed AMD Radeon training performance. [^z3rslt]
- **November 7, 2026:** Ultralytics v8.4.204 introduced built-in high-resolution tiling for training, validation, and prediction. [^81vqjb]

## Recent Developments

Ultralytics has been expanding YOLO26 toward edge inference, including [[organizations/AMD|AMD]] ROCm and MIGraphX support for training and ONNX deployment. [^n332nm] The company also highlighted NMS-free YOLO26 detection optimized for low-power edge and retail-vision applications. [^g0l813]

# History and Origin Story

Ultralytics, founded in 2022 and headquartered in London, is the company associated with the modern Ultralytics YOLO software ecosystem. [^E1] The ecosystem includes earlier YOLOv5 and YOLOv8 releases, while the official site recommends YOLO26 for new projects and continues supporting YOLO11, YOLOv8, and YOLOv5 for existing workflows. [^7teokl]

# Market Sizing

## Category, Market Size, and Category Growth

YOLO Models sits in the computer-vision and edge-AI software categories, covering model development, inference, and deployment across detection, segmentation, pose, classification, and depth tasks. [^n332nm] [^7teokl] No reliable source found in the available results for a defensible third-party estimate of the addressable market size or category growth rate.

## Pricing

| Tier | Price | Notes |
|---|---:|---|
| Free | $0 subscription | Cloud training and deployments consume credits. [^7teokl] |
| Pro | $29 per seat/month | Ultralytics Platform pricing. [^9ookav] |
| Enterprise | Custom | Organization-sized licensing covering current and future YOLO models during the license term. [^7teokl] [^9ookav] |

## Revenue Trajectory Estimates

No reliable public revenue or ARR estimate was found in the available results.

# Competitive Landscape

## Who it's for, who it's not for

YOLO Models is aimed at developers, machine-learning teams, and enterprises that need deployable real-time vision models across cloud, GPU, embedded, and low-power edge environments. [^n332nm] [^7teokl] It is less suitable for teams seeking only a general-purpose language model or a fully managed computer-vision service with no model-training or deployment workflow.

## Viable Alternatives

- **YOLO-NAS:** A quantization-friendly detector developed by Deci AI using neural architecture search. [^9ookav]
- **YOLOv9:** A real-time detector using Programmable Gradient Information and GELAN. [^9ookav]
- **YOLO12:** An attention-centric detector using Area Attention and R-ELAN. [^9ookav]
- **YOLOv7:** An earlier real-time detector that can be compared with YOLOv6 on architecture, COCO performance, and TensorRT speed. [^9ookav]
- **Custom computer-vision stacks:** Useful when an organization needs proprietary architectures or task-specific deployment controls beyond the supported Ultralytics workflows.

## Competitor Table

| Competitor | Description |
|---|---|
| [YOLO-NAS](https://docs.ultralytics.com/models/yolo-nas/) | Deci AI detector designed for quantization-friendly deployment and built with neural architecture search. [^9ookav] |
| [YOLOv9](https://docs.ultralytics.com/models/yolov9/) | Real-time detector based on Programmable Gradient Information and GELAN. [^9ookav] |
| [YOLO12](https://docs.ultralytics.com/models/yolo12/) | Attention-centric YOLO detector using Area Attention and R-ELAN. [^9ookav] |
| [YOLOv7](https://docs.ultralytics.com/compare/yolov7-vs-yolov6/) | Earlier real-time detection family used as a benchmark and comparison point for later YOLO variants. [^9ookav] |


***

# Sources

[^n332nm]: 2026, Nov 06. [ultralytics.com](https://www.ultralytics.com/). [Ultralytics YOLO and AMD: Embedded AI Recap from Dublin](https://www.ultralytics.com/blog/ultralytics-yolo-amd-embedded-ai-dublin). Updated: 2026, Nov 26. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^z3rslt]: 2026, Nov 20. [community.ultralytics.com](https://community.ultralytics.com/). [New Release: Ultralytics v8.4.216 - Discussion](https://community.ultralytics.com/t/new-release-ultralytics-v8-4-216/2315). Updated: 2026, Nov 29. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^wp7zsy]: 2026, Nov 26. [community.ultralytics.com](https://community.ultralytics.com/). [New Release: Ultralytics v8.4.219 - Discussion](https://community.ultralytics.com/t/new-release-ultralytics-v8-4-219/2324). Updated: 2026, Nov 30. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[4]: 2026, Nov 15. [community.ultralytics.com](https://community.ultralytics.com/). [New Release: Ultralytics v8.4.213](https://community.ultralytics.com/t/new-release-ultralytics-v8-4-213/2310). Updated: 2026, Dec 01. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^81vqjb]: 2026, Nov 07. [community.ultralytics.com](https://community.ultralytics.com/). [New Release: Ultralytics v8.4.204](https://community.ultralytics.com/t/new-release-ultralytics-v8-4-204/2300). Updated: 2026, Nov 20. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^en6cqc]: 2026, Nov 27. [community.ultralytics.com](https://community.ultralytics.com/). [Ultralytics YOLO26-OCR is live 🚀 - Resources - Ultralytics](https://community.ultralytics.com/t/ultralytics-yolo26-ocr-is-live/2328). Updated: 2026, Dec 01. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^7teokl]: [ultralytics.com](https://www.ultralytics.com/). [Ultralytics YOLO: The Leader in Real-Time Computer Vision](https://www.ultralytics.com/?ref=onei.ai). Updated: 2026, Nov 23. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^g0l813]: 2026, Nov 17. [ultralytics.com](https://www.ultralytics.com/). [Ultralytics New York Meetup: November 17, 2026](https://www.ultralytics.com/events/ultralytics-meetup-new-york). Updated: 2026, Nov 30. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[^9ookav]: [docs.ultralytics.com](https://docs.ultralytics.com/). [Ultralytics Docs](https://docs.ultralytics.com/llms.txt). Updated: 2026, Dec 01. Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.
[10]: 2026, Dec 01. [community.ultralytics.com](https://community.ultralytics.com/). [New Release: Ultralytics v8.4.224 - Discussion - Ultralytics](https://community.ultralytics.com/t/new-release-ultralytics-v8-4-224/2333). Generated: 2026, Dec 01. [Perplexity](https://www.perplexity.ai/) API response.

## Sources (retrieved)

[^E1]: [ultralytics.com](https://ultralytics.com/). [Ultralytics](https://ultralytics.com/). Generated: 2026, Dec 01. [Exa.ai](https://exa.ai) API response.
[^E2]: [yolo-insurance.com](https://yolo-insurance.com/). [Yolo Tech Insurance](https://yolo-insurance.com/). Generated: 2026, Dec 01. [Exa.ai](https://exa.ai) API response.
[^E3]: [yolobook.com](https://yolobook.com/). [Yolo Technology | YoloBook](https://yolobook.com/). Generated: 2026, Dec 01. [Exa.ai](https://exa.ai) API response.
[^E4]: [becauseyolo.io](https://becauseyolo.io/). [Yolo - You Only Live Once](https://becauseyolo.io/). Generated: 2026, Dec 01. [Exa.ai](https://exa.ai) API response.
[^E5]: [yola.com](https://yola.com/). [Yola.com](https://yola.com/). Generated: 2026, Dec 01. [Exa.ai](https://exa.ai) API response.
[^E6]: [yostlabs.com](https://yostlabs.com/). [Yost Labs](https://yostlabs.com/). Generated: 2026, Dec 01. [Exa.ai](https://exa.ai) API response.
