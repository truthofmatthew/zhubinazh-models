On-device model packages downloaded by the Zhubinazh app (no app code here). `web/` holds the same packages in the form a web page may download.

| File (release v1) | What | Source and license |
|---|---|---|
| semantic-e5-small.zip | multilingual-e5-small, int8 ONNX, with tokenizer (understanding sentences by meaning) | https://huggingface.co/Xenova/multilingual-e5-small (intfloat/multilingual-e5-small, MIT) |
| vosk-fa-small.zip | vosk-model-small-fa-0.42 (offline Persian speech to text) | https://alphacephei.com/vosk/models (Apache 2.0) |
| vosk-en-small.zip | vosk-model-small-en-us-0.15 (offline English speech to text) | https://alphacephei.com/vosk/models (Apache 2.0) |

SHA-256:
- semantic-e5-small.zip `51e87893583e3491d5c13684ce6ae1879ea6669f32db1f9f0b1b592983da3c06`
- vosk-fa-small.zip `977cb5faa538f3a835ccfd35f5f6d8284b5c450b89c700b9bd4736b66536ad46`
- vosk-en-small.zip `30f26242c4eb449f948e42cb302dd7a686cb29a3423a8367f99ff41780942498`

| File (release v2) | What | Source and license |
|---|---|---|
| speech-en-fa.zip | TinyASR `en-fa` (offline Persian and English speech to text) with Silero VAD (finds the speech in the sound); replaces the two Vosk packages in newer versions of the app | https://huggingface.co/TelegramMessenger/TinyASR (Apache 2.0), https://github.com/snakers4/silero-vad (MIT); both licences are in the zip |

SHA-256:
- speech-en-fa.zip `0e1e8da20d2338818378238234b0f56b9e3b5d7c66c1b3a649212405f91a9b23`
