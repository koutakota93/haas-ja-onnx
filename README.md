# haas-ja-onnx

ONNX conversion of [StudioYebisu-ship-it/Haas-ja-v1.0-Ternary](https://huggingface.co/StudioYebisu-ship-it/Haas-ja-v1.0-Ternary)
(an unofficial ternary compression of [third-intelligence/Haas-ja-v1.0](https://huggingface.co/third-intelligence/Haas-ja-v1.0), Japanese ASR, Apache-2.0).
Not affiliated with Third Intelligence or StudioYebisu.

- `encoder.onnx.gz`: FastConformer encoder; ternary weights kept as 2-bit `com.microsoft.MatMulNBits` (block 32). Needs ONNX Runtime with contrib ops.
- `pred.onnx.gz` / `joint.onnx.gz`: TDT prediction network (stateful) and joint.
- `frontend.f32`: little-endian float32, Hann window (400) then mel filterbank [128, 257].
- `vocab.json`: SentencePiece pieces (id order) and ids to skip. Blank id = 3072.

Verified: output identical to the PyTorch reference on two test sentences. Licensed under Apache-2.0 (see LICENSE).
