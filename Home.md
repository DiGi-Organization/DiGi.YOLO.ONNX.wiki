In-process ONNX Runtime inference engine for YOLO object detection in architectural design and orthophoto imagery, removing external Python dependencies.

* **Target Framework:** `netstandard2.0`

### 📚 API Reference & Guides
* [DiGi.YOLO.ONNX Overview](DiGi.YOLO.ONNX/DiGi.YOLO.ONNX.Overview.md)
* [ONNX vs CPython Architecture](ONNX-vs-CPython-Architecture.md) — Architectural overview, training vs inference separation, and execution details
* [Classes](DiGi.YOLO.ONNX/DiGi.YOLO.ONNX.Classes.md) — Core models (`YOLOONNXPredictionOptions`, `YOLOONNXPredictionResult`, `LetterBox`)
* [Interfaces](DiGi.YOLO.ONNX/DiGi.YOLO.ONNX.Interfaces.md) — Marker interfaces (`IYOLOONNXObject`, `IYOLOONNXSerializableObject`)
* [Constants](DiGi.YOLO.ONNX/DiGi.YOLO.ONNX.Constants.md) — Model and processing constants

### 🚀 Key Features & Usage
* **In-Process Inference (`Modify.Predict`):** Execute YOLO inference directly in-process via `Microsoft.ML.OnnxRuntime.Managed` without calling out to `python.exe`.
* **Exact Preprocessing Parity:** Built on `Emgu.CV` (OpenCV) to replicate the exact letterboxing and normalization math used by Ultralytics.
* **Pure .NET Deployment:** Zero Python runtime, PyTorch, or pip package prerequisites on target client or server environments.

### 🔗 Dependencies
* [[DiGi.Core|https://github.com/DiGi-Organization/DiGi.Core/wiki]]
* [[DiGi.YOLO|https://github.com/DiGi-Organization/DiGi.YOLO/wiki]]

---

## 🌐 DiGi Ecosystem
* **Foundational:** [DiGi.Core](https://github.com/DiGi-Organization/DiGi.Core/wiki) | [DiGi.Math](https://github.com/DiGi-Organization/DiGi.Math/wiki) | [DiGi.Unit](https://github.com/DiGi-Organization/DiGi.Unit/wiki) | [DiGi.Log](https://github.com/DiGi-Organization/DiGi.Log/wiki)
* **Geometry & Graphics:** [DiGi.Geometry](https://github.com/DiGi-Organization/DiGi.Geometry/wiki) | [DiGi.GLTF](https://github.com/DiGi-Organization/DiGi.GLTF/wiki) | [DiGi.Rhino](https://github.com/DiGi-Organization/DiGi.Rhino/wiki)
* **GIS & Data:** [DiGi.GIS](https://github.com/DiGi-Organization/DiGi.GIS/wiki) | [DiGi.OSM](https://github.com/DiGi-Organization/DiGi.OSM/wiki) | [DiGi.BDOT10k](https://github.com/DiGi-Organization/DiGi.BDOT10k/wiki)
* **Simulation:** [DiGi.Analytical](https://github.com/DiGi-Organization/DiGi.Analytical/wiki) | [DiGi.Solar](https://github.com/DiGi-Organization/DiGi.Solar/wiki) | [DiGi.Tas](https://github.com/DiGi-Organization/DiGi.Tas/wiki)

*Part of the DiGi software suite for BIM and CAD integrations.*
