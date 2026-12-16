# DRONE-MAP (SkyMap) — "Google Maps for delivery drones"

**Repo:** [vvvvvivekkk/DRONE-MAP](https://github.com/vvvvvivekkk/DRONE-MAP) · **Licence:** Apache-2.0 (code) · **Status (15 Dec 2026):** working prototype with first real-data results (GPU-trained) · **Context:** major project (Review 1 deck in `docs/reviews/`) · **Siblings:** [agri-sync](agri-sync.md), [weed detection](weed-detection-for-crops.md), [UAV](uav-tello-face-recognition.md) · **Tier:** ⭐ Flagship — robotics / applied CV

## Intro
SkyMap answers the three questions a delivery drone faces on every flight: **which way do I fly** (3D voxel city map + 3D A* planner), **what's in front of me** (a 9-class camera detector) and **what do I do about it** (a mission loop that re-plans around birds and drones, finds a safe rooftop spot, drops the parcel and flies home). It trains its detector mostly on free, perfectly labelled synthetic Indian city scenes, completed with real public drone datasets.

## Problem / motivation
Urban drone delivery in India needs low-altitude perception and planning (power lines, birds, other drones, rooftop clutter) that public maps and datasets don't cover, and hand-labelling thousands of aerial images is the expensive bottleneck.

## Tech stack
Python 3.11, procedural world + renderer (`skymap/world.py`, `render.py`; optional Blender script), Ultralytics YOLO11, PyTorch CUDA, ONNX + TensorRT export, FastAPI inference service (+ Dockerfile, docker-compose), a Python SDK (`sdk/dronemap_sdk`: client, edge runtime, MAVLink bridge), Jetson guide, GitHub Actions CI, pytest (21 tests), Windows batch scripts for resumable overnight GPU training.

## Detector classes (9)
person, vehicle, bird, drone, tree, building, rooftop clutter, power line, safe landing spot.

## Architecture and end-to-end flow
```
synthetic cities ──► teacher model ──► completes labels on real datasets
        │                                        │
        └───────────────► final model ◄──────────┘   (validated on real images only)
                              │
                     ONNX / TensorRT ──► mission simulator / Jetson / REST API
```
Resumable pipeline stages (`train_gpu.bat`, `scripts/pipeline.py`):
1. **synth** — render ~8,000 synthetic drone images with perfect labels (city scene packs for Hyderabad, Delhi, coastal Chennai).
2. **teacher** — train YOLO11 on synthetic only.
3. **real** — download and convert VisDrone; converters for Stanford Drone, Semantic Drone, UAVid, AeroScapes, Anti-UAV/AOT, Det-Fly, TTPLA (`skymap/datasets/`).
4. **complete** — the teacher fills in classes a real dataset never labelled (VisDrone has people and cars but no trees or roofs), never overwriting human labels (`scripts/complete_labels.py`).
5. **mix** — synthetic + real (real ×3) for training, **real-only validation** so the score is honest.
6. **final** — fine-tune from the teacher.
7. **export** — ONNX (+ TensorRT).
8. **mission** — fly a simulated delivery with the trained model as the eyes (`skymap/mission.py`, `occupancy.py`, `planner.py`), output a GIF.
Also: `autolabel_video.py` pre-labels your own drone footage for correction in CVAT/Label Studio.

## Results so far
- **Real-data detection (Review 1, slide 11, 15 Dec 2026):** on 548 real VisDrone validation photos, mAP50 **0.33** with the proposed method (synthetic + real + teacher label-fill) vs **0.22** synthetic-only; per class: vehicles 0.77, people 0.52 (synthetic-only people: 0.03). Real-only and synthetic+real baselines still TBD for Review 2.
- **Missions (3 simulated 300 m cities):** oracle vision 3/3 delivered, closest gap 4.0 m, 13 re-plans; pilot model (5 epochs) 1/1, gap 8.3 m, 26 re-plans; proposed model 1/1, gap 7.2 m, 22 re-plans.
- Synthetic generator: 9 classes, ~24 images/s on 2 CPU cores.
- Planner: 3D route through a 300 m city in ~3 s.
- Missions with perfect vision: 3/3 seeds delivered and returned, 0 collisions, closest bird 4–8.5 m.
- With a 1-epoch CPU smoke model: delivered, but saw **no birds** and passed one at 2 m. This honestly shows why the GPU-trained model is needed.
- Real-data pipeline tested on VisDrone val (548 images, 38,759 boxes).

## Strengths
- End-to-end system thinking: data generation → labelling strategy → training → export → planning → mission simulation → SDK/API.
- Clever label-completion (teacher fills only missing classes) and real-only validation.
- Product thinking (`docs/PRODUCT.md`, `PITCH.md`, roadmap) and attention to dataset licences.

## Limitations
- Real-only and synthetic+real baselines not run yet (needed to prove the method beats simply using real data); only 1 mission seed for the trained models.
- Simulated missions only; no real flight with the planner. The MAVLink bridge is untested on hardware.
- Synthetic-to-real gap not yet quantified.
- Many Windows `.bat`/`.ps1` helper scripts clutter the root; move them into `scripts/windows/`.

## Improved README summary (suggested)
> **SkyMap** gives delivery drones a 3D map to plan with, a 9-class detector to see birds, drones, power lines and safe landing spots, and a mission loop to deliver and return. The detector is trained on procedurally generated Indian city scenes plus real drone datasets whose missing labels are completed by a synthetic-trained teacher, and it is validated on real images only. Exports to ONNX/TensorRT for Jetson; FastAPI + SDK with a MAVLink bridge.

## Real brief
**Resume bullets**
- Built SkyMap, a delivery-drone autonomy prototype: procedural Indian-city generator with perfect labels, 3D voxel occupancy map and A* planner, and a mission loop that re-plans around birds and drones and lands on detected safe rooftop spots.
- Designed a synthetic-to-real training pipeline for a 9-class YOLO11 detector: synthetic teacher, label completion on 8 public drone datasets without overwriting human labels, real-only validation, ONNX/TensorRT export for Jetson, FastAPI service and a Python SDK with a MAVLink bridge.

**30-second pitch:** "Delivery drones need to see things maps don't show, like birds and power lines, and labelling aerial images is expensive. SkyMap renders synthetic Indian cities where every label is free, trains a teacher model, uses it to fill gaps in real datasets, and validates only on real images. Then a planner and mission loop use that detector to fly a full simulated delivery."

**Likely interview questions:** How do you measure and close the sim-to-real gap? Why validate only on real data? How does label completion avoid confirmation bias? How would you run this within a Jetson's latency budget? How does the planner react to a moving bird?
