# Fold-X

[English](README.md) | [中文版](../README.md)

**Fold-X: a real-time multimodal analysis model trained at low cost—more accurate, faster, and more cost-efficient.**

Fold-X turns text and images into judgments, choices, and scores your application can use. Flash-1.3 text and image APIs are available now.

Fold-X Max has completed training.

[Request API access](docs/contact.md) · [API guide](docs/api.md) · [FAQ](docs/faq.md) · [Full showcase](https://skywalkerhm.github.io/Fold-X/en/index.html)

## Ten capabilities to explore

### 01 · Intelligence & strategic judgment — Go

Fold-X Flash plays White against DeepSeek on a 19×19 Go board. The game shows a sequence of decisions that depend on the position, the available moves, and their consequences.

[![Go](../assets/cases/go/result.jpg)](../assets/cases/go/fold-x-go-5x.mp4)

[Video and key frames](cases/01-go.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/01-go.html)

### 02 · Fast, accurate decisions — Super Mario

With enemies moving, terrain changing, and limited time to act, Fold-X repeatedly chooses whether to move, jump, or wait. The game runs on the left; the panel on the right shows the current state, selected action, and candidate scores.

[![Super Mario](../assets/cases/mario/jump.jpg)](../assets/cases/mario/fold-x-mario-5x.mp4)

[Video and key frames](cases/02-mario.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/02-mario.html)

### 03 · Decisions in complex environments — Robot courier

In an Unreal Engine city simulation, Fold-X makes ongoing decisions using weather, pedestrians, vehicles, signals, and task progress, completing three deliveries and returning to the station after each. Randomized changes in the scenario—and their effects on visibility, passage conditions, and interactions—inform ongoing decisions.


**5× playback · approx. 4 minutes · UE simulation**

[![Robot courier](../assets/cases/robot/returned.jpg)](../assets/cases/robot/foldx_three_orders_return_dynamic_20261117_v3_5x.mp4)

[Video and key frames](cases/03-robot.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/03-robot.html)

**Follow a target. Adapt along the way. Complete the delivery.**

In an Unreal Engine city simulation, Fold-X supports identifying and following a designated guide, maintaining task continuity when the target is temporarily occluded, and choosing whether to continue, slow down, or wait and observe until delivery is complete.

[Watch all scenarios and review results →](https://skywalkerhm.github.io/Fold-X/en/cases/03-robot.html#follow-delivery)

### 04 · Coordinated decisions — Traffic signal coordination

Fold-X participates in signal decisions across 62 intersections as simulated traffic conditions change. Releasing traffic at one junction affects downstream roads, so each local choice needs to be considered in the context of the wider network.

[![Traffic signal coordination](../assets/cases/traffic/overview.jpg)](../assets/cases/traffic/fold-x-traffic-62.mp4)

[Video and key frames](cases/04-traffic.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/04-traffic.html)

### 05 · Understanding images through language — Natural-language visual search

Describe an object, an activity, or a combination of conditions in natural language. Fold-X evaluates whether a scene matches. The monitoring application records matching frames, while video search returns candidate thumbnails and timestamps for review.

[![Natural-language visual search](../assets/cases/visual/monitor-results.jpg)](cases/05-visual.md)

[Video and key frames](cases/05-visual.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/05-visual.html)

### 06 · Image-guided understanding & recognition — Reference-image search

A reference image provides the visual target. The application compares it with an image collection or video frames, then displays candidates, scores, and video timestamps for review.

[![Reference-image search](../assets/cases/image-search/processing-speed.jpg)](../assets/cases/image-search/fold-x-image-search.mp4)

[Video and key frames](cases/06-image-search.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/06-image-search.html)

### 07 · Aesthetic understanding & close observation — Art appreciation and antique observation

The art demo explores how lines, color, composition, and spatial relationships shape the mood of paintings and photographs. The antique demo applies close visual observation to objects, distinguishing visible clues from questions that need further examination.

[![Art appreciation and antique observation](../assets/cases/art/interpretation.jpg)](cases/07-art.md)

[Video and key frames](cases/07-art.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/07-art.html)

### 08 · Fine-detail visual quality inspection — Bedding quality inspection: hair detection

The application supports bedding cleanliness checks by flagging fine, low-contrast hair candidates among fabric textures and folds, marking their locations, and opening enlarged views. The focus is visual quality inspection: spotting potential issues, locating the evidence, and supporting human review.

Turn details that require frame-by-frame searching into candidate locations for human review and records, with potential pilots in linen inspection and textile foreign-material screening.

[![Fine-detail visual quality inspection](../assets/cases/fine-detail/candidates.jpg)](../assets/cases/fine-detail/fold-x-fine-detail.mp4)

[Video, key frames, and application scope](cases/08-fine-detail.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/08-fine-detail.html)


### 09 · Video generation & cross-shot consistency

A 50-second science-fiction sample illustrates an exploration of one-click video generation, with attention to character appearance, settings, lighting and color across shots.

[ One-click video generation · Silent Payload ](cases/09-video-generation.md) · [Video](https://skywalkerhm.github.io/Fold-X/en/cases/09-video-generation.html)

### 10 · Depth estimation and 3D reconstruction

Estimate depth from a kitchen photo, or turn a short video taken around a stack of blocks into a 3D model you can rotate.

![Reconstructed 3D surface of the blocks, shown at relative scale.](../assets/cases/depth-workbench/blocks-surface.jpg)


[Case details](cases/10-depth-workbench.md) · [Open the depth workbench](https://121.41.214.107:8880/)

## What Fold-X can do

Fold-X turns task information, goals, and constraints into decisions that an application can act on or review. Inputs may include text, images, or structured state information, depending on the service interface. After an action, the application can return the updated state for the next decision.

| Application area | The decision task |
|---|---|
| Text and business documents | Classification, condition checks, evidence verification, scoring, and multi-item review, with attention to context, references, and domain-specific language in Chinese |
| Images and video | Screening candidates using a description or reference image, locating video segments, and examining visual details |
| Ongoing action and coordination | Choosing the next step in games, simulations, and workflows, or coordinating connected decision points as conditions change |

**API workflow: provide the task and options → receive a decision → act and return the updated state.** Flash-1.3 currently provides text and image APIs. Contact the team about Light and Pro availability; benchmark versions are not necessarily online service versions. More complex applications require scenario-specific integration and evaluation. The application remains responsible for execution permissions, fallbacks, and human review.

## Research behind the work

Three public preprints document the team's research on inference quality, efficiency evaluation, and mathematical task performance. They provide research context, rather than certification of the current Fold-X API or the ten demos.

- **[Virtual MoE — inference quality and reliability](https://arxiv.org/abs/2504.03739)**: studies inference quality and hallucination mitigation in a small-model setting. Its reported findings are specific to the evaluated model and tasks.
- **[SemanticFold — evaluating efficiency and capability together](https://arxiv.org/abs/2610.10304)**: examines whether different capability measures are preserved under compression. The measures can move in different directions; a gain in one does not establish a gain in all.
- **[Task presentation and execution paths shape LLM mathematical performance](https://arxiv.org/abs/2611.11102)**: studies how task presentation and available information affect mathematical answers, with paired comparisons showing task-dependent contributions.

These are arXiv preprints, not evidence of peer-review acceptance or independent product certification. Consult each paper for its experimental conditions and limitations. No unpublished implementation details are included here.

## Benchmark appendix

Benchmark results demonstrate Fold-X’s ability to make decisions from text, locate objects in images, and judge quantities and spatial relationships.

[Explore the benchmark appendix](appendices/benchmarks.md)

## Get started

Request API access or discuss your task with [Mr. Liu — msfocus@gmail.com](mailto:msfocus@gmail.com) or [Mr. Huang — huangminl4@hotmail.com](mailto:huangminl4@hotmail.com).

[Contact details and phone numbers](docs/contact.md) · [API availability and usage](docs/api.md) · [FAQ](docs/faq.md)

General product questions can be posted in this repository’s **Issues** tab when enabled. Keep keys and customer data out of public messages. Use email for private conversations.

---

This repository contains product information, benchmark references, and demonstration media. Core implementation and model weights are not published here. Third-party media credits are listed in the relevant case notes.

