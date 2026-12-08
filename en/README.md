# Fold-X

[English](README.md) | [中文版](../README.md)

**Fold-X: a real-time multimodal analysis model trained at low cost—more accurate, faster, and more cost-efficient.**

Fold-X supports natural language video search, image retrieval, and visual inspection. Describe a scene to find the matching moment in a recording. In simulations, Fold-X also makes decisions as conditions change, from adjusting traffic signals to choosing a robot’s next move.

**Flash capability update · December 1**　Flash can check several conditions in one image and locate objects described in words. It returns a box for each match and an empty result when it finds none.

- **[Choose and coordinate actions](https://skywalkerhm.github.io/Fold-X/en/#01-go)** · 01–04　From choosing a move in Go to coordinating signals across 62 intersections.
- **[Find and interpret visual details](https://skywalkerhm.github.io/Fold-X/en/#05-visual)** · 05–08　Use words or a reference image to find a scene, examine an artwork, or inspect bedding.
- **[Generate video and reconstruct space](https://skywalkerhm.github.io/Fold-X/en/#video-generation)** · 09–10　Explore continuity across shots, estimate depth in a photo, and rotate a reconstructed 3D object.

[Open the interactive showcase](https://skywalkerhm.github.io/Fold-X/en/) · [API guide](docs/api.md)

## Explore the ten cases

### 01 · Strategic judgment — Go

Fold-X Flash plays White against DeepSeek on a 19×19 Go board. The game shows a sequence of decisions that depend on the position, the available moves, and their consequences.

[![Go](../assets/cases/go/result.jpg)](../assets/cases/go/fold-x-go-5x.mp4)

[Video and key frames](cases/01-go.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/01-go.html)

### 02 · Fast, accurate decisions — Super Mario

With enemies moving, terrain changing, and limited time to act, Fold-X repeatedly chooses whether to move, jump, or wait. The game runs on the left; the panel on the right shows the current state, selected action, and candidate scores.

[![Super Mario](../assets/cases/mario/jump.jpg)](../assets/cases/mario/fold-x-mario-5x.mp4)

[Video and key frames](cases/02-mario.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/02-mario.html)

### 03 · Decisions in a changing environment — Robot delivery and following

In a simulated city, Fold-X adapts to changes in weather, traffic, and pedestrian movement. The courier completes three deliveries, returning to the station after each. A separate demo shows the robot following a guide who is briefly obscured.


**5× playback · approx. 4 minutes · UE simulation**

[![Robot courier](../assets/cases/robot/returned.jpg)](../assets/cases/robot/foldx_three_orders_return_dynamic_20261117_v3_5x.mp4)

[Video and key frames](cases/03-robot.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/03-robot.html)

**Follow a target. Adapt along the way. Complete the delivery.**

In an Unreal Engine city simulation, Fold-X supports identifying and following a designated guide, maintaining task continuity when the target is temporarily occluded, and choosing whether to continue, slow down, or wait and observe until delivery is complete.

[Watch all scenarios and review results →](https://skywalkerhm.github.io/Fold-X/en/cases/03-robot.html#follow-delivery)

### 04 · Coordinated decisions — Traffic signals

Fold-X participates in signal decisions across 62 intersections as simulated traffic conditions change. Releasing traffic at one junction affects downstream roads, so each local choice needs to be considered in the context of the wider network.

[![Traffic signal coordination](../assets/cases/traffic/overview.jpg)](../assets/cases/traffic/fold-x-traffic-62.mp4)

[Video and key frames](cases/04-traffic.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/04-traffic.html)

### 05 · Visual search with language — Monitoring and video search

Describe what you want to find. Flash checks sampled frames for a match. In the recording search app, you can jump to a match, preview it, and export the clip. For a live feed, the monitoring service can send a snapshot when your condition is met.

[![Natural-language visual search](../assets/cases/visual/monitor-results.jpg)](cases/05-visual.md)

[Video and key frames](cases/05-visual.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/05-visual.html)

### 06 · Visual search by example — Reference-image search

A reference image provides the visual target. The application compares it with an image collection or video frames, then displays candidates, scores, and video timestamps for review.

[![Reference-image search](../assets/cases/image-search/processing-speed.jpg)](../assets/cases/image-search/fold-x-image-search.mp4)

[Video and key frames](cases/06-image-search.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/06-image-search.html)

### 07 · Interpreting visual details — Art and antiques

The art demo explores how lines, color, composition, and spatial relationships shape the mood of paintings and photographs. The antique demo applies close visual observation to objects, distinguishing visible clues from questions that need further examination.

[![Art appreciation and antique observation](../assets/cases/art/interpretation.jpg)](cases/07-art.md)

[Video and key frames](cases/07-art.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/07-art.html)

### 08 · Fine-detail quality inspection — Finding hairs on bedding

On wrinkled or patterned bedding, the application flags possible strands of hair, marks their locations, and shows a magnified view for inspection.

Turn details that require frame-by-frame searching into candidate locations for human review and records, with potential pilots in linen inspection and textile foreign-material screening.

[![Fine-detail visual quality inspection](../assets/cases/fine-detail/candidates.jpg)](../assets/cases/fine-detail/fold-x-fine-detail.mp4)

[Video, key frames, and application scope](cases/08-fine-detail.md) · [Open player](https://skywalkerhm.github.io/Fold-X/en/cases/08-fine-detail.html)


### 09 · Video generation and cross-shot consistency

A 50-second science-fiction sample illustrates an exploration of one-click video generation, with attention to character appearance, settings, lighting and color across shots.

![One-click video generation · Silent Payload](../assets/cases/video-generation/ship.png)

[One-click video generation · Silent Payload](cases/09-video-generation.md) · [Video](https://skywalkerhm.github.io/Fold-X/en/cases/09-video-generation.html)

### 10 · Depth estimation and 3D reconstruction

Estimate depth from a kitchen photo, or turn a short video taken around a stack of blocks into a 3D model you can rotate.

![Reconstructed 3D surface of the blocks, shown at relative scale.](../assets/cases/depth-workbench/blocks-surface.jpg)


[Case details](cases/10-depth-workbench.md) · [Open the depth workbench](https://121.41.214.107:8880/)

## Using the API

Text tasks include classification, evidence checks, and scoring, including tasks that rely on context and specialist terminology in Chinese.

**One order, five questions**　In a Flash API test, a single request described a paid order whose customer had received the invoice while the parcel was still in the warehouse. Flash marked the order as paid, the invoice as received, and the parcel as unshipped. It also selected “ship” as the next action and “awaiting shipment” as the order stage.

Flash-1.3 accepts text and images. Send a task and its options, then use the returned judgment in your application. Your application handles permissions, fallbacks, and human review. Fold-X Max has completed training. Contact the team about model availability.

[API guide](docs/api.md) · [Request access](docs/contact.md) · [FAQ](docs/faq.md)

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

