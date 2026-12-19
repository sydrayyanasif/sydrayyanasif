# Syed Rayyan Ali

**AI software engineer at Accenture · MCA, Aligarh Muslim University ’26**

I build AI agents and document retrieval systems in Python. My recent experiments ask how to measure answer quality, when a retrieval system needs a second source, and whether a small neural network improves on a simple baseline.

[Portfolio and demo videos](https://sydrayyanasif.github.io/) · [LinkedIn](https://www.linkedin.com/in/syed-rayyan-ali-a36387226/) · [Download my CV](https://sydrayyanasif.github.io/Syed-Rayyan-Ali-CV.pdf)

## Featured project · [LocalMind 2.0](https://github.com/sydrayyanasif/LocalMind)

**[Try LocalMind in your browser →](https://sydrayyanasif.github.io/LocalMind/)** · Choose **Try two sample documents** to compare library policies. The demo quotes source passages and clears your files and chats on reload. No installation or API key needed.

I built LocalMind to make it easy to check an answer against the original document. Import PDFs, Word files, slides or spreadsheets, compare two sources side by side, and open a numbered citation to read the passage behind a claim.

[![LocalMind showing a 21-day loan period beside the highlighted passage in a sample library policy](https://sydrayyanasif.github.io/media/localmind-citation.png)](https://github.com/sydrayyanasif/LocalMind)

The [desktop app](https://github.com/sydrayyanasif/LocalMind#readme) adds model-generated answers and a persistent library.

- **Retrieval** combines BM25 with optional local MiniLM embeddings. Keyword search works without a model.
- **Follow-up questions** use recent turns from the same selection of sources. SQLite saves the library and chats on the device.
- **Provider choice** starts local. Ollama runs on the device. Opting into Groq can send questions, source excerpts, filenames and recent context to the cloud. Find evidence stays local.

[Setup guide](https://github.com/sydrayyanasif/LocalMind#first-use-on-a-new-computer) · [Retrieval tests](https://github.com/sydrayyanasif/LocalMind/blob/main/test_retrieval.py) · [Offline test runs](https://github.com/sydrayyanasif/LocalMind/actions/workflows/tests.yml)

## More projects

| Project | What to explore | Try it |
| --- | --- | --- |
| [LLM Evaluation Lab](https://github.com/sydrayyanasif/llm-evaluation-lab) | Can answer length give away a hallucination? Compare three detectors on 4,000 held-out HaluEval answers. | [Demo](https://sydrayyanasif.github.io/llm-evaluation-lab/) |
| [Graph RAG Intelligence](https://github.com/sydrayyanasif/graph-rag-intelligence) | Follow links between fictional documents to see when a second passage changes the answer. | [Demo](https://sydrayyanasif.github.io/graph-rag-intelligence/) |
| [Streaming ML Platform](https://github.com/sydrayyanasif/streaming-ml-platform) | Replay 46,543 taxi trips in batches and watch prediction errors change as the model learns. | [Demo](https://sydrayyanasif.github.io/streaming-ml-platform/) |
| [Neural Image Restoration](https://github.com/sydrayyanasif/neural-image-restoration) | Compare two neural networks against a bicubic baseline on grayscale crops or try an image of your own. | [Demo](https://sydrayyanasif.github.io/neural-image-restoration/) |
| [MedVision Segmentation](https://github.com/sydrayyanasif/medvision-segmentation) | Change the mask threshold and inspect where two U-Net variants disagree on synthetic shapes. Educational use only. | [Demo](https://sydrayyanasif.github.io/medvision-segmentation/) |

## Writing

- [Why a 0.989 F1 score made me suspicious](https://sydrayyanasif.github.io/answer-length.html) — A length-only control reveals a shortcut in a hallucination benchmark.
- [When bicubic interpolation beat my neural networks](https://sydrayyanasif.github.io/restoration.html) — What a 0.005 dB difference means on two test images.

## Tools I use

![Python](https://img.shields.io/badge/Python-194d67?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-194d67?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-914135?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-194d67?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-126354?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-194d67?style=flat-square&logo=docker&logoColor=white)

I’m interested in applied NLP, retrieval evaluation and computer vision. [Connect on LinkedIn](https://www.linkedin.com/in/syed-rayyan-ali-a36387226/) to discuss a project.
