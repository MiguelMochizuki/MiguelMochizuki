<h1 align="center">Miguel Mochizuki</h1>

<p align="center">
  ML engineer and CS undergrad at UFPB, Tech Fellow 2026 (Programa Líderes Estudar, Fundação Estudar). I work on computer vision and healthcare AI, and I build things from scratch in C++.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/miguelmochizuki"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:miguelmochizukisilva@gmail.com"><img src="https://img.shields.io/badge/Email-333333?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

### Now

- Senior Researcher at ARIA/Dhauz with Hospital Israelita Albert Einstein, leading research on AI-based medication measurement.
- Research collaborator with the University of Pennsylvania on evidence-aware evaluation of a breast-lesion RAG system (arXiv preprint).
- AI Engineer at TAIL, the Northeast AI league (NLP and computer vision).

### Open source

| Repo | What it is | Numbers |
|---|---|---|
| [nn-cpp](https://github.com/MiguelMochizuki/nn-cpp) | Neural network library from scratch in C++17: N-D tensors, reverse-mode autograd, CNN/Transformer layers, hand-written BLIS-style GEMM (AVX2/FMA) on a deterministic thread pool. No external dependencies. | Faster than PyTorch CPU eager on 5 of 6 bundled workloads; CNN on MNIST: 98.6% in 18 s |
| [riscv-student-pack](https://github.com/MiguelMochizuki/riscv-student-pack) | RV32I assembler that emits ELF32, plus an emulator. Each instruction is defined once and shared by both. | Output also runs on qemu-riscv32 |
| [fer-2013](https://github.com/MiguelMochizuki/fer-2013) | Calibrated ResNet18 emotion classifier (FER+ labels) that runs entirely in the browser via ONNX/WASM, with live camera and Grad-CAM++. [Live demo](https://miguelmochizuki.github.io/fer-2013/) | 85.6% accuracy, 0.769 macro-F1. int8 quantization: 44.7 to 11.3 MB for 0.3 pt of accuracy |
| [snake-ai](https://github.com/MiguelMochizuki/snake-ai) | Agents trained with nn-cpp imitating a provably safe A* teacher; evolution-strategies fine-tuning beats the teacher by 11.3% fewer steps, zero deaths, generalizes across board sizes. | Board filled (397) with zero deaths in 12 games |
| [wikiart-search](https://github.com/MiguelMochizuki/wikiart-search) | C11 search engine over WikiArt metadata, with a sorted table and a splay tree behind one interface, an HTTP server and a web UI. | 80,042 works indexed, both structures benchmarked on the full set |
| [drive-sync](https://github.com/MiguelMochizuki/drive-sync) | Bash CLI that syncs PDFs with Google Drive through rclone, compressing them first with Ghostscript. Nine modules, JSON state with file locking, automatic rate-limit backoff, documented exit codes. | Test suite in bats, with rclone and gs mocked |

### Research and work

- Surgical gauze tracking at ARIA/Dhauz: occlusion-driven identity swaps and track fragmentation in multi-object tracking. Improved four SORT-family trackers on public uniform-appearance MOT benchmarks by +2.3 to +6.6 HOTA (validation); held-out test HOTA 62.2 → 63.7 and IDF1 62.5 → 67.3 with identical detections.
- Breast-lesion RAG with UPenn: how ground-truth construction shapes retrieval scores, evidence-aware evaluation protocol (arXiv preprint).
- CLIP team classifier: 95% accuracy across 15+ teams on occluded footage, +60% over HSV baselines.
- Siamese network with triplet loss for audio embeddings: 90%+ F1 on 5,000+ samples, cutting manual tagging by ~70%.
- Fidelis, a browser extension that helps physicians write prescriptions. Won the Builders Club hackathon in 2026.

### Stack

Python, C/C++17, SQL, Java, TypeScript. PyTorch, scikit-learn, XGBoost, LangChain, FAISS. FastAPI, ONNX, Docker, CMake, Linux.

### Recognition

- Tech Fellow 2026, Programa Líderes Estudar (Fundação Estudar), selected from thousands of applicants (~0.4% acceptance)
- CAPES Talento Universitário, 2025 (top 5%)
- Young Researcher Prize, XXXI ENIC/UFPB, 2023 (top project in its field among 1,300+)
