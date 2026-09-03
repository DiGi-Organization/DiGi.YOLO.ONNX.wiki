# Architecture: ONNX vs CPython Inference

This document explains the technical architecture, execution models, and design decisions behind **DiGi.YOLO.ONNX** and its relationship with standard YOLO / CPython pipelines.

---

## 1. Background & Core Concepts

### What is CPython?
**CPython** is the reference implementation of the Python programming language, written in C.
- In machine learning, deep learning frameworks like **PyTorch** and **Ultralytics (YOLO)** require CPython because they bind directly to native C/C++ libraries, CUDA drivers, and GPU acceleration runtimes.
- In `DiGi.YOLO`, the baseline prediction runner (`Modify.Predict`) invokes an external CPython subprocess (`python.exe`) that loads the PyTorch weights (`.pt`) via Ultralytics to produce bounding box detections.

### What is ONNX?
**ONNX (Open Neural Network Exchange)** is an open, cross-platform format designed to represent machine learning models independently of any training framework.
- Neural network architectures and weights trained in PyTorch, TensorFlow, or Scikit-learn can be exported to a standardized `.onnx` graph file.
- An `.onnx` model can be loaded and executed directly inside native .NET applications using **ONNX Runtime** (`Microsoft.ML.OnnxRuntime`) without requiring Python or PyTorch on the executing machine.

---

## 2. Does YOLO Still Train the Weights?

**Yes.** There is a strict architectural separation between **Training** and **Inference (Prediction)**:

| Workflow Stage | Description | Tooling | Environment Requirements |
| :--- | :--- | :--- | :--- |
| **1. Model Training** *(periodic/one-time)* | Trains on annotated images, optimizes convolutional layers, and outputs PyTorch weights (`best.pt`). | **YOLO / PyTorch** | Requires Python, PyTorch, GPU/CUDA, Ultralytics. |
| **2. Model Export** *(one-time per model version)* | Converts the frozen `.pt` computational graph and weights into the universal format: `best.onnx`. | `yolo export format=onnx` | Executed once in the Python environment. |
| **3. In-Process Inference** *(production runtime)* | Evaluates images, preprocesses with letterboxing, runs inference, and parses bounding boxes. | **DiGi.YOLO.ONNX** | **Pure .NET / C# in-process.** No Python, no PyTorch, no pip packages required. |

> YOLO (Python) is always used to train the model and generate weights. Once trained and exported to `.onnx`, **no Python environment is needed on client or server machines running `DiGi.YOLO.ONNX`**.

---

## 3. Comparing Inference Approaches

```mermaid
graph TD
    subgraph "CPython Subprocess (DiGi.YOLO)"
        A1[Input Images] --> B1[Spawn python.exe Subprocess]
        B1 --> C1[Load PyTorch .pt Model]
        C1 --> D1[Inference in Python]
        D1 --> E1[Write Results to Disk / Stdout]
        E1 --> F1[C# Captures & Deserializes Output]
    end

    subgraph "In-Process ONNX (DiGi.YOLO.ONNX)"
        A2[Input Images] --> B2[Emgu.CV Preprocessing / LetterBox]
        B2 --> C2[In-Memory Tensor]
        C2 --> D2[Microsoft.ML.OnnxRuntime Inference]
        D2 --> E2[Parse Predictions in C#]
    end
```

### Key Advantages of In-Process ONNX Inference:
1. **Zero External Runtime Dependency:** Eliminates the requirement to deploy, configure, or maintain a Python runtime, virtual environments, or pip dependencies on target machines.
2. **Elimination of Process & I/O Overhead:** No OS process initialization latency (`Process.Start`), no disk serialization between processes, and direct memory exchange via tensors.
3. **Reproducibility & Parity:** Preprocessing is performed using Emgu.CV (OpenCV bindings matching the exact letterbox math Ultralytics uses), guaranteeing detection parity within numerical floating-point tolerances.
4. **Execution Provider Flexibility:** Supports native hardware acceleration (CPU, DirectML, CUDA) configured via host-level ONNX Runtime provider packages.
