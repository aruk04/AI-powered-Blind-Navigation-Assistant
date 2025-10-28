# AI-powered Blind Navigation Assistant

A Gradio-based interactive notebook application that combines object detection (YOLOv8), monocular depth estimation (MiDaS), and routing (OpenRouteService or OSRM) to help visually impaired users navigate safely. The project processes an uploaded or webcam image to detect obstacles and estimate their distance, and it generates a navigation route and spoken audio guidance.

## Features

- Object detection using YOLOv8 (Ultralytics)
- Depth estimation using MiDaS (torch.hub)
- Route planning via OpenRouteService (or OSRM alternative)
- Generating maps with Folium and embedding them in the Gradio UI
- Text-to-speech audio warnings and instruction generation using gTTS
- Temporary file handling for map HTML and audio files

## Repository layout

This workspace contains the main interactive notebook:

- `assistant.ipynb` — Main Jupyter notebook with the Gradio UI, model initializations, and processing functions.

## Requirements

- Python 3.8+
- Recommended: GPU with CUDA for faster inference (YOLO + MiDaS)

Python packages (core):

- gradio
- ultralytics (YOLOv8)
- torch, torchvision
- pillow
- numpy
- opencv-python
- gTTS
- folium
- openrouteservice (optional)
- requests (used for OSRM alternative)
- geopy

You can install the packages used in the notebook with pip (run in PowerShell):

```powershell
pip install gradio openrouteservice folium gtts ultralytics geopy requests torch torchvision pillow numpy opencv-python
```

Note: Torch installation should match your CUDA version when installing for GPU. See https://pytorch.org for platform-specific install commands.

## Quick start (run the notebook)

1. Open the notebook `assistant.ipynb` in JupyterLab / Jupyter Notebook / VS Code.
2. Make sure the required packages are installed (see Requirements).
3. If using OpenRouteService, obtain an API key from https://openrouteservice.org/ and update the key usage in the notebook where indicated (do NOT commit your key to version control).
4. Run the cells in order. The notebook will initialize models (YOLO, MiDaS) and launch a Gradio interface.

The notebook launches Gradio with the `demo.launch(share=True, debug=True)` call and will display a URL in the output where you can load the web UI.

## Notes on configuration

- OpenRouteService vs OSRM

  - The notebook contains variants using OpenRouteService (requires API key) and an OSRM HTTP endpoint (public router at http://router.project-osrm.org) as an alternative. If you prefer OSRM, use the cells that call the OSRM route endpoint.

- YOLO weights

  - The notebook uses `yolov8n.pt`. Ultralytics may automatically download weights when the YOLO object is created. If you prefer to manage weights locally, download them and update the path used in the code.

- MiDaS
  - MiDaS is loaded via `torch.hub.load('intel-isl/MiDaS', 'MiDaS_small')`. The first run may download the model.

## How it works (high-level)

- The Gradio UI accepts a Source and Destination (addresses) and an image (upload or webcam).
- Navigation:
  - Geocode the source/destination using `geopy.Nominatim`.
  - Get a route using OpenRouteService or OSRM.
  - Render the route with Folium and embed an HTML map in the UI.
- Obstacle detection:
  - Run YOLOv8 to detect objects in the image.
  - Use MiDaS to estimate depth and compute distances for detected boxes.
  - Report closest obstacles and annotate detection images with estimated distances.
  - Generate short audio warnings using gTTS.

## Usage tips and troubleshooting

- Slow startup / model downloads

  - The first run may be slow due to model downloads (YOLO, MiDaS). Allow the notebook to complete initialization.

- GPU acceleration

  - For best performance, install PyTorch with CUDA and ensure device detection picks up the GPU. The notebook sets `device = torch.device("cuda" if torch.cuda.is_available() else "cpu")`.

- Permissions and temporary files

  - Temporary files are used for map HTML and audio MP3s. The notebook attempts to delete them after use. If the notebook crashes, temporary files may remain in your OS temp directory—clean them manually if needed.

- Geocoding/reverse lookup failures

  - The notebook uses `Nominatim`. If geocoding fails frequently, check rate limits or network connectivity. Consider using a commercial geocoding service with an API key if you need reliability.

- Routing failures

  - If using OpenRouteService, ensure your API key quota is sufficient and the key is correctly configured. For OSRM, the public endpoint may be rate-limited or unavailable; consider hosting your own OSRM instance for production.

- Audio playback issues in Gradio
  - If audio does not autoplay in some browsers, check browser autoplay policies. Gradio's audio component supports playback controls so users can play audio manually.

## Security and privacy

- API keys: never commit your routing API keys to version control. Use environment variables or a config file excluded from VCS.
- Image data: images processed by the application may be sensitive. Avoid uploading private images to public shared instances.

## Development notes and potential improvements

- Add unit tests for processing functions (mocked models) to ensure robust changes.
- Move heavy model initialization into a background thread or separate worker for improved UI responsiveness.
- Provide explicit caching for model weights to avoid repeated downloads.
- Add more robust error handling and logging for network calls (geocoding, routing).

## Credits

- YOLOv8 / Ultralytics
- MiDaS (Intel-ISL)
- Folium (map rendering)
- gTTS (Google Text-to-Speech)
- Geopy (Nominatim geocoding)

---

