# NOTICE

This product includes a modified copy of the model **wd-vit-tagger-v3** by SmilingWolf
(https://huggingface.co/SmilingWolf/wd-vit-tagger-v3), licensed under the Apache License 2.0
(see `LICENSE-model.txt`).

Modifications made for this product:

- The ONNX model weights were dynamically quantized to 8-bit integers (QUInt8)
  using ONNX Runtime's quantization tool, to reduce download size and memory use in the browser.
- The quantized model was gzip-compressed and split into base64-encoded chunks
  under `model/` for static hosting. It is reassembled in the browser at runtime.

The tag list `tags.csv` is the model's `selected_tags.csv`, unmodified.
