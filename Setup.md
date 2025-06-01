# Installation
Requires Python 3.10 or later.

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

### Installation Troubleshooting


#### No space left on device
During installation, packages are extracted into your temporary folder. Some packages may require a few GB of temporary space. If you encounter this error even though your disk has plenty of space left, you might be running out of space on the RAM disk for the `/tmp` folder.

Try setting a different temporary folder and start the `setup.sh` like this:<br>
```
cd qapyq
mkdir tmp
TMPDIR=./tmp ./setup.sh
rmdir tmp
```


# Configuration
Most configuration can be done in the GUI. The settings are stored in `qapyq_config.json` inside the application's folder.

Some settings that may be worth changing manually in the config file are listed below.

## Default export path
The `path_export` setting in the config file is used as the default path for file choosers.<br>
When using a relative path in a path template for exporting files, it will also be based on this setting.

The default is the application's installation folder which is probably impractical. I suggest changing it to the top path of your datasets folder.

## Font
For better readability, qapyq uses a monospace font throughout the interface. A default font is included (DejaVu).

To change the font, edit the `font_monospace` path in the config file and point it to another TTF font file.<br>
When the path is empty, it will use the default monospace font as defined in your OS.

## GUI Scale
The user interface should be scaled automatically to your display's DPI and OS settings. If you wish to scale it further for better readability or space utilization, you can change the `gui_scale` setting in the config file.

## Filename suffix for masks
Masks are not loaded as images. They are ignored when loading files and folders, and they don't appear in the Gallery.<br>
The Gallery will check if a mask exists and display an icon.

The identification of masks is based on the `mask_suffix` setting in the config file. The default is `-masklabel`.
Currently, it simply checks if the filename ends with this suffix. For showing icons, the Gallery will only consider masks with `.png` extension, while the file loader will ignore all extensions. This works well with the format that OneTrainer expects, but might not work properly with other tools.

The Mask Tool allows defining a more flexible path template for loading and saving masks.

# Model Setup
To use automated captioning and masking, you first have to create presets for the AI models in the Model Settings, accessible via the burger menu in the top left corner of the Main Window.

qapyq makes no internet connections (except during the setup script) and does not automatically download models.<br>
Models need to be downloaded manually from https://huggingface.co. Some links to the model download pages are listed in the [Readme](https://github.com/FennelFetish/qapyq?tab=readme-ov-file#supported-models).

An exception is the `transparent-background` package for the "InSPyReNet RemBg" backend. When running this backend, it will attempt to download the model if it couldn't find it locally. It will also compile the model and create a new file next to it.

- GGUF vision models (for llama.cpp) consist of a single `.gguf` file + a multi-modal projector model (mmproj...gguf).
- The WD tagging models need the `.onnx` file + the `selected_tags.csv`.
- Ultralytics/YOLO detection models usually come as single files in `.onnx` or `.pt` format.
  - Models made for Adetailer should work too, since Adetailer also uses YOLO.
- All other models (transformers, torch) need the whole folder with all the files.

## Prequantized Models (AWQ/GPTQ)
These should work, but the required packages are not installed by default.
Installing those requires downgrading torch and CUDA versions and may have to be built from source.

## Configuration

### Caption / LLM
Visual models consists of a LLM and a visual part, which translates the image into something the LLM can understand. These models may require a great amount of video memory (VRAM). To reduce VRAM usage, you can enable quantization and/or load layers into your normal RAM on the CPU side. The more layers are loaded to the GPU, the faster the model will work. Support for quantization and layer offloading depends on the model and its version.

The available quantization options can compress the model's weights to 4 or 8 bits. This will reduce the quality of the output, though quantized large models might still perform better than smaller models. The inference speed with quantization depends on hardware support.

The Model Settings allow to specify the number of layers that should be loaded into the GPU's VRAM. It accepts relative values from `0%` (only CPU) to `100%` (fully loaded to GPU). While loading the model, the actual number of layers is logged to the console. The values may be different for each model.

Most time is usually spent generating the text. Encoding the image is faster. So when VRAM is short, it makes sense to keep the LLM on the GPU and offload some visual layers to the CPU first by reducing the `%` value in the Model Settings.

Use your OS' system monitor or your GPU driver's control panel to see the VRAM usage and adjust the layer settings accordingly.

### Tags

These models output all the known tags together with a confidence score. The `threshold` setting defines how to filter the tags: Only tags with a confidence score above the threshold are kept.

If your results contain lots of inaccurate tags, try raising the threshold a bit. If you want to include more uncertain tags, lower the threshold.

### Mask

Some models, like YOLO detection models, can detect various "classes" (types of objects, like person, face, hand, car, etc.). The list of supported classes should be part of the model's documentation. If it doesn't mention the classes, it might only support one class.

Often, we're only interested in a few of the classes. Put these classes into the text box and separate them with comma. You can create presets using the same model, but for different classes.<br/>
If the text box is empty, all detections are added to the mask.


## Known Issues
* For Ovis-1.6 to run multiple times, I had to make these changes to the model's code: [GitHub Issue](https://github.com/AIDC-AI/Ovis/issues/31#issuecomment-2395469771)
* InternVL2 doesn't follow system prompts well.
* InternVL2-26B couldn't see the images and only wrote about its hallucinations.
* Qwen2VL raises out-of-memory error when visual layers are offloaded to CPU, or when describing very large images.
* The onnx version of RMBG-2.0 issued warnings and was very slow. The transformers version works well.

## Example Configuration

### Model Settings for 24GB VRAM

| Model | Quantization | LLM GPU Layers | Visual GPU Layers |
| ----- | ------------ | -------------- | ----------------- |
| InternVL2 1B-8B | None | 100% | 100% |
| InternVL2 40B | NF4 | 100% | 0% |
| MiniCPM-V-2.6 32K Context | Q8 / f16 | 100% | 100% |
| Molmo-7B-D | None | 100% | 100% |
| Ovis1.6-Gemma2-9B | None | 100% | 0% |
| Qwen2-VL 2B/7B | None | 100% | 100% |

I haven't tried InternVL-2-76B or Qwen2-VL-72B.