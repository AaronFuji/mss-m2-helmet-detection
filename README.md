# PPE Helmet Detection — Combined Project

**TH Deggendorf · MSS-M-2 · SS26**

## Project Structure

```
helmet-detection-combined/
├── yolov8/
│   ├── app.py                      # HelmGuard desktop app (PyQt5)
│   ├── best.pt                     # YOLOv8s trained weights
│   └── requirements.txt
├── faster_rcnn/
│   ├── fasterrcnn_training.ipynb   # Faster R-CNN with COCO weights
│   └── fasterrcnn_no_coco.ipynb    # Faster R-CNN from scratch (no COCO)
├── streamlit_app.py                # Web dashboard (Streamlit) — mAP 94.9%
├── requirements_streamlit.txt
└── assets/
    └── thd_logo.png
```

## Architecture Comparison

| Model | Weights | mAP@0.5 | FPS |
|-------|---------|---------|-----|
| YOLOv8s | COCO ✅ | 94.9% | ~103 |
| Faster R-CNN | COCO ✅ | 88.73% | 6.42 |
| Faster R-CNN | No COCO ❌ | TBD | TBD |

## Run Desktop App
```bash
pip install -r yolov8/requirements.txt
python yolov8/app.py
```

## Run Web App
```bash
pip install -r requirements_streamlit.txt
streamlit run streamlit_app.py
```
