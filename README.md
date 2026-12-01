# Blu Visual Teacher

**Type a topic and get a 30–90 second narrated, animated lesson in English (Indian accent) and Indian
languages. Or upload your notes as a PDF and get a mock test. Everything runs offline on a laptop.**

- **Learn mode:** topic → lesson plan from a local AI (JSON only, checked against a schema) → animated
  scenes with voice and captions in the right script → play / pause / next / replay in the browser →
  720p H.264/AAC MP4 export.
- **Exam mode:** PDF notes → multiple-choice and true/false questions taken from the PDF, each with the
  sentence that proves the answer → timed test → score, topic-wise results, weak areas, explanations,
  and a "Learn this" button that turns a weak area into a lesson.
- **Languages:** English, Hindi, Kannada, Marathi, Bengali, Tamil, Telugu.
- **Levels:** beginner, intermediate, advanced (different content, not just different speed).
- **Wi-Fi off:** after the one-time setup nothing touches the internet.

## Contents

1. [How it works](#1-how-it-works)
2. [Problem statement coverage](#2-problem-statement-coverage)
3. [Setup on Windows (one time)](#3-setup-on-windows-one-time)
4. [Run it](#4-run-it)
5. [Using the app](#5-using-the-app)
6. [Fewer fallbacks: how Blu stays on topic](#6-fewer-fallbacks-how-blu-stays-on-topic)
7. [Speed and footprint](#7-speed-and-footprint)
8. [Models, code, voices and assets: licences](#8-models-code-voices-and-assets-licences)
9. [Tests and results](#9-tests-and-results)
10. [Tested on (laptop specs)](#10-tested-on-laptop-specs)
11. [Known limitations](#11-known-limitations)
12. [Configuration](#12-configuration)
13. [Project structure](#13-project-structure)
14. [Troubleshooting](#14-troubleshooting)

## 1. How it works

```
 topic ──► understand (offline NLP) ──► search checked notes (BM25 + optional embeddings)
             typo fix, gibberish check,          │
             person/place/concept, intent        ▼
             broad topic → narrower choices   local AI plan (Ollama, JSON schema made for this
                                              topic's subject, length and level), streamed scene by scene
                                                 │
                                                 ▼
                       smart validation: on-topic? English? repeats? quiz answer taught?
                       bad scene → ask again for that one scene (max 2) → else checked notes
                                                 │
            ┌────────────────────────────────────┼─────────────────────────────┐
            ▼                                    ▼                             ▼
     translate (IndicTrans2)          voice (Kokoro, per scene)       captions in the right script
            └─────────────► voice-first timeline: the voice sets each scene's length ◄──┘
                                                 │
                     player starts after 2 scenes │ MP4: Playwright frames + FFmpeg (H.264/AAC 720p)
```

```
 PDF ──► text + headings + chunks (pypdf) ──► questions from the local AI, each with an evidence quote
        (no scanned PDFs)                     ──► quote must really be in the PDF (else dropped)
                                              ──► offline question maker fills any gap
                                              ──► test ──► graded on the server (answers never sent early)
```

## 2. Problem statement coverage

| Requirement | Where |
|---|---|
| Topic → 30–90 s narrated animated lesson | length picker 30 / 45 / 60 / 90 s; `schema.lesson_shape` sets scenes and sentences per length |
| English (Indian accent) + 2 Indian languages | 7 languages; Kokoro Indian English and Hindi voices, male and female |
| Captions in the correct script | IndicTrans2 output; Noto fonts for Devanagari, Kannada, Bengali, Tamil, Telugu |
| Browser playback with play / pause / next / replay | `frontend/player.*` (also keyboard: space, arrows, R) |
| 720p H.264/AAC MP4 export | `backend/exporter.py`; every MP4 is checked with ffprobe (codec, size, length) |
| Local LLM, JSON only, schema validation | Ollama `format` = JSON schema; Pydantic validation; repair in code |
| Fallback lesson | 10 checked offline topics; never an unrelated lesson (see section 6) |
| Visual engine: title card, labelled diagram with arrows, code walkthrough | plus timeline, chart, worked example, quiz, recap |
| Voice sets the scene length | `backend/timeline.py`: each scene lasts as long as its audio |
| Licences in the README | section 8 |

## 3. Setup on Windows (one time)

You need internet only for this part.

**1. Install the tools** (Command Prompt):

```
winget install Python.Python.3.11
winget install Ollama.Ollama
winget install Gyan.FFmpeg
```

Close Command Prompt and open a new one afterwards.

**2. Download the AI models:**

```
ollama pull phi4-mini
ollama pull nomic-embed-text
```

`nomic-embed-text` (274 MB) is optional: it improves matching your topic to the checked notes. Optional faster
planner for slow laptops: `ollama pull qwen3:1.7b` (then set `OLLAMA_MODEL=qwen3:1.7b`).

**3. Install the app's Python packages:** go into the `blu` folder and double-click `install.bat`
(or type `install.bat`).

**4. Translation model (IndicTrans2):** it is gated on Hugging Face. Make a free account, open
<https://huggingface.co/ai4bharat/indictrans2-en-indic-dist-200M>, accept the terms, make a "Read" token, then:

```
py -3.11 -m pip install huggingface_hub
py -3.11 -c "from huggingface_hub import login; login()"
py -3.11 -c "from huggingface_hub import snapshot_download; snapshot_download('ai4bharat/indictrans2-en-indic-dist-200M')"
```

**5. Voice model (Kokoro):** make a folder `models` inside `blu` and put these two files in it:

| File | Size | Download |
|---|---|---|
| `kokoro-v1.0.int8.onnx` | 88 MB | <https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.int8.onnx> |
| `voices-v1.0.bin` | 27 MB | <https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/voices-v1.0.bin> |

```
curl -L -C - --retry 5 -o models\kokoro-v1.0.int8.onnx https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.int8.onnx
curl -L -C - --retry 5 -o models\voices-v1.0.bin https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/voices-v1.0.bin
```

**Upgrading from an older Blu folder?** Copy the old `models` folder (and the old `data` folder, if you
want to keep your history) into the new `blu` folder.

## 4. Run it

```
run.bat
```

The browser opens <http://127.0.0.1:8000>. Wait until the status pill says **Ready** (models are loading
into memory, which happens once).

Optional, with the app running: open a second Command Prompt in the same folder and run `prebake.bat`.
It builds the offline lessons in advance so the fallback plays instantly.

**Offline check:** turn Wi-Fi off, run `run.bat`, make a lesson in English and Hindi, and export the MP4.

**Phone:** on the same hotspot, open `http://<laptop-ip>:8000` (find the IP with `ipconfig`).

## 5. Using the app

**Home** has two big cards: **Learn** and **Exam**. The sun/moon button switches light and dark mode
(it follows your system setting until you choose).

**Learn**
1. Type a topic (for example "How does photosynthesis work?" or "Virat Kohli"). Under the box Blu shows
   what it understood: subject, kind (concept / person / place / organisation), fixed spellings.
2. If the topic is too broad ("Artificial Intelligence"), Blu offers narrower topics. Random text gets a
   "did you mean" or a polite refusal.
3. Pick a level, length, language, and male or female voice, then **Make lesson**. Playback starts after
   the first scenes are ready; the rest arrive while it plays.
4. Under the player: the stage times, the time until it could play, memory used, and whether the content came
   from checked notes or from the AI's general knowledge (marked "not verified").
5. **Revoice** changes language, voice or speed without asking the AI again. **Edit** lets you change any
   sentence. **Download MP4** exports the video.

**Exam**
1. Upload a text-based PDF (try `samples/Science_notes_plants_and_water.pdf`).
2. Choose the number of questions, difficulty, question types and an optional timer.
3. In the test: the question palette shows answered / marked-for-review / not visited; keys 1–4 pick
   options, N/P move.
4. Results: score ring, score per topic, weak areas, each answer with its explanation and the line from
   your PDF that proves it. **Retake**, or **Learn this** for a weak area.

**History** lists past lessons and exams. Each item has a delete button (with a confirmation step), and
there is **Clear all**.

## 6. Fewer fallbacks: how Blu stays on topic

| Step | What it does |
|---|---|
| NLP (`topic_nlp.py`, no model) | fixes typos ("photosynthsis"), removes gibberish words, detects people / places / organisations ("Virat Kohli"), finds the intent (explain, compare, how, who), spots broad topics and suggests narrower ones |
| Retrieval (`retrieval.py`) | BM25 search over the checked notes, plus `nomic-embed-text` embeddings if installed; up to 3 rewordings of the query; it only uses a match above 0.45 coverage |
| Better prompt (`planner.py`) | a topic card (kind, intent, key terms, checked facts or "no checked notes"), level guide, subject rules; schema allows only the scene types that suit the subject |
| Smart validation (`pipeline.py`) | each scene is checked: shares words with the topic, English, no repeats, quiz answer was taught; a bad scene is re-asked alone (2 tries max) |
| Fallback | only if the checked notes match the topic. Otherwise an honest message plus the list of offline topics. **Blu never plays an unrelated lesson.** |

## 7. Speed and footprint

Every lesson records, in `data/lessons/<id>/meta.json` and on screen:

- the time for each stage (understand, plan, translate, voice, MP4)
- **ready to play**: how long the learner waits before playback starts
- memory: app, Ollama, peak, and system total (sampled with psutil while the lesson is made)

Ways it saves time and memory:

- **Loading:** models load once and stay in memory; the system prompt is constant, so Ollama reuses its cache.
- **Streaming:** the AI streams scenes, and translation and voice start while it is still writing.
- **Smaller pieces:** int8 voice model (88 MB); per-sentence voice and translation caches.
- **Reuse:** revoice skips the AI.
- **MP4 export:** captures only frames that changed and uses several browser tabs in parallel.
- **On phones:** CSS/SVG animations and per-scene audio keep playback light.

## 8. Models, code, voices and assets: licences

Weights, code and voices are licensed separately, so each one has its own row. **Re-check each licence page
before submitting** if you change a version.

| Component | Version | Purpose | License | Source | Restrictions |
|---|---|---|---|---|---|
| Phi-4-mini (weights) | phi4-mini (Ollama, 3.8B, Q4) | lesson planning, exam questions | MIT | https://huggingface.co/microsoft/Phi-4-mini-instruct | keep the licence notice |
| Qwen3 1.7B (weights, optional) | qwen3:1.7b | faster planning | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-1.7B | keep notice; state changes |
| nomic-embed-text (weights, optional) | v1.5 (Ollama) | topic ↔ notes matching | Apache-2.0 | https://huggingface.co/nomic-ai/nomic-embed-text-v1.5 | keep notice |
| Ollama (runtime) | 0.x (latest at setup) | runs the LLM locally | MIT | https://github.com/ollama/ollama | keep notice |
| IndicTrans2 en→indic distilled 200M (weights + code) | dist-200M | English → Indian languages | MIT | https://huggingface.co/ai4bharat/indictrans2-en-indic-dist-200M | gated download: accept terms on Hugging Face |
| Kokoro-82M (weights) | v1.0, int8 ONNX | narration | Apache-2.0 | https://huggingface.co/hexgrad/Kokoro-82M | keep notice |
| Kokoro voices (hf_alpha, hf_beta, hm_omega, hm_psi) | voices-v1.0.bin | Indian female/male voices | Apache-2.0 | https://github.com/thewh1teagle/kokoro-onnx/releases | keep notice |
| kokoro-onnx (code) | 0.6.1 | runs Kokoro on CPU | MIT | https://github.com/thewh1teagle/kokoro-onnx | keep notice |
| espeak-ng (via espeakng-loader) | 0.2.4 | phonemes for all languages | GPL-3.0 | https://github.com/espeak-ng/espeak-ng | used unmodified as a separate library; if you redistribute it, provide its source |
| onnxruntime | 1.x | runs the voice model | MIT | https://github.com/microsoft/onnxruntime | keep notice |
| Transformers | 4.46.1 | runs IndicTrans2 | Apache-2.0 | https://github.com/huggingface/transformers | keep notice |
| PyTorch | 2.x | runs IndicTrans2 | BSD-3-Clause | https://pytorch.org | keep notice |
| sentencepiece | 0.2.x | IndicTrans2 tokens | Apache-2.0 | https://github.com/google/sentencepiece | keep notice |
| indic-nlp-library | 0.92 | script conversion | MIT | https://github.com/anoopkunchukuttan/indic_nlp_library | keep notice |
| FastAPI | 0.1xx | web server API | MIT | https://github.com/fastapi/fastapi | keep notice |
| Uvicorn | 0.x | web server | BSD-3-Clause | https://github.com/encode/uvicorn | keep notice |
| Pydantic | 2.x | schema validation | MIT | https://github.com/pydantic/pydantic | keep notice |
| requests | 2.x | talks to Ollama | Apache-2.0 | https://github.com/psf/requests | keep notice |
| NumPy | 2.x | audio arrays | BSD-3-Clause | https://numpy.org | keep notice |
| soundfile | 0.1x | writes audio | BSD-3-Clause | https://github.com/bastibe/python-soundfile | keep notice |
| pypdf | 6.x | reads PDF text (Exam) | BSD-3-Clause | https://github.com/py-pdf/pypdf | keep notice |
| psutil | 7.x | memory measurement | BSD-3-Clause | https://github.com/giampaolo/psutil | keep notice |
| Playwright (Python) | 1.x | captures video frames | Apache-2.0 | https://github.com/microsoft/playwright-python | keep notice |
| Chromium | bundled with Playwright | renders the frames | BSD-3-Clause (+ others) | https://www.chromium.org | keep notices |
| FFmpeg | 7.x (Gyan build) | MP4 encoding, H.264 via x264 | GPL-3.0 build (x264 is GPL) | https://ffmpeg.org | installed separately, not shipped with this repo |
| Noto Sans fonts (Latin, Devanagari, Kannada, Bengali, Tamil, Telugu, Mono) | 2.x | captions and scenes | SIL OFL 1.1 | https://fonts.google.com/noto | can't sell the fonts alone; licence file `frontend/fonts/OFL.txt` |
| Emoji in diagrams | system font (Segoe UI Emoji) | diagram icons | system font | Windows | not shipped with this repo |
| Knowledge base (10 topics) | v8 | fallback lessons and grounding | written by the team during the event | `backend/knowledge/` | — |
| Sample PDF | — | Exam demo | written by the team | `samples/` | — |
| Blu Visual Teacher code | v8 | this app | written during the 24 hours | this repo | — |

## 9. Tests and results

```
py -3.11 -m unittest tests.test_core      # 25 unit tests (NLP, retrieval, schema, planner repair, validation, exam, safety)
py -3.11 tests/run_all_tests.py           # 14 end-to-end scenarios with a fake local AI (ports 8100/11500)
```

The end-to-end run uses a **fake** Ollama, so it tests the app's logic, not the real model's quality.
Result of the last run (silent voice, Linux test machine):

| Scenario | Result | Time |
|---|---|---|
| Valid topic → narrated lesson + MP4 checked (H.264 Main, 1280×720) | PASS (ready to play in 3.3 s) | 17.1 s |
| Named entity "Virat Kohli" → person lesson, labelled not verified | PASS | 14.2 s |
| Broad topic "Artificial Intelligence" → narrower choices | PASS | 0.0 s |
| Random text → refused / "did you mean" | PASS | 0.0 s |
| Misspelling "photosynthsis" → corrected | PASS | 11.0 s |
| AI writes off-topic scenes, no checked notes → rejected, honest message | PASS | 4.0 s |
| Exam from a PDF → grounded questions, unsupported question dropped, graded | PASS | 1.3 s |
| Tiny / broken PDF → clear error | PASS | 0.0 s |
| History delete (+ path tricks refused) | PASS | 0.0 s |
| Revoice without asking the AI again | PASS | 23.1 s |
| 60 s requested → 59.6 s lesson | PASS | 21.2 s |
| AI stops part-way → finished from checked notes | PASS | 28.5 s |
| Ollama off → matching offline lesson, or a clear message | PASS | 17.0 s |
| Voice model missing → clear error | PASS | 4.1 s |

**14/14 passed; 25/25 unit tests passed.** Earlier, with the real voice models, the timeline, audio and MP4
lengths matched exactly (42.742 s).

**Not tested in our build environment** (no access to the model downloads there): the real Phi-4-mini
output quality and IndicTrans2 translation quality. These were checked by hand on the team laptop; fill in
section 10.

## 10. Tested on (laptop specs)

| Laptop | CPU | RAM | GPU | Planner | Ready to play | Full lesson (60 s, en+hi) | MP4 export | Peak memory |
|---|---|---|---|---|---|---|---|---|
| _fill in_ | | | none | phi4-mini | | | | |

(The numbers appear under the player after each lesson, and in `data/lessons/<id>/meta.json`.)

## 11. Known limitations

- Exam mode needs a text PDF; scanned pages (images) are refused because there is no OCR.
- Lessons about people and topics outside the 10 checked topics use the AI's general knowledge and are
  labelled "not verified".
- Kannada, Bengali, Tamil and Telugu use the Hindi Kokoro voices with each language's own pronunciation
  rules, so the accent is close but not native. Indic Parler-TTS can be switched on in `backend/config.py`
  (larger and slower).
- On a CPU-only laptop the first lesson after start-up is slower while the model warms up.

## 12. Configuration

| Variable | Default | Use |
|---|---|---|
| `OLLAMA_MODEL` | `phi4-mini` | planner model |
| `BLU_TTS` | per language | `silent` = no audio (testing only) |
| `BLU_FPS` | `15` | MP4 frame rate |
| `BLU_BEAMS` | `2` | translation beams: 1 is fastest, 4 gives the best quality |
| `BLU_PLAN_MAX_S` / `BLU_STALL_S` | `300` / `90` | planner hard cap / allowed silence |
| `BLU_DATA` / `BLU_MODELS` | `data` / `models` | folders for lessons and voice models |
| `HF_HUB_OFFLINE` | set by `run.bat` | never touch the network |

## 13. Project structure

```
backend/
  app.py          FastAPI endpoints: lessons, jobs, history, analyze, exam
  pipeline.py     orchestration, streaming worker, smart validation, fallbacks, history
  topic_nlp.py    typo fix, gibberish check, entities, intent, broad topics (no model)
  retrieval.py    BM25 + optional embeddings over the checked notes
  knowledge.py    offline knowledge base; level- and length-aware lessons
  knowledge/      10 checked topics (*.json)
  planner.py      prompt, streaming Ollama call, scene parser, repair, single-scene re-ask
  schema.py       lesson schema, per-request JSON schema, length model
  translate.py    IndicTrans2 with caching
  tts.py          Kokoro / Parler (optional) / silent
  timeline.py     voice-first timing, per-scene audio, captions
  exporter.py     Playwright frames → FFmpeg MP4, ffprobe check
  memory.py       memory sampling
  documents.py    PDF → sections, chunks, sentences
  exam.py         question making, evidence check, grading
  warmup.py       loads models at start-up
  prebake.py      builds offline lessons
frontend/
  index.html, app.js, app.css     home, Learn, Exam, results, history; light/dark mode
  player.html, player.js/.css     lesson player and scene components
  fonts/                          Noto fonts (OFL)
tests/            test_core.py, run_all_tests.py, fake_ollama.py, smoke.py, stream_test.py
samples/          sample PDF for Exam mode
install.bat, run.bat, prebake.bat, requirements.txt
```

## 14. Troubleshooting

| You see | Fix |
|---|---|
| "only one usage of each socket address" | the app is already running: close the other window, or `taskkill /F /IM python.exe` |
| "Ollama is not running" | open the Ollama app, or run `ollama serve` in another window |
| lesson slow / timeout | choose 45 s, or `ollama pull qwen3:1.7b` and `set OLLAMA_MODEL=qwen3:1.7b` before `run.bat` |
| `No module named …` | run `install.bat` again |
| translation: "gated repo" | log in to Hugging Face and accept the model's terms (setup step 4) |
| "Voice model missing" | check `models\kokoro-v1.0.int8.onnx` and `models\voices-v1.0.bin` |
| `ffmpeg not found` | `winget install Gyan.FFmpeg`, then open a new Command Prompt |
| PDF refused | it is a scanned PDF or has almost no text: use a text PDF |
