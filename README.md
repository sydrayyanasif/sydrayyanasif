# Syed Rayyan Ali

**Associate Software Engineer at Accenture · MCA, Aligarh Muslim University ’26**

I build AI-assisted software and document retrieval systems in Python. My projects cover data pipelines, graph-based retrieval, parallel processing and machine learning evaluation.

[Portfolio and demo videos](https://sydrayyanasif.github.io/) · [LinkedIn](https://www.linkedin.com/in/syed-rayyan-ali-a36387226/) · [Download my CV](https://sydrayyanasif.github.io/Syed-Rayyan-Ali-CV.pdf)

## Featured project · [LocalMind 3.0](https://github.com/sydrayyanasif/LocalMind)

**[Explore the retrieval benchmark →](https://sydrayyanasif.github.io/LocalMind/benchmark.html)** · On 12 paraphrased questions, hybrid search placed the expected passage in the top three 11 times, compared with twice for keyword search. Both methods also returned unrelated results when evidence was missing.

**[Try LocalMind in your browser →](https://sydrayyanasif.github.io/LocalMind/?v=3.0)** · Choose **Try two sample documents** to compare library policies. The demo quotes source passages and clears your files and chats on reload. No installation or API key needed.

I built LocalMind to make it easy to check an answer against the original document. Import PDFs, Word files, slides or spreadsheets, compare two sources side by side, and open a numbered citation to read the passage behind a claim.

[![LocalMind 3.0 comparing loan periods with highlighted passages from two sample PDFs](https://sydrayyanasif.github.io/media/localmind.png?v=3.0)](https://github.com/sydrayyanasif/LocalMind)

The [desktop app](https://github.com/sydrayyanasif/LocalMind#readme) adds model-generated answers and a persistent library.

- **Retrieval** combines BM25 with optional local MiniLM embeddings. Keyword search works without a model.
- **Follow-up questions** use recent turns from the same selection of sources. SQLite saves the library and chats on the device.
- **Provider choice** starts local. Ollama runs on the device. Opting into Groq can send questions, source excerpts, filenames and recent context to the cloud. Find evidence stays local.

[Setup guide](https://github.com/sydrayyanasif/LocalMind#first-use-on-a-new-computer) · [Retrieval tests](https://github.com/sydrayyanasif/LocalMind/blob/main/test_retrieval.py) · [Offline test runs](https://github.com/sydrayyanasif/LocalMind/actions/workflows/tests.yml)

## Data engineering and AI projects

| Project | Focus | Evidence |
| --- | --- | --- |
| [Streaming ML Platform](https://github.com/sydrayyanasif/streaming-ml-platform) | On 46,543 scored NYC taxi trips, updating every 250 trips gave $1.71 mean absolute error versus $2.04 every 4,000. | [Demo](https://sydrayyanasif.github.io/streaming-ml-platform/) · [Study](https://sydrayyanasif.github.io/streaming-ml-platform/benchmark.html) |
| [Graph RAG Intelligence](https://github.com/sydrayyanasif/graph-rag-intelligence) | Explore 12 PyPI packages and compare dependency retrieval with direct lookup. | [Demo](https://sydrayyanasif.github.io/graph-rag-intelligence/) · [Study](https://sydrayyanasif.github.io/graph-rag-intelligence/benchmark.html) |
| [Parallel Document Intelligence](https://github.com/sydrayyanasif/parallel-doc-intelligence) | Compare serial, thread, process and hybrid document pipelines with output parity checks. | [Benchmark guide](https://github.com/sydrayyanasif/parallel-doc-intelligence#benchmark-results) |
| [LLM Evaluation Lab](https://github.com/sydrayyanasif/llm-evaluation-lab) | Matching answer lengths reduced the length-only detector’s AUC from 0.970 to 0.500 in the HaluEval experiment. | [Demo](https://sydrayyanasif.github.io/llm-evaluation-lab/) · [Study](https://sydrayyanasif.github.io/llm-evaluation-lab/benchmark.html) |

## Computer vision studies

- [Neural Image Restoration](https://github.com/sydrayyanasif/neural-image-restoration) · [Study](https://sydrayyanasif.github.io/neural-image-restoration/benchmark.html) · Compare noisy image reconstructions across three photographs.
- [MedVision Segmentation](https://github.com/sydrayyanasif/medvision-segmentation) · [Study](https://sydrayyanasif.github.io/medvision-segmentation/benchmark.html) · Compare U-Net and thresholding on synthetic shapes and an MRI atlas.

[Pinned research tables and source revisions](https://github.com/sydrayyanasif/sydrayyanasif.github.io/blob/main/research/README.md) support the selected benchmark claims above and below.

## Applications

- [HomeawayHome](https://github.com/sydrayyanasif/HomeawayHome) · [Sample preview](https://sydrayyanasif.github.io/HomeawayHome/) · Housing search and booking. The full backend needs a configured database.
- [Licentix](https://github.com/sydrayyanasif/licentix) · [Preview](https://sydrayyanasif.github.io/licentix/) · Licensing form validation and application interface.
- [Appointment form study](https://github.com/sydrayyanasif/project02) · [Sample preview](https://sydrayyanasif.github.io/project02/) · Responsive fictional appointment slots.

## Writing

- [Why a 0.989 F1 score made me suspicious](https://sydrayyanasif.github.io/answer-length.html) — A length-only control reveals a shortcut in a hallucination benchmark.
- [When bicubic interpolation beat my neural networks](https://sydrayyanasif.github.io/restoration.html) — What a 0.005 dB difference means on two test images.

## Education

- **MCA**, Aligarh Muslim University, 2026 · 8.042/10, First Division with Distinction
- **BSc (Honours), Physics**, Aligarh Muslim University, 2023 · 7.271/10, First Division

## Tools I use

![Python](https://img.shields.io/badge/Python-194d67?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-194d67?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-914135?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-194d67?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-126354?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-194d67?style=flat-square&logo=docker&logoColor=white)

I’m interested in applied NLP, retrieval evaluation and computer vision. [Connect on LinkedIn](https://www.linkedin.com/in/syed-rayyan-ali-a36387226/) to discuss a project.
