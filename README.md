# pdf-mcp-table-models

ONNX exports of the two models behind pdf-mcp's optional table add-on
(`pdf-mcp[tables]`, `[tables] layout_model = true`). pdf-mcp downloads these
files on first use and checks each against the SHA-256 pinned in its package.

| file | bytes | sha256 |
|---|---|---|
| heron.onnx | 171726783 | 3371891d9f51dc9064edaf5fb1670af43729c01006b7fdff6e0df41e66e40051 |
| tatr_structure.onnx | 115802902 | eb3f73bcb70e0ea12984ab556be7c1c24a73f7b7e062aca70f25b67bf0031692 |

Sources:
- heron.onnx: docling-project/docling-layout-heron, revision
  8f39ad3c0b4c58e9c2d2c84a38465abf757272d8, Apache License 2.0.
- tatr_structure.onnx: microsoft/table-transformer-structure-recognition-v1.1-all,
  revision 7587a7ef111d9dcbf8ac695f1376ab7014340a0c, MIT License,
  Copyright (c) Microsoft Corporation.

Changes from the sources: converted from PyTorch to ONNX (opset 17). The
weights are unchanged. Both licence texts are attached (LICENSE-Apache-2.0.txt,
LICENSE-MIT-TATR.txt).
