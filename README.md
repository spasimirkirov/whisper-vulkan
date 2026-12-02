# whisper-vulkan

[whisper.cpp](https://github.com/ggml-org/whisper.cpp) built with **Vulkan** for Windows x64.
whisper.cpp publishes CPU and CUDA builds for Windows but no Vulkan build; this repository's
workflow builds one from an official whisper.cpp tag and publishes it as a release with the same tag.

Pal Engine downloads `whisper-vulkan-bin-x64.zip` from here when the user picks
**Force Vulkan** for speech recognition (AMD and Intel graphics cards).

## Build a release

Actions › Release › Run workflow, with the whisper.cpp tag (for example `v1.8.2`), or push that
tag. The zip holds one folder, `whisper-vulkan/`: `whisper-cli.exe`, `whisper-server.exe`, the
ggml DLLs and whisper.cpp's licence. `vulkan-1.dll` is not included: it comes with the graphics
driver.

## Licence

The workflow: MIT (see `LICENSE`). whisper.cpp: MIT, © The ggml authors (`LICENSE-whisper.cpp.txt`
in the zip).
