# Sign Design and Cut downloads

Large files the Sign Design and Cut installer downloads, so they are not inside the setup file. Nothing here is the
program itself.

## AI picture tools (Remove background)

| File | What it is | Size | SHA-256 | From | License |
|---|---|---|---|---|---|
| `ai/models/silueta.onnx` | Silueta, the background removal model (a small copy of U2-Net) | 44,173,029 bytes | `75da6c8d2f8096ec743d071951be73b4a8bc7b3e51d9a6625d63644f90ffeedb` | the rembg project's model release (github.com/danielgatis/rembg, release v0.0.0) | Apache License 2.0 |
| `ai/engine/1.24.4/onnxruntime.dll` | ONNX Runtime 1.24.4, the engine that runs the model (Windows x64, with DirectML for the graphics card) | 17,328,152 bytes | `e7eedec6a6f26dc39dc948276a75ef6d2bee3fff944d874ceed0bbd3b97bff40` | Microsoft's NuGet package Microsoft.ML.OnnxRuntime.DirectML 1.24.4 | MIT (`LICENSE-onnxruntime.txt`, `ThirdPartyNotices-onnxruntime.txt`) |
| `ai/engine/1.24.4/onnxruntime_providers_shared.dll` | a small part of the same engine | 22,040 bytes | `265c8daf29637cb259cac8be9f08f2cd45f3883f0f0e4949cbfddd5b4cbec3b6` | the same package | MIT |
| `ai/engine/1.24.4/DirectML.dll` | DirectML 1.15.4, Microsoft's library for running models on the graphics card (DirectX 12) | 18,527,776 bytes | `9c9e6d822561c6c41b90e6994b3e8857cf1d66dbfb1e0c4c799c7c89b4e92da1` | Microsoft's NuGet package Microsoft.AI.DirectML 1.15.4 | Microsoft Software License Terms, redistributable (`LICENSE-DirectML.txt`, `ThirdPartyNotices-DirectML.txt`) |

The installer checks each file against its SHA-256 before using it, and puts them in the AI folder beside the program.
The engine's folder is named after its version: the program (Sign Design and Cut 1.3.10 and later) is built with the same
version's .NET part (Microsoft.ML.OnnxRuntime.Managed 1.24.4). A new engine version goes in a new folder; the old one
stays for older setups.

A PC without internet: download these four files on another PC and copy them into the `AI` folder beside
`SignDesignAndCut.exe` (for example `C:\Program Files\Sign Design and Cut\AI`); the program finds them at its next start.
