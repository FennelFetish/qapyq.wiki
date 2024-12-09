# Installation
Requires Python.

By default, prebuilt packages for CUDA 12.4 are installed. If you need a different CUDA version, change the index URL in `requirements-pytorch.txt` and `requirements-llamacpp.txt` before running the setup script.

1. Git clone or [download](https://github.com/FennelFetish/qapyq/archive/refs/heads/main.zip) this repository.
2. Run `setup.sh` on Linux, `setup.bat` on Windows.
   - This will create a virtual environment that needs 7-9 GB.

If the setup scripts didn't work for you, but you manually got it running, please share your solution and raise an issue.

### Startup
- Linux: `run.sh`
- Windows: `run.bat` or `run-console.bat`

You can open files or folders directly in qapyq by associating the file types with the respective run script in your OS.<br/>
For shortcuts, icons are available in the `qapyq/res` folder.

### Update
If git was used to clone the repository, simply use `git pull` to update.

If the repository was downloaded as a zip archive, download it again and replace the installed files.

New dependencies may be added. If the program crashes or fails to start, run the setup script again to install the missing packages.


# Model Setup
To use automated captioning and masking, you first have to create presets for the AI models in the Model Settings, accessible via the burger menu in the top left corner of the Main Window.

qapyq makes no internet connections (except during the setup script) and does not automatically download models.
Models need to be downloaded manually from https://huggingface.co.

- GGUF vision models (for llama.cpp) consist of a single `.gguf` file + a multi-modal projector model (mmproj...gguf).
- The WD tagging models need the `.onnx` file + the `selected_tags.csv`.
- Ultralytics/YOLO detection models usually come as single files in `.onnx` or `.pt` format.
  - Models made for Adetailer should work too, since Adetailer also uses YOLO.
- All other models (transformers, torch) need the whole folder with all the files.

## Prequantized Models (AWQ/GPTQ)
These should work, but the required packages are not installed by default.
Installing those requires downgrading torch and CUDA versions and may have to be built from source.

## Known Issues
* For Ovis-1.6 to run multiple times, I had to make these changes to the model's code: [GitHub Issue](https://github.com/AIDC-AI/Ovis/issues/31#issuecomment-2395469771)
* InternVL2 doesn't follow system prompts well.
* InternVL2-26B couldn't see the images and only wrote about its hallucinations.
* Qwen2VL raises out-of-memory error when visual layers are offloaded to CPU, or when describing very large images.
* The onnx version of RMBG-2.0 issued warnings and was very slow. The transformers version works well.

## Example Configuration

### Model Settings for 24GB VRAM

Most time is usually spent generating the text. Encoding the image is faster. So when VRAM is short, it makes sense to keep the LLM on the GPU and offload some visual layers to the CPU first.

| Model | Quantization | LLM GPU Layers | Visual GPU Layers |
| ----- | ------------ | -------------- | ----------------- |
| InternVL2 1B-8B | None | -1 | -1 |
| InternVL2 40B | NF4 | -1 | 0 |
| MiniCPM-V-2.6 32K Context | Q8 / f16 | -1 | -1 |
| Molmo-7B-D | None | -1 | -1 |
| Ovis1.6-Gemma2-9B | None | -1 | 0 |
| Qwen2-VL 2B/7B | None | -1 | -1 |

I haven't tried InternVL-2-76B or Qwen2-VL-72B.