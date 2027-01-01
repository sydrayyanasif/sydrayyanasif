# Syed Rayyan Ali

**AI software engineer at Accenture · MCA, Aligarh Muslim University ’26**

I build AI agents and document retrieval systems in Python. My recent experiments ask how to measure answer quality, when a retrieval system needs a second source, and whether a small neural network improves on a simple baseline.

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

## More projects

| Project | What to explore | Try it |
| --- | --- | --- |
| [LLM Evaluation Lab](https://github.com/sydrayyanasif/llm-evaluation-lab) | Matching the two classes by unique word count reduced the length-only detector’s AUC from 0.970 to 0.500. | [Demo](https://sydrayyanasif.github.io/llm-evaluation-lab/) · [Study](https://sydrayyanasif.github.io/llm-evaluation-lab/benchmark.html) |
| [Graph RAG Intelligence](https://github.com/sydrayyanasif/graph-rag-intelligence) | Explore 12 PyPI packages and trace the dependencies behind requests, pandas and scikit-learn. | [Demo](https://sydrayyanasif.github.io/graph-rag-intelligence/) · [Study](https://sydrayyanasif.github.io/graph-rag-intelligence/benchmark.html) |
| [Streaming ML Platform](https://github.com/sydrayyanasif/streaming-ml-platform) | Updating every 250 trips cut mean absolute error from $2.04 to $1.71 compared with updating every 4,000 trips. | [Demo](https://sydrayyanasif.github.io/streaming-ml-platform/) · [Study](https://sydrayyanasif.github.io/streaming-ml-platform/benchmark.html) |
| [Neural Image Restoration](https://github.com/sydrayyanasif/neural-image-restoration) | Compare 48 patches from three more photographs. With added noise, SRCNN led on structural similarity while bicubic retained a slight PSNR lead. | [Demo](https://sydrayyanasif.github.io/neural-image-restoration/) · [Study](https://sydrayyanasif.github.io/neural-image-restoration/benchmark.html) |
| [MedVision Segmentation](https://github.com/sydrayyanasif/medvision-segmentation) | U-Net averaged 0.966 Dice on synthetic shapes and 0.686 on an MRI atlas. Simple thresholding led on the atlas at 0.726. | [Demo](https://sydrayyanasif.github.io/medvision-segmentation/) · [Study](https://sydrayyanasif.github.io/medvision-segmentation/benchmark.html) |

[Pinned research tables and source revisions](https://github.com/sydrayyanasif/sydrayyanasif.github.io/blob/main/research/README.md) support the selected benchmark claims above and below.

## Applications

- [HomeawayHome](https://github.com/sydrayyanasif/HomeawayHome) · [Sample preview](https://sydrayyanasif.github.io/HomeawayHome/) · Housing search and booking. The full backend needs a configured database.
- [Licentix](https://github.com/sydrayyanasif/licentix) · [Preview](https://sydrayyanasif.github.io/licentix/) · Licensing form validation and application interface.
- [Appointment form study](https://github.com/sydrayyanasif/project02) · [Sample preview](https://sydrayyanasif.github.io/project02/) · Responsive fictional appointment slots.

## Writing

- [Why a 0.989 F1 score made me suspicious](https://sydrayyanasif.github.io/answer-length.html) — A length-only control reveals a shortcut in a hallucination benchmark.
- [When bicubic interpolation beat my neural networks](https://sydrayyanasif.github.io/restoration.html) — What a 0.005 dB difference means on two test images.

## Tools I use

![Python](https://img.shields.io/badge/Python-194d67?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-194d67?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-914135?style=flat-square&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-194d67?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-126354?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-194d67?style=flat-square&logo=docker&logoColor=white)

I’m interested in applied NLP, retrieval evaluation and computer vision. [Connect on LinkedIn](https://www.linkedin.com/in/syed-rayyan-ali-a36387226/) to discuss a project.
