# Overwatch

Overwatch Guide is an offline, CPU-only visual companion for Raspberry Pi 4/5. It captures a USB camera, runs YOLOv8n through ONNX Runtime, describes visible objects using clock-face directions, locates requested objects, remembers previous sightings, and records local observe → decide → act traces.

No runtime path downloads a model or calls a cloud API. Images remain on the Pi. SQLite is the always-on event ledger. Cognee and Overmind are isolated adapters: Cognee activates only with an explicitly local LLM configuration, while Overmind writes OpenTelemetry traces to a local JSONL file.

## Guide commands

The dashboard accepts deterministic, fully local commands:

```text
What is in front of me?
Find the bottle.
Where did you last see the chair?
What did you see in the last 5 minutes?
```

Current objects are described relative to the camera using approximate clock-face directions. If an object is no longer visible, Guide searches its persistent local sighting ledger. A per-label cooldown prevents every video frame from flooding memory with duplicate events.

Text responses always work. When a headset or speaker is attached to the Pi, `espeak-ng` speaks responses locally and asynchronously. Use `OVERWATCH_SPEECH_ENABLED`, `OVERWATCH_SPEECH_VOICE`, and `OVERWATCH_SPEECH_RATE` to configure it. If ALSA does not select a USB headset automatically, find it with `aplay -l` and set `OVERWATCH_SPEECH_DEVICE` to a value such as `plughw:2,0`. A microphone is not required: commands can be entered from the local dashboard until an offline speech-recognition input is added.

Guide is a scene-awareness aid, not a safe-navigation or distance-measurement system.

## Talk to Guide through a headset

Guide continuously listens through the Pi's ALSA microphone using the pinned local Vosk model. No audio is uploaded or sent to a browser. Say commands naturally, or prefix them with the wake word to avoid triggering on nearby conversation:

```text
Guide, what is in front of me?
Overwatch, find the bottle.
Guide, where did you last see the chair?
```

The microphone is ignored while Guide is speaking so it does not answer itself. Auto-selection prefers devices whose ALSA description contains `headset`, `Plantronics`, or `Blackwire` and avoids the camera microphone. Override either side explicitly when needed:

```bash
aplay -l
arecord -l
OVERWATCH_SPEECH_DEVICE='plughw:CARD=Seri,DEV=0' \
OVERWATCH_MIC_DEVICE='plughw:CARD=Seri,DEV=0' \
python app.py
```

## Important model boundary

The bundled YOLOv8n checkpoint recognizes the 80 COCO object classes; it does not know what a defect in your product looks like. For real inspection, export a custom YOLOv8 detector whose classes include labels such as `defect`, `damaged`, or your domain-specific failure names, then point `OVERWATCH_MODEL_PATH` at that ONNX file. `OVERWATCH_DEFECT_LABELS` controls which detected classes are flagged red. Use `OVERWATCH_FLAG_ALL=true` only for a demo where every detection should be treated as anomalous.

## Raspberry Pi-only execution

Do not run `setup.sh`, `python app.py`, or `python vision.py` on the Mac. Overwatch now refuses non-Linux, non-ARM64, or non-Raspberry-Pi hardware before opening a live camera. The Mac is only a browser client.

Copy the project to the Pi, then connect to the Pi:

```bash
rsync -av --exclude .venv /path/to/Overwatch/ pi@<pi-ip>:/home/pi/Overwatch/
ssh pi@<pi-ip>
```

Run every command below inside that SSH session. When the server is ready, open `http://<pi-ip>:8000` in the Mac browser. The header reports the verified Pi model, Pi hostname, camera source, and connection state.

Successful startup prints both hardware and camera verification before detections begin:

```text
RASPBERRY PI VERIFIED: model=Raspberry Pi ... architecture=aarch64
PI VERIFIED: Raspberry Pi ...; CAMERA CONNECTED: source=0
```

## Raspberry Pi setup (online phase)

Prerequisites: Raspberry Pi OS 64-bit Bookworm, Python 3.11, a Pi 4/5, and a UVC-compatible USB camera.

```bash
cd /path/to/Overwatch
chmod +x setup.sh
./setup.sh
```

`setup.sh` performs all network-dependent work:

- installs the small OS camera/runtime libraries;
- installs pinned Python 3.11.14 locally via pinned `uv` when the OS only provides a newer Python;
- builds `wheelhouse/` from the fully pinned ARM64 lock in `requirements.txt`;
- installs the application into `.venv` from that wheelhouse;
- downloads the checksum-pinned official `yolov8n.pt` and exports `models/yolov8n.onnx` in a temporary pinned tool environment;
- downloads FastEmbed's 67 MB `BAAI/bge-small-en-v1.5` model into `models/fastembed`;
- runs all tests and an offline model/memory/trace self-check.

