# Offline-Capable Voice Assistant for Locomotive Engineers

An end-to-end prototype that turns a locomotive engineer's spoken fault report into a ranked troubleshooting instruction and reads the answer aloud. The system was built for the Russian Railways (RZD) case at the 2023 Digital Breakthrough hackathon.

All inference runs on the backend without a cloud inference API once the model weights are available.

## What it does

1. Accepts a voice message from the Flutter client.
2. Downmixes and resamples the audio to 16 kHz for Russian speech recognition.
3. Retrieves the most relevant fault, cause, and remedy from local technical documents.
4. Returns ranked instructions through FastAPI.
5. Normalizes railway abbreviations and numbers, then synthesizes a spoken response.

## Results

| Component | Result | Scope |
| --- | --- | --- |
| Semantic retrieval | **100% top-1 accuracy** | Included validation set: 100 paraphrased queries across 10 fault classes |
| Speech recognition | **5.1% WER** | Metric reported in the original project documentation for the selected Russian Conformer checkpoint |

The saved output in [`validation/calculate_metrics.ipynb`](validation/calculate_metrics.ipynb) records this retrieval result. The validation set is deliberately small and task-specific; it measures routing between known fault classes, not open-world production performance.

## Architecture

```mermaid
flowchart LR
    U[Engineer / Flutter client] --> API[FastAPI backend]
    API --> STT[NeMo Russian Conformer STT]
    STT --> RET[LaBSE semantic retrieval]
    DOCS[Local RZD technical tables] --> IDX[Weighted embedding index]
    IDX --> RET
    RET --> ANSWER[Fault, cause, and remedy]
    ANSWER --> TTS[Silero TTS + SSML normalization]
    TTS --> U
```

### Speech-to-text

[`rzd/stt.py`](rzd/stt.py) uses NVIDIA NeMo's Russian Conformer-Transducer checkpoint. It handles mono or stereo WAV input and resamples audio to the model's 16 kHz input rate.

### Semantic retrieval

[`rzd/information_retrieval.py`](rzd/information_retrieval.py) encodes the query and local troubleshooting records with `cointegrated/LaBSE-en-ru`. The index combines three fields with task-specific weights:

```text
1.0 × topic + 0.8 × malfunction + 0.2 × cause
```

Cosine similarity returns the top matching records with the fault description, likely cause, and elimination procedure.

### Text-to-speech

[`rzd/tts.py`](rzd/tts.py) expands numbers, Latin letters, and Russian railway abbreviations before generating 24 kHz speech with Silero TTS.

### API and client

[`rzd/app.py`](rzd/app.py) exposes three FastAPI endpoints:

| Endpoint | Purpose |
| --- | --- |
| `/api/audio_to_text` | WAV audio to recognized text |
| `/api/text_query` | Text query to ranked troubleshooting records |
| `/api/text_to_audio` | Response text to WAV audio |

The [`flutter_app`](flutter_app) directory contains the cross-platform voice and chat client.

## My contribution

This was a team hackathon project. My work visible in the repository history includes:

- the retrieval validation dataset and evaluation notebook;
- STT integration fixes for mono/stereo input, conditional 16 kHz resampling, and model output handling;
- end-to-end validation and final technical documentation.

## Example

Query:

```text
Не включилось реле РУ6.
```

Top result:

```json
{
  "malfunction": "Не включилось РУ6",
  "cause": "Перегорел предохранитель ПР-3",
  "elimination": "Заменить перегоревший предохранитель ПР3 125 А",
  "cos_sim": 0.931
}
```

## Run the backend

A CUDA GPU is useful for the NeMo model, but the code falls back to CPU. Use a Python environment compatible with the selected NVIDIA NeMo release.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m rzd.app
```

The API starts on `http://localhost:6555`. Model weights are downloaded on first use and are not stored in this repository.

## Run the Flutter client

```bash
cd flutter_app
flutter pub get
flutter run
```

The hackathon client retains its original server address in [`flutter_app/lib/src/screens/chat.dart`](flutter_app/lib/src/screens/chat.dart). Replace the three `url` constants there with the address of your backend before running the client.

## Reproduce retrieval evaluation

```bash
python -m pip install jupyter scikit-learn
cd validation
jupyter notebook calculate_metrics.ipynb
```

## Repository map

- [`rzd`](rzd) — STT, retrieval, TTS, and FastAPI backend.
- [`flutter_app`](flutter_app) — voice and chat client.
- [`data/documents`](data/documents) — local troubleshooting tables extracted from technical documentation.
- [`validation`](validation) — 100-query evaluation set, index keys, and metrics notebook.

## Scope

This is a hackathon prototype, not a certified railway safety system. It does not include production authentication, monitoring, model serving, or open-world evaluation. Those concerns should be addressed before operational use.
