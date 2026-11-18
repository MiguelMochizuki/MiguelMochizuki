<h1 align="center">Miguel Mochizuki</h1>

<p align="center">
  ML engineer and CS undergrad at UFPB. I work on computer vision and healthcare AI, and I like building things from scratch in C++.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/miguel-mochizuki-36622a346"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:miguelmochizukisilva@gmail.com"><img src="https://img.shields.io/badge/Email-333333?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

### Now

- Leading research on AI-based medication measurement with DHauz and Hospital Israelita Albert Einstein (ARIA, UFPB).
- Building an agentic RAG system for breast cancer diagnostic reasoning with UPenn (ARIA, UFPB).
- Computer vision for amateur basketball analytics at TAIL.

### Open source

| Repo | What it is | Numbers |
|---|---|---|
| [nn-cpp](https://github.com/MiguelMochizuki/nn-cpp) | Tensor library in C++17 with reverse-mode autograd, conv layers and SGD. No external dependencies. | CNN on MNIST: 98.5% test accuracy, under 2 min on one CPU core |
| [riscv-student-pack](https://github.com/MiguelMochizuki/riscv-student-pack) | RV32I assembler that emits ELF32, plus an emulator. Each instruction is defined once and shared by both. | Output also runs on qemu-riscv32 |
| [fer-2013](https://github.com/MiguelMochizuki/fer-2013) | Calibrated ResNet18 emotion classifier (FER+ labels) that runs entirely in the browser via ONNX/WASM, with live camera and Grad-CAM++. [Live demo](https://miguelmochizuki.github.io/fer-2013/) | 85.6% accuracy, 0.769 macro-F1. int8 quantization: 44.7 to 11.3 MB for 0.3 pt of accuracy |
| [wikiart-search](https://github.com/MiguelMochizuki/wikiart-search) | C11 search engine over WikiArt metadata, with a sorted table and a splay tree behind one interface, an HTTP server and a web UI. | 80,042 works indexed, both structures benchmarked on the full set |
| [drive-sync](https://github.com/MiguelMochizuki/drive-sync) | Bash CLI that syncs PDFs with Google Drive through rclone, compressing them first with Ghostscript. Nine modules, JSON state with file locking, automatic rate-limit backoff, documented exit codes. | Test suite in bats, with rclone and gs mocked |

### Research and work

- Surgical gauze tracking: SORT-based tracker built on an occlusion-awareness hypothesis. +10% IDF1 over BoT-SORT on a private test set.
- Breast cancer diagnostic RAG (LangChain, FAISS): 89% R-precision on a curated breast-lesion dataset (to be published), plus synthetic data pipelines that generated 10,000+ clinical samples where patient data was restricted.
- CLIP team classifier: 95% accuracy across 15+ teams on occluded footage, +60% over HSV baselines.
- Siamese network with triplet loss for audio embeddings: 90%+ F1 on 5,000+ samples, cutting manual tagging by ~70%.
- Fidelis, a browser extension that helps physicians write prescriptions. Won the Builders Club hackathon in 2026.

### Stack

Python, C/C++17, SQL, Java, TypeScript. PyTorch, scikit-learn, XGBoost, LangChain, FAISS. FastAPI, ONNX, Docker, CMake, Linux.

### Recognition

- Fundação Estudar Leadership Fellow, 2026 (~0.4% acceptance)
- CAPES Talento Universitário, 2025 (top 5%)
- Young Researcher Prize, XXXI ENIC/UFPB, 2023 (top project in its field among 1,300+)
