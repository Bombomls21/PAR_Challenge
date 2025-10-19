
## About

Pedestrian Attribute Recognition aims to predict semantic attributes of people in images (e.g., gender, clothing color, backpack). It is commonly used in surveillance, person retrieval, and re-identification. Typical challenges include low resolution, occlusion, viewpoint variation, and class imbalance.

This repo is a baseline implementation for Pedestrian Attribute Recognition (PAR). This repository includes a Swin Transformer backbone and suppression/PCB modules.

---

## Quick start

1. Create a Python 3.10 environment and install dependencies:

```powershell
pip install -r requirements.txt
```

2. Prepare dataset according to the project format (see `Make_Datasets/pedes.py`).

3. Train (example):

```powershell
python main_ms/train.py
```

4. Test / evaluate: see `test_baseline.py` or `model/test_baseline_swin.py`.

---

## Key files

- `main_ms/train.py` — main training loop
- `model/train_baseline_swin_supression_pcb.py` — model-specific training
- `Make_Datasets/pedes.py` — dataset preparation utilities
- `utils/` — helper modules (losses, metrics, logging, etc.)

---

## Reference

Zheng, A., Wang, H., Wang, J., Huang, H., He, R., & Hussain, A. (2023). Diverse features discovery transformer for pedestrian attribute recognition (DFDT). Engineering Applications of Artificial Intelligence. [PDF](https://aihuazheng.github.io/publications/pdf/2023/2023-Diverse_features_discovery_transformer_for_pedestrian_attribute_recognition.pdf)

---

## License

See `LICENSE.txt` in this repository.

---

