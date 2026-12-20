# Installation

See [Setup](https://github.com/FennelFetish/qapyq?tab=readme-ov-file#setup) in the readme.

If you encounter errors during setup, you can try deleting the `.venv` folder that was created inside the qapyq folder, then run the setup script again.

Deleting the `.venv` folder is also needed to switch between Python versions. When changing the compute platform, it might also be safer to delete the `.venv` and reinstall from scratch.

## Troubleshooting

### No space left on device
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

## GUI Scale
The user interface should be scaled automatically to your display's DPI and OS settings. If you wish to scale it further for better readability or space utilization, you can change the `gui_scale` setting in the config file.

## Color Scheme
The appearance should automatically match your OS settings. If this detection fails, you can change the color scheme manually by setting `color_scheme` to either `dark` or `light`.

## Color Palette
Some system themes, like the popular Breeze theme, have unfortunate color combinations which make it hard to discern certain UI elements. Hence, qapyq defines its own color palette while preserving your system's highlight color.<br>
To use your system colors instead, set `load_color_palette` to `false` in the config.

## Font
For better readability, qapyq uses a monospace font throughout the interface. A default font is included (DejaVu).

To change the font, edit the `font_monospace` path in the config file and point it to another TTF font file.<br>
When the path is empty, it will use the default monospace font as defined in your OS.

## Image EXIF Transformation
Images may contain information about rotation or flipping. This transformation is ignored by default, because:
1) Some training tools seem to ignore EXIF information, so it's probably better to see the images in their native state and rotate them manually.
2) Applying transformation might invalidate existing masks.
3) It can slow down thumbnail generation a bit.

To enable EXIF transformation globally, change the `exif_transform` setting from "false" to "true", and also change it on remote hosts if needed. The image viewer, thumbnails in the gallery, variables in path templates, image size stats and inference backends will then use the transformed versions of the images.

## Filename suffix for masks
Masks are not loaded as images. They are ignored when loading files and folders, and they don't appear in the Gallery.<br>
The Gallery will check if a mask exists and display an icon.

The identification of masks is based on the `mask_suffix` setting in the config file. The default is `-masklabel`.
Currently, it simply checks if the filename ends with this suffix. For showing icons, the Gallery will only consider masks with `.png` extension, while the file loader will ignore all extensions. This works well with the format that OneTrainer expects, but might not work properly with other tools.

The Mask Tool allows defining a more flexible path template for loading and saving masks.

## GPU Device Number
If you have multiple GPUs, you can set the device number in the `infer_devices` setting. This setting takes a list of values, but only the first one is used currently.

