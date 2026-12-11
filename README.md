# Deepfake Video Detector

Streamlit inference application for the **Multi-Domain Feature Fusion Framework for Synthetic Media Detection**.

## Architecture
- Spatial branch: EfficientNet-B0 (1280 features)
- Noise branch: three fixed SRM high-pass filters + CNN (256 features)
- Fusion: 1536 → 512 dimensions
- Temporal head: two-layer bidirectional LSTM with attention pooling
- Output: REAL / FAKE probability, face-crop gallery, temporal attention chart

## Runtime
This repository is configured for a native Python deployment on Render. It does not use Docker or Git LFS.

- Python: 3.11
- Build: `pip install -r requirements.txt`
- Start: `streamlit run app.py --server.address 0.0.0.0 --server.port $PORT`

## Model checkpoint requirement
The trained checkpoint belongs at:

`saved_models/best_deepfake_model.pth`

**The checkpoint is not included in this repository yet.** The application deliberately displays a clear message and stops before inference when the file is absent. It does not generate fake predictions or use a placeholder model.

The original checkpoint is approximately 33.7 MB. It must be uploaded as a normal Git file (not an LFS pointer) before predictions can run. GitHub's ordinary Git file limit is 100 MB.

## Important hosting limitation
Render Free instances have limited memory. PyTorch, MTCNN, EfficientNet and the temporal model may exceed the available RAM. A successful build does not guarantee that model loading or video inference will fit. Test memory use before treating this as a production service.

## Run locally
```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

Predictions are model outputs, not definitive forensic proof. Evaluation figures shown in the UI describe the project's recorded evaluation and are not guarantees of performance on arbitrary videos.
