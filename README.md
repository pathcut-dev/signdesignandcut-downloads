# Sign Design and Cut downloads

Large files the Sign Design and Cut installer downloads, so they are not inside the setup file. Nothing here is the
program itself.

## AI picture tools (Remove background)

| File | What it is | Size | SHA-256 | From | License |
|---|---|---|---|---|---|
| `ai/models/silueta.onnx` | Silueta, the background removal model (a small copy of U2-Net) | 44,173,029 bytes | `75da6c8d2f8096ec743d071951be73b4a8bc7b3e51d9a6625d63644f90ffeedb` | the rembg project's model release (github.com/danielgatis/rembg, release v0.0.0) | Apache License 2.0 |

The installer checks each file against its SHA-256 before using it. The AI engine (ONNX Runtime, MIT) is added here
with the program version that uses it.
