# agri-sync — synthetic data for Indian crop drone perception

**Repo:** [vvvvvivekkk/agri-sync](https://github.com/vvvvvivekkk/agri-sync) · **Last commit:** Dec 2026 · **Status:** early skeleton · **Sibling:** [DRONE-MAP](drone-map.md)

## Intro
A procedural synthetic-data generator for drone weed detection in Indian rice paddies, extending the CropCraft paper (arXiv 2511.02417) to Indian crops. Planned as a final-year project / research direction.

## Pipeline
`blender_scripts/generate_scene.py` builds a 3D paddy with scattered weeds from `config/scene_config.yaml` and renders drone views, writing YOLO labels automatically → `training/train_yolo.py` trains on synthetic data → `training/evaluate.py` tests on real drone photos (`real_dataset.yaml`) to measure the sim-to-real gap. `docs/` holds papers, roadmap and setup.

## Strengths / limitations
Clear research framing (the sim-to-real gap number is the contribution) and shared tooling with DRONE-MAP and weed-detection. No renders, trained models or results yet.

## Real brief
Describe as "in progress": "Building a Blender-based procedural generator of auto-labelled drone images of rice paddies to measure the sim-to-real gap for weed detection."
