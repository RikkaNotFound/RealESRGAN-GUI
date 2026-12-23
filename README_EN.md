# RealESRGAN GUI

English | [简体中文](README.md)

A Windows GUI for [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) (ncnn-vulkan). It supports single-image upscaling, frame-by-frame GIF / animated WebP upscaling, and batch processing of whole folders.

## Features

- Single image, GIF, animated WebP and folder batch upscaling
- Models: `realesrgan-x4plus`, `realesrgan-x4plus-anime`, `realesr-animevideov3-x2 / x3 / x4`, and "No upscaling (format conversion only)"
- Output formats: original format / PNG / JPG / WEBP / GIF
- Pause / resume
- Drag files or folders straight into the window
- Optional GPU, TTA mode and tile size
- Appearance: follow system / light / dark
- UI languages: 简体中文 / English
- Optionally open the output folder when done

## Download

Get `RealESRGAN-GUI-windows-v1.0.0.zip` from [Releases](https://github.com/RikkaNotFound/RealESRGAN-GUI/releases):

1. Extract it to any folder
2. Double-click `RealESRGAN-GUI.exe`

The archive includes the inference engine (`realesrgan-ncnn-vulkan.exe`) and the 5 official models — **no Python installation is needed**.
A Vulkan-capable GPU is required (NVIDIA / AMD / Intel).

You can also download the [model pack](https://github.com/RikkaNotFound/RealESRGAN-GUI/releases/tag/models) separately.

## Usage

1. Choose an input file (or folder) — or simply drag it into the window
2. (Optional) Choose an output folder — if omitted, see "Default output path" below
3. Choose a model and an output format
4. Click "Start"

`No upscaling (format conversion only)`: does not call the inference engine; formats are converted with Pillow only.

### Default output path

When no output folder is selected:

- **Single image / animation**: written next to the input file; the file name is prefixed with the model name, e.g. `realesrgan-x4plus-x<original name>.png`
- **Folder batch**: a subfolder is created next to the input folder (e.g. `realesrgan-x4plus-x<original folder name>\`) and the results go inside it

When an output folder is selected: single images are written directly into it; batch output still goes into the subfolder described above.

## Models

| Model | Scale | Best for |
|---|---|---|
| `realesrgan-x4plus` | 4× | Photos and general images |
| `realesrgan-x4plus-anime` | 4× | Anime illustrations (smaller file size) |
| `realesr-animevideov3-x2` | 2× | Anime videos, animation frames |
| `realesr-animevideov3-x3` | 3× | Same as above |
| `realesr-animevideov3-x4` | 4× | Same as above |

Custom models: put the matching `.param` + `.bin` pair into the `models` folder and restart the app — it will appear in the model dropdown.
The scale is detected from the model name (e.g. `-x4`, `4x-`, `_x4`), so keep a scale hint in the name.

## Output formats

| Input | Output | Result |
|---|---|---|
| Still image | PNG / JPG / WEBP | Upscaled still image |
| Still image | GIF | Single-frame GIF |
| Animated GIF / WEBP | GIF / WEBP | Frame-by-frame upscaling, keeping frame duration and loop |
| Animated GIF / WEBP | PNG / JPG | First frame only |

In batch upscaling, "Original format" outputs PNG; in batch with "No upscaling", each file keeps its own extension.

## Settings

| Item | Description |
|---|---|
| GPU | Auto, or pick a specific GPU |
| TTA mode | Quality first; about 2–4× slower. Off by default |
| Tile size | The `-t` parameter; lower it when you run out of VRAM. Auto by default |
| Appearance | Follow system / Light / Dark |
| Language | 简体中文 / English |
| Open output folder on finish | Off by default |

## Run from source

Requires Python 3.10+ (developed on 3.14):

```powershell
pip install customtkinter pillow psutil tkinterdnd2 ctkmessagebox3
python main.py
```

Also place these in the project root:

- `realesrgan-ncnn-vulkan.exe` ([realesrgan-ncnn-vulkan](https://github.com/nihui/realesrgan-ncnn-vulkan))
- the `models\` folder (`*.param` + `*.bin`, e.g. from the [Real-ESRGAN v0.2.5.0 ncnn-vulkan release](https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.2.5.0))

## Credits

- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) — algorithm and models, xinntao (BSD-3-Clause)
- [realesrgan-ncnn-vulkan](https://github.com/nihui/realesrgan-ncnn-vulkan) — ncnn inference engine, nihui
- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) · Pillow · psutil · tkinterdnd2 · ctkmessagebox3

Models and the inference engine are third-party works, owned by their respective authors and subject to their own licenses.