The first setup can take time because Cognee has a large dependency graph and the Pi must build wheels for packages that do not publish ARM binaries. Re-running setup reuses `wheelhouse/` and the exported ONNX model.

To skip `apt` when system packages are already present:

```bash
OVERWATCH_SKIP_APT=1 ./setup.sh
```

## Run offline

Disconnect networking after setup, attach the USB camera to the Pi, then run on the Pi:

```bash
cd /path/to/Overwatch
source .venv/bin/activate
python vision.py --camera 0
```

The standalone CLI prints one JSON object per frame. Press `Ctrl-C` to stop. Test a recorded local video by passing its path to `--camera`.

Start the full application:

```bash
python app.py
```

Open `http://<pi-address>:8000`. The server binds to `0.0.0.0:8000`; `0.0.0.0` is a bind address, not the browser destination.

## Memory behavior

SQLite is enabled by default and persists to `data/overwatch.db`. Queries such as these are deterministic and remain available across sessions:

```text
what did you detect in the last 5 minutes
show flagged objects in the last 2 hours
widget over 90% in the last 10 min
```

Cognee is installed but stays inactive until a local LLM is configured. This avoids Cognee silently falling back to an online provider. One supported configuration is a local Ollama-compatible endpoint:

```bash
cp .env.example .env
# While still online, install Ollama separately and download the configured model:
ollama pull qwen2.5:0.5b
set -a; source .env; set +a
export OVERWATCH_COGNEE_ENABLED=true
python app.py
```

The application accepts only `ollama`, `llama_cpp`, or `custom` Cognee LLM providers; HTTP endpoints must resolve to `localhost`, `127.0.0.1`, or `::1`. Hugging Face offline mode and Cognee telemetry disablement are forced before Cognee imports. Every detection is committed to SQLite synchronously and queued to Cognee asynchronously. If Cognee fails, the active backend reports `sqlite (Cognee degraded)` and capture continues.

For a setup script to pull an already-installed Ollama model during the online phase:

```bash
OVERWATCH_COGNEE_OLLAMA_MODEL=qwen2.5:0.5b ./setup.sh
```

## Tracing

Tracing is off by default. Enable it in the UI or at boot:

```bash
OVERWATCH_TRACING_ENABLED=true python app.py
```

`auto` uses Overmind's local JSONL OpenTelemetry exporter at `data/traces/cycles.jsonl`. No Overmind API key is needed or used. If Overmind cannot initialize, Overwatch writes a simpler local JSONL cycle record; if that also fails, tracing becomes no-op without affecting vision or memory.

## Live feature flags

The Memory and Tracing switches in the UI take effect without restarting capture. The same API is available directly:

```bash
curl http://127.0.0.1:8000/api/config
curl -X POST http://127.0.0.1:8000/api/config \
  -H 'Content-Type: application/json' \
  -d '{"memory_enabled":false,"tracing_enabled":true}'
```

Boot-time configuration uses environment variables from `.env.example`. The application itself does not mutate `.env`.

## Custom detector

Export your trained Ultralytics model on a development machine:

```python
from ultralytics import YOLO
YOLO("best.pt").export(format="onnx", imgsz=640, opset=12, simplify=False)
```

Copy the ONNX file and, if it lacks embedded class metadata, a newline-delimited labels file to the Pi:

```bash
OVERWATCH_MODEL_PATH=models/best.onnx \
OVERWATCH_LABELS_PATH=models/labels.txt \
OVERWATCH_DEFECT_LABELS=scratch,crack,missing-part \
python app.py
```

## Verification and troubleshooting

```bash
source .venv/bin/activate
python -m pytest -q
HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1 python tools/self_check.py
v4l2-ctl --list-devices
ls -l /dev/video*
```

If the camera is busy, stop other processes using `/dev/video0`. Inference defaults to a Pi-friendly 416-pixel input; lower it further, reduce camera FPS, or raise it to 640 when accuracy matters more than latency. The bundled ONNX model has dynamic input dimensions. The web server uses one capture/inference thread regardless of how many browsers view the MJPEG stream.

## Layout

```text
vision.py       standalone capture, ONNX inference, annotation, CLI
app.py          Flask UI, one camera worker, MJPEG/API endpoints
memory.py       MemoryStore, SQLite ledger, local Cognee side-index
tracing.py      Overmind local exporter, JSONL and no-op fallbacks
config.py       boot configuration and live feature flags
setup.sh        complete online preparation and offline verification
```
# Overwatch