To use multiple GPUs at once for data parallel processing, you can setup multiple hosts for the local machine and spawn multiple inference subprocesses.<br/>
See [Host Setup for Remote Inference](https://github.com/FennelFetish/qapyq/wiki/Setup#host-setup-for-remote-inference).


# Setup Autocomplete
Tags from your groups in the Caption Window are automatically included in the autocomplete suggestions when typing. They are prioritized before tags from CSV files.

For a guide to using autocomplete and keyboard shortcuts, see [Autocomplete](https://github.com/FennelFetish/qapyq/wiki/User-Guide-%E2%80%90-Captioning#autocomplete).

## Load Tags from CSV Files
To load CSV files with tags for autocomplete, copy the CSV files into the `qapyq/user/autocomplete` folder.

You can use the `selected_tags.csv` from tagging models, or download a more extensive Danbooru/e621 tag list from: https://github.com/DraconicDragon/dbr-e621-lists-archive

qapyq will try to detect columns with tags, aliases, category and count. A column with tags is required, the others are optional.

You can load multiple CSV files and also add your own file with aliases for shortcuts. Duplicate tags and aliases are ignored.

### Categories
By default, tags from the Artist and Copyright category are excluded. You can change the list of excluded categories through the `exclude_categories` setting in `qapyq_config.json`. Reducing the number of tags like that will improve loading and search time.

These are the common categories in Danbooru and e621 lists:
| Nr | Category |
| -- | ----- |
| 0  | General |
| 1  | Artists |
| 3  | Copyright |
| 4  | Character |


# Window positioning on Wayland
Size and position of all windows are saved and restored when qapyq starts. When using a Wayland display server on Linux however, restoring the positions of windows is not allowed.

To restore window positions on Wayland, you can apply one of these fixes:

### A) Fallback to XWayland
Set this environment variable before executing qapyq's run script:<br>
`export QT_QPA_PLATFORM="xcb"`

### B) KDE Window Rules (recommended)
On KDE you can create window rules for remembering the window positions.

1. Go to `System Settings` ➜ `Window Management` ➜ `Window Rules`.
2. Create a new rule
   - There's a `Detect Window Properties` button that you can use to auto-fill values for a window.
3. Open qapyq and use `Detect Window Properties` on qapyq's Main Window.
   - Use the detected window class and change it to `Substring match`: `python3`
   - Make sure "Match whole window class" is set to "Yes".
4. Manually set these values:
   - Window types: Normal window
   - Window title: Regular expression<br>
     `^((?!Caption|Gallery|Stats|Batch|Model Settings).)*qapyq$`
5. Add a property:
   - Position: Remember
6. Save this rule

Then go back to the list of window rules and duplicate this rule.
1. Only change "Window title" to "Exact match" and the value `Gallery - qapyq`
2. Repeat this step and create rules for the other windows:
   - `Caption - qapyq`
   - `Stats - qapyq`
   - `Batch - qapyq`


# Model Setup
To use automated captioning and masking, you first have to create presets for the AI models in the Model Settings, accessible via the `☰`-menu in the top left corner of the Main Window.

qapyq makes no internet connections (except during the setup script) and does not automatically download models.<br>
Models need to be downloaded manually from https://huggingface.co. Some links to the model download pages are listed in the [Readme](https://github.com/FennelFetish/qapyq?tab=readme-ov-file#supported-models).

An exception is the `transparent-background` package for the "InSPyReNet RemBg" backend. When running this backend, it will attempt to download the model if it couldn't find it locally. It will also compile the model and create a new file next to it.


## Required Model Files
The `Backend` options in the Model Settings show which inference library they use in parentheses. Each library expects different file formats.

For some models, you have to enter a path to a single file in the Model Settings. For other models, you have to enter a folder.<br>
This is not always consistent for a library. Use the `Choose` button - the dialog tells you in its title what the backend expects.

The following sections describe the expected files per library.

### Files for llama.cpp Backends (GGUF)
GGUF vision models are available in different quantizations. For best speed, choose one that fits your GPU. The total file size is a good estimate of how much memory it takes, but leave some space for context and your desktop (2-3 GB).

You'll need:
- One `.gguf` file.
  - Sometimes there are multiple shards with names like `001-of-002.gguf`. Place them into the same folder and choose the first file in the Model Settings.
  - Note that the second shard for `Qwen4-35B-A3B` stays on the disk and does not consume RAM or VRAM.
- One multi-modal projector model: `mmproj...gguf`
  - Choose `FP16`/`BF16` for faster encoding. `FP32` is slightly more accurate but slower.

LLMs for Batch Transform don't need the `mmproj` file.<br>
You can also load vision models in the LLM tab, just without the projector.

To speed up inference with the "Draft Tokens" setting (speculative decoding), the model must include MTP layers. The linked Qwen 3.8/4 GGUF files from unsloth include these.

### Files for Torch / Transformers Backends
Both these libraries usually load a folder and need multiple or all the files that are listed on the download page, including:
- Model weights (`.safetensors`/`.bin`/`.pt`)
  - Some models are available in multiple formats. In that case you generally only need one of the files. If available, take the `.safetensors` file.
- Configuration (`.json`/`.txt`/`.jinja`)
- And possibly Python code (`.py`)

Download these files into the same folder.<br>
Avoid using `.` (dot) in folder names for transformers models. Apparently there are issues with loading and the resulting error message is misleading.

I haven't fully tested which files are necessary for each model, but generally, you don't need docs (`.md`), images or examples.<br>
For the tagging models specifically:

| Tagging Backend                     | Required Files |
|-------------------------------------|----------------|
| JoyTag <sup>(torch)</sup>           | `config.json`, `model.safetensors`, `top_tags.txt` |
| PixAI 1.0 <sup>(transformers)</sup> | `config.json`, `model.safetensors`, `preprocessor_config.json`, `tagger_pipeline.py` |

### Files for ONNX Backends
ONNX models are used for tagging, masking and embeddings (semantic sorting).<br>

#### ONNX Tagging Models
The `WD` and `PixAI 0.9` backends need:
- One `.onnx` model file.
- The tag list: `selected_tags.csv`

The CSV file is the same for all WD variants. PixAI uses a different tag list.

#### ONNX Masking Models
The `SAM3` backend expects 3 ONNX files in the same folder. Download one of each: `decoder`, `image_encoder`, `language_encoder`<br>
Take the `fused_fp16` variants for CUDA, `fp16` for GPU inference generally, and FP32 for CPU (no special suffix in the filename).<br>
If you place multiple variants into the same folder, the loader will prioritize in the above order.

For YOLO, see below (ultralytics).

#### ONNX Embedding Models
Embedding models for the ONNX backend need:
- The whole folder with the configuration and tokenizer files (`*.json`, `tokenizer.model`).
- One ONNX vision model: `vision_model_fp16.onnx`
- One ONNX text model: `text_model.onnx`
- If there's an `.onnx` and `.onnx_data` file, you'll need both.
  - Choose the `.onnx` file in qapyq's Model Settings.

The linked pages provide ONNX models in different sizes. I suggest using the FP16 vision model and the largest text model, since the latter is fast and only used once for encoding the prompt.

### Files for the Ultralytics Backend (Masking)
Ultralytics/YOLO detection models usually come as single files in `.onnx` or `.pt` format.<br>

Search for [object detection](https://huggingface.co/models?pipeline_tag=object-detection) models on huggingface.<br>
Models made for Adetailer should work too, since Adetailer also uses YOLO.

### Files for the Spandrel Backend (Image Upscaling)
The upscale models are single files and come in different formats: `.safetensors`, `.pth` and possibly others.<br>
For a list of supported architectures, check the [spandrel](https://github.com/chaiNNer-org/spandrel#model-architecture-support) documentation.


## Prequantized Models (AWQ/GPTQ)
These should work, but the required packages are not installed by default.
Installing those requires downgrading torch and CUDA versions and may have to be built from source.


## Configuration

### Caption / LLM
Visual models consists of an LLM and a visual part, which translates the image into something the LLM can understand. These models may require a great amount of video memory (VRAM). To reduce VRAM usage, you can use quantization and/or load layers into your normal RAM on the CPU side. The more layers are loaded to the GPU however, the faster the model will work. 

`LLM GPU Layers` accepts relative values from `0%` (only CPU) to `100%` (fully loaded to GPU). While loading the model, the actual number of layers is logged to the console. The values may be different for each model.

Use your OS' system monitor or your GPU driver's control panel to see the VRAM usage and adjust the settings accordingly.

#### llama.cpp Backend
Choose the backend that matches the model so it uses the right settings for inference. Try the `Generic GGUF` backend if no dedicated backend exists.

The llama.cpp backend uses a fixed context size which directly influences VRAM usage. To fit a model on your GPU, `Context Length` should be the first thing to tune. A size of 3072-4096 should be enough for 1-2 megapixel images, and lower values may be faster. Larger input (massive prompts or videos), thinking mode or multi-turn conversations with long answers will need more.

For GGUF Mixture-of-Experts models you can keep some experts on the CPU to save VRAM (increase `MoE CPU Layers` one-by-one). This runs faster than reducing `LLM GPU Layers`. `Batch Size` affects input processing speed and VRAM too. Try different combinations of these settings until the model fits and you get the best end-to-end speed for your prompts.

For models that include MTP layers (Qwen 3.8 and 4), increase `Draft Tokens` to 2-4 to enable speculative decoding which provides a large speed boost. Adjust it one-by-one and watch the logged timings and acceptance rate in the console. The `Batch Size` setting seems particularly relevant with speculative decoding.

#### Transformers Backend
The transformers backend loads models in BF16 if supported, or FP16 otherwise. For CPU inference it's always FP32.

The available quantization options can compress the model's weights to 4 or 8 bits. This will reduce the quality of the output, though quantized large models might still be more accurate than smaller models in 16 bit. The inference speed with quantization depends on library/hardware support.

The transformers backend additionally allows to load some visual layers to the CPU instead of the GPU.<br>
Most time is usually spent generating the text. Encoding the image is faster. So when VRAM is short, it makes sense to keep the LLM fully on the GPU and reduce `Vis GPU Layers` first in the Model Settings.

Support for quantization and layer offloading depends on the model and its version.

#### Sampling Settings
Each model may prefer different settings for `Temperature`, `Top K`, the penalties, etc. The defaults work, but check the model's documentation on huggingface for their optimal values which may affect accuracy. Note however, the presented values are not necessarily the best. E.g. with grounding tags, increasing `Presence Penalty` might have a detrimental effect since llama.cpp includes the prompt in its 64-token window for penalties.

#### Examples for 24GB VRAM
RTX 4090, AMD Ryzen 9 5950X 16C32T, 64GB DDR4 RAM @ 3800 MT/s, PCIe v4.0 NVMe<br>
The following configurations use around 22GB on top of ~2GB that the desktop + browser uses.<br>
`tok/s` shows the rough magnitude of effective tokens per second for reference, 1MP image, includes processing.

| Model                  | mmproj | Context | LLM GPU Layers | MoE CPU Layers | Draft Tokens | Threads | Batch Size | tok/s |
|------------------------|--------|---------|----------------|----------------|--------------|---------|------------|-------|
| Qwen3.6 35B-A3B Q4_K_M | BF16   | 4096    | 100%           | 3              | -            | 15      | 832        | ~90
| Qwen3.8 27B Q5_K_XL    | BF16   | 3072    | 100%           | -              | 2            | 15      | 512        | ~50
| Qwen4 35B-A3B IQ4_XS   | FP16   | 4096    | 100%           | 0              | 2            | 15      | 832        | ~130


### Tags

Tagging models output all the known tags together with a confidence score. The `threshold` setting defines how to filter the tags: It keeps only the tags with a score above the threshold, then sorts them by score with the most confident tags first.

The thresholds default to a model's recommended values.<br>
If your results contain lots of inaccurate tags, try raising the threshold a bit. If you want to include more uncertain tags, lower the threshold.

Some models group their tags into categories, like characters or SFW rating. qapyq sorts each category individually and merges them in the displayed order with rating and characters at the front.<br>
When "Only Best Match" is enabled for a category, it will only output the tag with the best score (if it lies above the threshold).

You can override the threshold for each of your groups in the Caption Window. Tags that you've added to the group then use the overridden value, but are still sorted with the original category. See [Tag Generation Overrides](https://github.com/FennelFetish/qapyq/wiki/User-Guide-%E2%80%90-Captioning#tag-generation-overrides).

#### Adaptive Threshold
MCUT is a simple yet efficient algorithm used for classification problems that finds the biggest gap in scores. For example, when tags with the scores `0.9, 0.8, 0.5, 0.4` are returned, MCUT will define a dynamic threshold in the middle between 0.8 and 0.5.<br>
However, the threshold found this way is often very high and would exclude many valid tags. And since it ignores and overrides the user-defined threshold, it's not tunable.

qapyq implements two experimental threshold modes that are based on MCUT. It repeatedly applies MCUT to the remaining scores to create clusters of tags, separated by the largest gaps in scores.<br>
For example: `0.9, 0.8 | 0.5, 0.4, 0.3 | 0.1` (3 clusters separated by `|`)

Which clusters are included in the output depends on the selected threshold and mode:
- "Adaptive Strict" excludes the whole cluster when some of its tags have a score below the threshold.
  - In the example above, a threshold of 0.35 would exclude the second cluster, because it ends with 0.3.
  - Thus, this mode would *raise* the defined threshold to 0.65.
- "Adaptive Lax" will include this cluster, even when some scores are below the threshold.
  - In the example above, a threshold of 0.35 would include the second cluster, because it starts with 0.5.
  - Thus, this mode would *lower* the defined threshold to 0.2.

Adaptive thresholds are computed across all scores, not per-category. All tags of the best cluster are always included when an adaptive mode is selected. A threshold of 1.0 for both modes is equivalent to the original MCUT.


### Mask

Some models, like `YOLO` detection models, can detect various "classes" (types of objects, like person, face, hand, car, etc.). The list of supported classes should be part of the model's documentation. If it doesn't mention the classes, it might only support one class.<br/>
The "Detect" operation in the Mask Tool has a "Retrieve" button which can load the classes directly from a model.

Often, we're only interested in a few of the classes. Put these classes into the text box and separate them with comma. You can create presets using the same model, but for different classes.<br/>
If the text box is empty, all detections are added to the mask.

For using a multi-modal LLM for detection (i.e. `Qwen`), you first have to create a caption preset, then reuse that preset in the Mask tab. The sampling settings are ignored and it will use greedy sampling for detection tasks. Use any word or short sentence for the classes.

`SAM3` prefers short noun phrases like "man", "dark hair" or "left arm".


### Embedding
Embedding models encode images and text prompts into feature vectors, each around 3-6 KB in size. The image features are cached to disk with hashed filenames inside the `qapyq/.cache/embedding` folder. Each `.npy` file corresponds to a folder. Simply delete the `.cache` folder to clear the cache.

I recommend SigLIP2 (giant-opt-384) with the ONNX backend: It loads and processes faster than the transformers backend, it only loads the required model (text/vision), and the models are available with different quantizations.

#### Prompt Templates
To better extract the meaning, text prompts are augmented with templates. This means, when we enter for example "a cat" to sort the images by their "catness", the average of multiple text embeddings is used:
```
a photo of a cat
a drawing of a cat
a cat shown in an illustration
...
```
You can see and change the templates inside the `qapyq/user/embedding-prompt-templates/` folder. Each line must contain a `{}`-placeholder, which is replaced with the prompt. Empty lines and comments starting with `#` are ignored.<br>
Creating new `.txt` files inside that folder and subfolders will make them available for selection in the Model Settings.

`default.txt` contains a list of templates. `prompt-only.txt` disables the augmentation.<br>
These two files will be reset when updating. Create new files if you want to add your own templates.

#### Image Processing
The original models were trained on center-cropped square images, and they expect square images as the input during inference. However, center-cropping could miss some important parts of the images that we're looking for.

qapyq implements different processing strategies (ONNX backend only) to handle non-square images:
- Center Crop
  - Like the original. Might cut away important parts of an image.
- Squish to Square:
  - Simply resize an image and distort it by changing the aspect ratio.
  - Is fast and works quite well, despite the distortion.
- Multi Patch
  - Create multiple crops along the longer axis and combine the embeddings using the selected aggregate function.
  - The number of patches depends on the aspect ratio, while an overlap of at least 1/8 is ensured.
  - If the aspect ratio is close to square, it resizes and squishes the image instead.
  - This is slower and the speed depends on the aspect ratios in your dataset.

Multi Patch has different modes:
- Force centering in landscape orientation
  - For images which are wider than tall, the number of patches is rounded up to the next odd number. This ensures that the middle patch is still a "center crop", like the model expects.
- Force centering in portrait orientation
  - Likewise, for images which are taller than wide.
- Always force centering
  - Always round up the patch count to the next odd number.

Since "force centering" generates more patches that need to be encoded, it will be slower. I settled on "Force centering in landscape orientation". Images in portrait orientation seem to be captured well enough even without centering, but this depends on the dataset.

#### Patch Aggregate
The Patch Aggregate setting only affects Multi Patch processing.
- `Mean` works well but could dilute some details that only appear in one patch.
- `Max` preserves strong signals from each patch, but might be noisy.

When changing the processing strategy, new image embeddings are created and cached to a different folder.


# Model Loading and VRAM Management
Inference runs in a subprocess so a hard crash doesn't take the GUI with it. Quitting the inference subprocess frees all VRAM.

When switching between models of the same type, the subprocess will restart to free VRAM for the new model.<br>
Loading a second LLM or a second tagging model will restart the subprocess, so you cannot load two of them at the same time on the same host. But when loading a model of a different type, it keeps the other models loaded.

The exception are masking and upscale models: You can load multiple masking models and use them in the same macro, or load multiple upscale models for different scaling levels.

- **Possible**:
  - LLM + tagging model + embedding model + VAE + multiple masking models + multiple upscale models
- **Forces restart** and unloads all models:
  - LLM → LLM
  - PixAI Tagger → WD
  - Flux VAE → SDXL VAE
  - siglip2-so400 → siglip2-giant-opt

If loading a model fails, press `Ctrl+R` to clear VRAM and try again.<br>
The Main Window's menu has an option `Terminate Inference` which will immediately abort any loading or running tasks and kill the subprocess.


# Host Setup for Remote Inference
qapyq supports running inference on remote machines over SSH. For this, you need to:
1. Setup the SSH server on the remote machine.
2. Setup the SSH client on your local machine.
   - On Windows, PuTTY can be used as the SSH client.
3. Install qapyq on the remote machine using the setup script.
4. Upload your models to the remote machine.
   - Models need to be placed into the same folder structure as locally.
   - The paths are translated using the "Model Base Path" setting in the Hosts Window.
5. Add the remote machine as a host in qapyq's Hosts Window (opens with Ctrl+H).
   - See below for example commands.

Communication between the qapyq GUI and the remote host works exclusively through pipes over the secure SSH connection.

When starting a task, images are uploaded and the remote host caches them only in memory until they are processed. The number of images which are uploaded in advance and kept in the cache can be configured with the "Queue Size" option in the Hosts Window. A size of 2-3 seems best for Gigabit LAN connections.

Multiple hosts can be used in the same task, which scales well and speeds up the task considerably. Images are queued to all hosts that are selected in the Hosts Window.<br/>
Alternatively, you can activate a single host before starting a task, which keeps other hosts available for other tasks or another model of the same type.

Speedup can also be achieved by increasing the "Process Count" setting and spawning multiple processes on one machine for the same GPU, if the VRAM allows for it.

When updating qapyq, remember to also update it on remote hosts to ensure the backends and protocol are compatible with the UI.

## Commands
Below are a few example commands which you can enter in the Hosts Window.<br/>
Replace the path to the `run-host.sh` or `run-host.bat` script with the actual path on the remote host.

For Linux clients:
- `ssh hostname "/srv/qapyq/run-host.sh"`
  - Use this if you made a profile for `hostname` in your `~/.ssh/config`.
- `ssh -i "/path/to/private.key" -l [remote-username] -p [port] [ip-address] "/srv/qapyq/run-host.sh"`
  - For Linux remote hosts.
- `ssh -i "/path/to/private.key" -l [remote-username] -p [port] [ip-address] "C:\qapyq\run-host.bat"`
  - For Windows remote hosts.

For Windows clients when using PuTTY, create a profile in PuTTY and then use `plink.exe`:
- `"C:\Program Files\PuTTY\plink.exe" profile "/srv/qapyq/run-host.sh"`
  - For Linux remote hosts.
- `"C:\Program Files\PuTTY\plink.exe" profile "C:\qapyq\run-host.bat"`
  - For Windows remote hosts.

qapyq won't ask for passwords for logins or keys. The command must run without expecting input, otherwise the connection will fail.
Use `ssh-add "/path/to/private.key"` or PuTTY's `pageant` to decrypt and store the key beforehand. You could also add the password to the command, but it would be saved as plaintext in `qapyq_config.json`.

The `run-host` scripts take the device number as an optional argument. For a machine with multiple GPUs, you can add multiple hosts with different device numbers. The first GPU is usually 0.

Local processes for a different GPU can be started with the following commands (replace "1" with the actual device number):
- `sh -c "/path/to/qapyq/run-host.sh 1"`
  - On Linux
- `cmd.exe /c "C:\path\to\qapyq\run-host.bat 1"`
  - On Windows

## Per-Host Model Settings
If your local or remote hosts have a different amount of VRAM, you may have to use different settings per host for loading the models (number of layers, quantization).

This works for caption and LLM presets: To create an overriding preset for a host, open the Model Settings Window, duplicate the original preset and add ` [hostname]` at the end of the preset name (replace hostname with the exact name from the Hosts Window, case-sensitive). Spaces between the preset name and the `[` are optional.

When starting a task, select the original preset without hostnames. The overriding preset with `[hostname]` is then used for the denoted host, or if no per-host preset exists, the selected original preset is used.<br/>
The console will show "Using preset ..." when it found the overriding preset.

The sample settings are the same across all hosts and model paths are still translated, which allows to test the presets locally.

It might also be possible to set a different model for a host, for example one with more or less parameters, but I haven't tested this. It would of course produce different captions for the images that were processed on this host.