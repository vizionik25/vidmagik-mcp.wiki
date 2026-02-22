
# Comprehensive documentation for the vidMagik-MCP project.

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites & Dependencies](#prerequisites--dependencies)
- [Installation](#installation)
- [Server Configuration](#server-configuration)
- [Docker Deployment](#docker-deployment)
- [State Management](#state-management)
- [Custom HTTP Routes](#custom-http-routes)
- [Tools Reference](#tools-reference)
  - [Clip Management](#clip-management)
  - [Video IO](#video-io)
  - [Audio IO](#audio-io)
  - [Clip Configuration](#clip-configuration)
  - [Compositing & Transformation](#compositing--transformation)
  - [Video Effects (vfx)](#video-effects-vfx)
  - [Custom Advanced Effects](#custom-advanced-effects)
  - [Audio Effects (afx)](#audio-effects-afx)
  - [Analysis & Utility Tools](#analysis--utility-tools)
- [Prompt Templates](#prompt-templates)
- [Custom Effects Source Reference](#custom-effects-source-reference)
- [Testing](#testing)
- [Project Structure](#project-structure)

---

## Overview

**vidMagik-MCP** is a Model Context Protocol (MCP) server that exposes **70+ tools** for professional-grade video editing, compositing, effects, and audio processing through [MoviePy](https://zulko.github.io/moviepy/). It allows any MCP-compatible AI client (Claude Desktop, Cursor, etc.) to programmatically create, edit, and export video content.

- **Server name**: `vidmagik-mcp`
- **Framework**: [FastMCP](https://github.com/jlowin/fastmcp)
- **Video engine**: MoviePy 2.2+
- **Version**: 0.1.0

---

## Prerequisites & Dependencies

### System Dependencies

| Dependency | Purpose | Required By |
|---|---|---|
| **Python 3.13+** | Runtime | All |
| **FFmpeg** | Video encoding/decoding | MoviePy core |
| **ImageMagick** | Text rendering, font operations | `text_clip`, `credits_clip` |
| **libsm6, libxext6, libgl1** | OpenCV support | Custom effects using `cv2` |

### Python Dependencies (`pyproject.toml`)

| Package | Version | Purpose |
|---|---|---|
| `fastmcp` | ≥ 3.0.0 | MCP server framework |
| `moviepy` | ≥ 2.2.1 | Video editing engine |
| `numexpr` | ≥ 2.14.1 | Safe math expression evaluation (`vfx_head_blur`) |
| `opencv-contrib-python-headless` | ≥ 4.13.0.92 | Face detection, image transforms (custom effects) |
| `pytest` | ≥ 9.0.2 | Testing |

### Dev Dependencies

| Package | Version | Purpose |
|---|---|---|
| `pytest-cov` | ≥ 7.0.0 | Test coverage |

---

## Installation

```bash
git clone https://github.com/vizionik25/vidMagik-mcp.git
cd vidMagik-mcp
uv sync
```

---

## Server Configuration

### Command-Line Arguments

The server is started via `main.py` and accepts the following arguments:

| Argument | Choices | Default | Env Var | Description |
|---|---|---|---|---|
| `--transport` | `stdio`, `sse`, `http` | `http` | — | Transport protocol |
| `--host` | any IP | `0.0.0.0` | `HOST` | Bind address for HTTP/SSE |
| `--port` | any int | `8080` | `PORT` | Bind port for HTTP/SSE |

### Transport Modes

#### stdio (default for MCP clients)
```bash
uv run main.py --transport stdio
```
Used for direct pipe-based communication with MCP clients. No network involved.

#### HTTP (default when no args)
```bash
uv run main.py
uv run main.py --transport http --host 0.0.0.0 --port 8080
```
Starts a Starlette-based HTTP server. If HTTP transport fails, it **automatically falls back to SSE**.
Will be available @ http://localhost:8080/mcp for a local deployment and remote deployment will be at
your base-url/mcp. **NOTE** this path '/mcp' can be customized by passing an "--path='/custom_value'"
within the main() function's code-block in the main.py is located at very bottom of the file

#### SSE (Server-Sent Events)
```bash
uv run main.py --transport sse --host 0.0.0.0 --port 8080
```

### MCP Client Configuration

#### stdio (local)
```json
{
  "mcpServers": {
    "vidMagik-mcp": {
      "command": "uv",
      "args": ["run", "main.py"],
      "cwd": "/path/to/vidMagik-mcp"
    }
  }
}
```

#### Docker (Recommended)
```json
{
  "mcpServers": {
    "moviepy": {
      "command": "docker",
      "args": ["compose", "run", "--rm", "-i", "mcp-moviepy"],
      "cwd": "/path/to/mcp-moviepy"
    }
  }
}
```

### Global Constants

| Constant | Value | Description |
|---|---|---|
| `MAX_CLIPS` | `100` | Maximum clips held in memory simultaneously |

---

## Docker Deployment

### Dockerfile

- **Base image**: `python:3.12-slim`
- **System packages installed**: `ffmpeg`, `imagemagick`, `libsm6`, `libxext6`, `libgl1`
- **ImageMagick policy**: Automatically patched to allow `read|write` for font operations
- **Package manager**: `uv` (copied from `ghcr.io/astral-sh/uv:latest`)
- **Bytecode compilation**: Enabled (`UV_COMPILE_BYTECODE=1`)
- **Working directory**: `/app`
- **Entrypoint**: `uv run main.py`

### docker-compose.yml

```yaml
services:
  vidmagik-mcp:
    build: .
    stdin_open: true
    volumes:
      - ./media:/app/media
    environment:
      - PYTHONUNBUFFERED=1
```

- **`stdin_open: true`** — Required for stdio transport
- **Volume mount** — `./media` on host maps to `/app/media` in container
- **`PYTHONUNBUFFERED=1`** — Ensures real-time output

### Quick Start

```bash
mkdir -p media
docker compose up --build
```

### Manual Build & Run

```bash
docker build -t mcp-moviepy .
docker run -i -v $(pwd)/media:/app/media mcp-moviepy
```

---

## State Management

All clips are stored in an in-memory dictionary (`CLIPS`), keyed by UUID strings.

- **Clip IDs** — Every tool that creates or modifies a clip returns a new `clip_id` (UUID v4 string)
- **Chaining** — Pass returned `clip_id` values to subsequent tools
- **Immutable pattern** — Most operations create a **new** clip and register it; the original clip remains unchanged
- **Limit** — Maximum of 100 clips. Exceeding this raises `RuntimeError`
- **Cleanup** — Use `delete_clip` to free memory; clips are `.close()`d before removal

---

## Custom HTTP Routes

### `POST /upload`

Accepts raw file uploads via `multipart/form-data`, bypassing base64 encoding limitations.

**Request:**
```bash
curl -X POST http://localhost:8080/upload -F "file=@/path/to/video.mp4"
```

**Form field**: `file` (required)

**Response (200):**
```json
{
  "filename": "/absolute/path/to/saved/file.mp4",
  "size": 1234567
}
```

**Error responses:**
- `400` — No `file` field in form data
- `400` — No filename provided

The returned `filename` can be used directly with `video_file_clip`, `image_clip`, `audio_file_clip`, etc.

---

## Tools Reference

### Clip Management

#### `validate_path`
Basic path validation to prevent traversal outside the project directory or `/tmp`.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `filename` | `str` | ✅ | — | Path to validate |

**Returns:** The validated filename string.

---

#### `register_clip`
Registers a clip in the global state and returns its ID.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip` | any clip | ✅ | — | MoviePy clip object |

**Returns:** `str` — UUID clip ID.  
**Raises:** `RuntimeError` if `MAX_CLIPS` (100) is exceeded.

---

#### `get_clip`
Retrieves a clip by ID.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | UUID of the clip |

**Returns:** The MoviePy clip object.  
**Raises:** `ValueError` if clip not found.

---

#### `list_clips`
Lists all currently loaded clips and their types.

**Parameters:** None.  
**Returns:** `dict` — `{clip_id: type_string}` for all clips in memory.

---

#### `delete_clip`
Removes a clip from memory and closes it.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | UUID of the clip |

**Returns:** Status message string.

---

### Video IO

#### `video_file_clip`
Load a video file.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `filename` | `str` | ✅ | — | Path to video file |
| `audio` | `bool` | ❌ | `true` | Whether to load audio |
| `fps_source` | `str` | ❌ | `"fps"` | FPS source metadata key |
| `target_resolution` | `list[int]` | ❌ | `null` | Target `[height, width]` for downscaling |

**Returns:** `str` — clip ID.  
**Raises:** `FileNotFoundError`.

---

#### `image_clip`
Load an image file.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `filename` | `str` | ✅ | — | Path to image file |
| `duration` | `float` | ❌ | `null` | Duration in seconds |
| `transparent` | `bool` | ❌ | `true` | Whether to load with transparency |

**Returns:** `str` — clip ID.  
**Raises:** `FileNotFoundError`, `ValueError` if duration ≤ 0.

---

#### `image_sequence_clip`
Create a clip from a sequence of images or a folder path.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `sequence` | `list[str]` | ✅ | — | List of image paths, or single-element list with a directory path |
| `fps` | `float` | ❌ | `null` | Frames per second |
| `durations` | `list[float]` | ❌ | `null` | Duration per image |
| `with_mask` | `bool` | ❌ | `true` | Include mask/alpha |

**Returns:** `str` — clip ID.  
**Raises:** `ValueError` if sequence is empty.

---

#### `text_clip`
Create a text clip. **Requires ImageMagick.**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `text` | `str` | ✅ | — | Text content |
| `font` | `str` | ❌ | `null` | Font name or path |
| `font_size` | `int` | ❌ | `null` | Font size in pixels |
| `color` | `str` | ❌ | `"black"` | Text color |
| `bg_color` | `str` | ❌ | `null` | Background color |
| `size` | `list[int]` | ❌ | `null` | `[width, height]` |
| `method` | `str` | ❌ | `"label"` | Rendering method: `"label"` or `"caption"` |
| `duration` | `float` | ❌ | `null` | Duration in seconds |

**Returns:** `str` — clip ID.  
**Raises:** `ValueError` if duration ≤ 0. `RuntimeError` if ImageMagick is missing.

---

#### `color_clip`
Create a solid color clip.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `size` | `list[int]` | ✅ | — | `[width, height]` (both must be > 0) |
| `color` | `list[int]` | ✅ | — | `[R, G, B]` values (0–255) |
| `duration` | `float` | ❌ | `null` | Duration in seconds |

**Returns:** `str` — clip ID.

---

#### `credits_clip`
Create a scrolling credits clip from a text file. **Requires ImageMagick.**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `creditfile` | `str` | ✅ | — | Path to credits text file |
| `width` | `int` | ✅ | — | Width in pixels (must be > 0) |
| `color` | `str` | ❌ | `"white"` | Text color |
| `stroke_color` | `str` | ❌ | `"black"` | Stroke color |
| `stroke_width` | `int` | ❌ | `2` | Stroke width |
| `font` | `str` | ❌ | `"Amiri-Bold"` | Font name |
| `font_size` | `int` | ❌ | `60` | Font size |

**Returns:** `str` — clip ID.

---

#### `subtitles_clip`
Create a subtitles clip from a `.srt` file. **Requires ImageMagick.**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `filename` | `str` | ✅ | — | Path to `.srt` subtitle file |
| `encoding` | `str` | ❌ | `"utf-8"` | File encoding |
| `font` | `str` | ❌ | `"Arial"` | Font name |
| `font_size` | `int` | ❌ | `24` | Font size |
| `color` | `str` | ❌ | `"white"` | Text color |

**Returns:** `str` — clip ID.

---

#### `write_videofile`
Write a video clip to a file.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip to write |
| `filename` | `str` | ✅ | — | Output file path |
| `fps` | `float` | ❌ | `null` | Output FPS |
| `codec` | `str` | ❌ | `"libx264"` | Video codec |
| `audio_codec` | `str` | ❌ | `"aac"` | Audio codec |
| `bitrate` | `str` | ❌ | `null` | Bitrate (e.g. `"5000k"`) |
| `preset` | `str` | ❌ | `"medium"` | FFmpeg preset: `ultrafast`, `superfast`, `veryfast`, `faster`, `fast`, `medium`, `slow`, `slower`, `veryslow` |
| `threads` | `int` | ❌ | `null` | Number of threads |
| `ffmpeg_params` | `list[str]` | ❌ | `null` | Additional FFmpeg parameters |

**Returns:** Success message string.

---

#### `write_gif`
Write a video clip to a GIF file.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip to write |
| `filename` | `str` | ✅ | — | Output `.gif` path |
| `fps` | `float` | ❌ | `null` | Output FPS |
| `loop` | `int` | ❌ | `0` | Loop count (`0` = infinite) |

**Returns:** Success message string.

---

#### `tools_ffmpeg_extract_subclip`
Fast extraction of a subclip using FFmpeg (no decoding — lossless).

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `filename` | `str` | ✅ | — | Source video file |
| `start_time` | `float` | ✅ | — | Start time in seconds |
| `end_time` | `float` | ✅ | — | End time in seconds |
| `targetname` | `str` | ❌ | `null` | Output file path |

**Returns:** Success message string.  
**Raises:** `ValueError` if `start_time >= end_time`.

---

### Audio IO

#### `audio_file_clip`
Load an audio file.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `filename` | `str` | ✅ | — | Path to audio file |
| `buffersize` | `int` | ❌ | `200000` | Read buffer size |

**Returns:** `str` — clip ID.

---

#### `write_audiofile`
Write an audio clip to a file.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Audio clip to write |
| `filename` | `str` | ✅ | — | Output file path |
| `fps` | `int` | ❌ | `44100` | Sample rate |
| `nbytes` | `int` | ❌ | `2` | Sample width in bytes |
| `codec` | `str` | ❌ | `"libvorbis"` | Audio codec |
| `bitrate` | `str` | ❌ | `null` | Bitrate |

**Returns:** Success message string.

---

### Clip Configuration

#### `set_position`
Set clip position for compositing.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip to position |
| `x` | `int` | ❌ | `null` | X pixel position |
| `y` | `int` | ❌ | `null` | Y pixel position |
| `pos_str` | `str` | ❌ | `null` | Named position: `"center"`, `"left"`, `"right"`, `"top"`, `"bottom"` |
| `relative` | `bool` | ❌ | `false` | Whether coordinates are relative (0.0–1.0) |

**Logic:** If `pos_str` is provided, it takes precedence. If only `x`, position is `(x, "center")`. If only `y`, position is `("center", y)`. Both `x` and `y` set exact pixel coordinates.  
**Returns:** `str` — new clip ID.  
**Raises:** `ValueError` if no positioning argument provided.

---

#### `set_audio`
Set the audio of a video clip.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Video clip |
| `audio_clip_id` | `str` | ✅ | — | Audio clip to attach |

**Returns:** `str` — new clip ID.

---

#### `set_mask`
Set the mask of a clip.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip to mask |
| `mask_clip_id` | `str` | ✅ | — | Mask clip |

**Returns:** `str` — new clip ID.

---

#### `set_start`
Set clip start time (for compositing timeline).

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip |
| `t` | `float` | ✅ | — | Start time in seconds |

**Returns:** `str` — new clip ID.

---

#### `set_end`
Set clip end time.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip |
| `t` | `float` | ✅ | — | End time in seconds |

**Returns:** `str` — new clip ID.

---

#### `set_duration`
Set clip duration.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip |
| `t` | `float` | ✅ | — | Duration in seconds |

**Returns:** `str` — new clip ID.

---

### Compositing & Transformation

#### `subclip`
Cut/trim a clip to a time range.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Source clip |
| `start_time` | `float` | ❌ | `0` | Start time |
| `end_time` | `float` | ❌ | `null` | End time (null = end of clip) |

**Returns:** `str` — new clip ID.  
**Raises:** `ValueError` if `start_time >= end_time`.

---

#### `composite_video_clips`
Compose multiple clips as layers (overlay).

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_ids` | `list[str]` | ✅ | — | List of clip IDs (bottom to top) |
| `size` | `list[int]` | ❌ | `null` | `[width, height]` of output |
| `bg_color` | `list[int]` | ❌ | `null` | `[R,G,B]` background |
| `use_bgclip` | `bool` | ❌ | `false` | Use first clip as background reference |

**Returns:** `str` — new clip ID.

---

#### `concatenate_video_clips`
Concatenate clips sequentially.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_ids` | `list[str]` | ✅ | — | List of clip IDs |
| `method` | `str` | ❌ | `"chain"` | `"chain"` or `"compose"` |
| `transition` | `str` | ❌ | `null` | Transition effect |

**Returns:** `str` — new clip ID.

---

#### `tools_clips_array`
Arrange clips in a grid (array layout).

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_ids_rows` | `list[list[str]]` | ✅ | — | 2D array of clip IDs per row |
| `bg_color` | `list[int]` | ❌ | `null` | `[R,G,B]` background |

**Returns:** `str` — new clip ID.

---

#### `composite_audio_clips`
Compose multiple audio clips (overlay/mix).

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_ids` | `list[str]` | ✅ | — | Audio clip IDs |

**Returns:** `str` — new clip ID.

---

#### `concatenate_audio_clips`
Concatenate audio clips sequentially.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_ids` | `list[str]` | ✅ | — | Audio clip IDs |

**Returns:** `str` — new clip ID.

---

### Video Effects (vfx)

All video effects accept a `clip_id` as the first parameter, apply the effect, register the new clip, and return a new `clip_id`.

#### `vfx_accel_decel`
Accelerate/decelerate a clip's playback with easing.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `new_duration` | `float` | `null` | Target duration |
| `abruptness` | `float` | `1.0` | How abrupt the speed change is |
| `soonness` | `float` | `1.0` | How soon the acceleration starts |

---

#### `vfx_black_white`
Convert clip to black and white (grayscale).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |

---

#### `vfx_blink`
Make clip blink on and off.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `duration_on` | `float` | — | Visible duration (seconds) |
| `duration_off` | `float` | — | Hidden duration (seconds) |

---

#### `vfx_crop`
Crop clip to a region.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `x1` | `int` | `null` | Left edge |
| `y1` | `int` | `null` | Top edge |
| `x2` | `int` | `null` | Right edge |
| `y2` | `int` | `null` | Bottom edge |
| `width` | `int` | `null` | Crop width |
| `height` | `int` | `null` | Crop height |
| `x_center` | `int` | `null` | Horizontal center of crop |
| `y_center` | `int` | `null` | Vertical center of crop |

---

#### `vfx_cross_fade_in`
Cross fade in (opacity transition).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `duration` | `float` | — | Fade duration (seconds) |

---

#### `vfx_cross_fade_out`
Cross fade out.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `duration` | `float` | — | Fade duration (seconds) |

---

#### `vfx_even_size`
Make clip dimensions even (required by some codecs).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |

---

#### `vfx_fade_in`
Fade in from black.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `duration` | `float` | — | Fade duration (seconds) |

---

#### `vfx_fade_out`
Fade out to black.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `duration` | `float` | — | Fade duration (seconds) |

---

#### `vfx_freeze`
Freeze a single frame.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `t` | `float` | `0` | Time of the frame to freeze |
| `freeze_duration` | `float` | `null` | Duration of freeze |
| `total_duration` | `float` | `null` | Total duration of output |
| `padding` | `float` | `0` | Padding around the frozen section |

---

#### `vfx_freeze_region`
Freeze a spatial region of the clip while the rest plays.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `t` | `float` | `0` | Time of the frozen frame |
| `region` | `list[int]` | `null` | `[x1, y1, x2, y2]` region to freeze |
| `outside_region` | `list[int]` | `null` | Region that stays animated |
| `mask_clip_id` | `str` | `null` | Mask clip for region selection |

---

#### `vfx_gamma_correction`
Apply gamma correction.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `gamma` | `float` | — | Gamma value (< 1 brightens, > 1 darkens) |

---

#### `vfx_head_blur`
Blur a moving region (head tracking). Positions are defined by math expressions evaluated with `numexpr`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `fx_code` | `str` | — | X position expression, e.g. `"100 + 50*t"` |
| `fy_code` | `str` | — | Y position expression, e.g. `"200 + 30*t"` |
| `radius` | `float` | — | Blur radius in pixels |
| `intensity` | `float` | `null` | Blur intensity |

The variable `t` represents time in seconds. Expressions are validated before use.

---

#### `vfx_invert_colors`
Invert all colors.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |

---

#### `vfx_loop`
Loop the clip.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `n` | `int` | `null` | Number of loops |
| `duration` | `float` | `null` | Total duration after looping |

---

#### `vfx_lum_contrast`
Adjust luminosity and contrast.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `lum` | `float` | `0` | Luminosity adjustment |
| `contrast` | `float` | `0` | Contrast adjustment |
| `contrast_threshold` | `float` | `127` | Contrast threshold |

---

#### `vfx_make_loopable`
Make a clip seamlessly loopable using a crossfade overlap.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `overlap_duration` | `float` | — | Overlap duration for crossfade |

---

#### `vfx_margin`
Add a colored margin/border.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `margin` | `int` | — | Margin size in pixels |
| `color` | `list[int]` | `[0, 0, 0]` | `[R, G, B]` margin color |

---

#### `vfx_mask_color`
Create a transparency mask based on color distance.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `color` | `list[int]` | `[0, 0, 0]` | Target `[R, G, B]` color |
| `threshold` | `float` | `0` | Distance threshold |
| `stiffness` | `float` | `1` | Mask edge stiffness |

---

#### `vfx_masks_and`
Logical AND of two clip masks.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | First clip |
| `other_clip_id` | `str` | — | Second clip |

---

#### `vfx_masks_or`
Logical OR of two clip masks.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | First clip |
| `other_clip_id` | `str` | — | Second clip |

---

#### `vfx_mirror_x`
Mirror clip horizontally.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |

---

#### `vfx_mirror_y`
Mirror clip vertically.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |

---

#### `vfx_multiply_color`
Multiply all pixel values by a factor.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `factor` | `float` | — | Multiplication factor |

---

#### `vfx_multiply_speed`
Change playback speed by a factor.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `factor` | `float` | — | Speed factor (2.0 = 2× faster, 0.5 = half speed) |

---

#### `vfx_painting`
Apply a painting/artistic effect.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `saturation` | `float` | `1.4` | Color saturation |
| `black` | `float` | `0.006` | Black level threshold |

---

#### `vfx_resize`
Resize a clip.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `width` | `int` | `null` | Target width |
| `height` | `int` | `null` | Target height |
| `scale` | `float` | `null` | Scale factor (e.g. `0.5` for half size) |

**Logic:** Provide `scale`, `width+height`, `width` only, or `height` only.  
**Raises:** `ValueError` if none provided.

---

#### `vfx_rotate`
Rotate clip by an angle.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `angle` | `float` | — | Rotation angle |
| `unit` | `str` | `"deg"` | `"deg"` or `"rad"` |
| `resample` | `str` | `"bicubic"` | Resampling method |
| `expand` | `bool` | `true` | Whether to expand frame to fit rotation |

---

#### `vfx_scroll`
Scroll/pan across a clip.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `w` | `int` | `null` | Viewport width |
| `h` | `int` | `null` | Viewport height |
| `x_speed` | `float` | `0` | Horizontal scroll speed (pixels/sec) |
| `y_speed` | `float` | `0` | Vertical scroll speed (pixels/sec) |
| `x_start` | `float` | `0` | Initial X offset |
| `y_start` | `float` | `0` | Initial Y offset |

---

#### `vfx_slide_in`
Slide clip in from a side.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `duration` | `float` | — | Slide duration |
| `side` | `str` | — | `"left"`, `"right"`, `"top"`, `"bottom"` |

---

#### `vfx_slide_out`
Slide clip out to a side.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `duration` | `float` | — | Slide duration |
| `side` | `str` | — | `"left"`, `"right"`, `"top"`, `"bottom"` |

---

#### `vfx_supersample`
Anti-aliasing via supersampling (average multiple frames).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `d` | `float` | — | Duration window to sample |
| `nframes` | `int` | — | Number of frames to average |

---

#### `vfx_time_mirror`
Reverse the clip (play backwards).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |

---

#### `vfx_time_symmetrize`
Play clip forward then backward (boomerang effect).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |

---

### Custom Advanced Effects

These are custom-built effects in the `custom_fx/` directory, extending MoviePy's `Effect` base class.

#### `vfx_chroma_key`
Green screen removal with smooth edge transitions. Uses Euclidean distance in RGB space.

**Source:** `custom_fx/chroma_key.py` — Class: `ChromaKey`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `color` | `list[int]` | `[0, 255, 0]` | Target `[R,G,B]` color to remove |
| `threshold` | `float` | `50` | Distance below which pixels are fully transparent |
| `softness` | `float` | `20` | Transition range from transparent to opaque |

**How it works:** Calculates Euclidean distance from each pixel to the target color. Pixels within `threshold` distance become transparent; pixels between `threshold` and `threshold+softness` smoothly transition.

---

#### `vfx_rgb_sync`
Chromatic aberration / glitch effect with spatial and temporal channel offsets.

**Source:** `custom_fx/rgb_sync.py` — Class: `RGBSync`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `r_offset` | `list[int]` | `[0, 0]` | `[x, y]` pixel offset for Red channel |
| `g_offset` | `list[int]` | `[0, 0]` | `[x, y]` pixel offset for Green channel |
| `b_offset` | `list[int]` | `[0, 0]` | `[x, y]` pixel offset for Blue channel |
| `r_time_offset` | `float` | `0.0` | Time offset (seconds) for Red channel |
| `g_time_offset` | `float` | `0.0` | Time offset (seconds) for Green channel |
| `b_time_offset` | `float` | `0.0` | Time offset (seconds) for Blue channel |

**How it works:** Splits RGB channels, applies `np.roll` for spatial offsets and time-shifts for temporal offsets, then recombines.

---

#### `vfx_kaleidoscope`
Radial symmetry effect using polar coordinate remapping.

**Source:** `custom_fx/kaleidoscope.py` — Class: `Kaleidoscope`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `n_slices` | `int` | `6` | Number of radial slices (even numbers recommended) |
| `x` | `int` | `null` | Horizontal center (default: clip center) |
| `y` | `int` | `null` | Vertical center (default: clip center) |

**How it works:** Converts to polar coordinates, maps theta into slice-sized segments, mirrors every other slice, then samples from the source wedge.

---

#### `vfx_matrix`
Classic "Matrix" digital rain overlay with scrolling characters.

**Source:** `custom_fx/matrix.py` — Class: `Matrix`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `speed` | `float` | `150` | Fall speed in pixels/second |
| `density` | `float` | `0.2` | Column activity probability (0.0–1.0) |
| `chars` | `str` | `"0123456789ABCDEF"` | Character set for rain |
| `color` | `str` | `"green"` | Rain color: `"red"`, `"green"`, `"blue"`, `"white"` |
| `font_size` | `int` | `16` | Character size in pixels |

**How it works:** Pre-renders a character atlas using PIL. Each frame, calculates column drop positions with varying speeds, creates a brightness grid with bright leading edges and fading trails, blits characters from the atlas, applies additive blending over a slightly dimmed background. Uses a fixed `np.random.seed(42)` for reproducible column patterns. Characters change every ~83ms to simulate shifting data.

---

#### `vfx_auto_framing`
Face/subject detection and smart cropping for vertical video conversion.

**Source:** `custom_fx/auto_framing.py` — Class: `AutoFraming`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `target_aspect_ratio` | `float` | `0.5625` (9/16) | Output aspect ratio (width/height) |
| `smoothing` | `float` | `0.9` | Camera smoothing factor (0.0–1.0, higher = smoother) |

**Additional internal parameter** (not exposed via MCP tool):
- `focus_func` (`callable`, optional) — Custom function `(frame, t) -> (x, y)` for manual focus point override.

**How it works:** Uses OpenCV Haar Cascades (`haarcascade_frontalface_default.xml`) for face detection. Selects the largest detected face. Applies Exponential Moving Average smoothing to prevent jumpy camera movements. Crops frame centered on the smoothed focus point, clamped to stay within frame bounds.

---

#### `vfx_clone_grid`
Creates a grid of miniature clones of the original clip.

**Source:** `custom_fx/clone_grid.py` — Class: `CloneGrid`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `n_clones` | `int` | `4` | Number of clones (powers of 2 recommended: 2, 4, 8, 16, 32, 64) |

**How it works:** Calculates optimal rows/columns from the clone count using log2-based grid sizing. Resizes the frame to fit `(w/cols, h/rows)`, then tiles with `np.tile`. Final output maintains original dimensions.

---

#### `vfx_rotating_cube`
3D rotating cube with video mapped to all six faces.

**Source:** `custom_fx/rotating_cube.py` — Class: `RotatingCube`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `speed` | `float` | `45` | Rotation speed (degrees/sec). Maps to `speed_x` internally |
| `direction` | `str` | `"horizontal"` | Rotation direction. Maps to `speed_y` internally |
| `zoom` | `float` | `1.0` | Perspective zoom factor |

**Full internal parameters** (accessible via `KaleidoscopeCube` or direct class instantiation):
- `speed_x` (float, default: `45`) — X-axis rotation speed (deg/sec)
- `speed_y` (float, default: `30`) — Y-axis rotation speed (deg/sec)
- `zoom` (float, default: `1.0`) — Perspective zoom
- `mirror` (bool, default: `True`) — Auto quad-mirror before mapping
- `motion_radius` (float, default: `0.1`) — Circular motion path radius (fraction of screen)
- `motion_speed` (float, default: `20`) — Motion path speed (deg/sec)

**How it works:** Defines 6 cube faces in 3D space. Applies combined X/Y rotation matrices. Performs backface culling (skips faces pointing away). Projects 3D points to 2D using perspective division. Warps video onto visible faces using `cv2.getPerspectiveTransform` and `cv2.warpPerspective`. Renders faces back-to-front (painter's algorithm).

---

#### `vfx_quad_mirror`
Four-way mirror symmetry effect.

**Source:** `custom_fx/quad_mirror.py` — Class: `QuadMirror`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `x` | `int` | `null` | Horizontal mirror axis (default: clip center) |
| `y` | `int` | `null` | Vertical mirror axis (default: clip center) |

**How it works:** Mirrors the top-left quadrant to all four quadrants using NumPy index remapping.

---

#### `vfx_kaleidoscope_cube`
Chained combination of Kaleidoscope + RotatingCube effects.

**Source:** `custom_fx/kaleidoscope_cube.py` — Class: `KaleidoscopeCube`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `kaleidoscope_params` | `dict` | `null` | Parameters for Kaleidoscope (`n_slices`, `x`, `y`) |
| `cube_params` | `dict` | `null` | Parameters for RotatingCube (`speed_x`, `speed_y`, `zoom`, `mirror`, `motion_radius`, `motion_speed`) |

**Example `kaleidoscope_params`:** `{"n_slices": 12, "x": 100, "y": 100}`  
**Example `cube_params`:** `{"speed_x": 90, "speed_y": 30, "zoom": 1.5}`

**How it works:** Applies Kaleidoscope first, then RotatingCube to the result.

---

### Audio Effects (afx)

All audio effects accept a `clip_id` and return a new `clip_id`.

#### `afx_audio_delay`
Apply echo/delay effect.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `offset` | `float` | `0.2` | Delay time (seconds) |
| `n_repeats` | `int` | `8` | Number of echo repeats |
| `decay` | `float` | `1` | Volume decay per repeat |

---

#### `afx_audio_fade_in`
Fade audio in from silence.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `duration` | `float` | — | Fade duration (seconds) |

---

#### `afx_audio_fade_out`
Fade audio out to silence.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `duration` | `float` | — | Fade duration (seconds) |

---

#### `afx_audio_loop`
Loop audio.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `n_loops` | `int` | `null` | Number of loops |
| `duration` | `float` | `null` | Total duration |

---

#### `afx_audio_normalize`
Normalize audio volume to maximum level.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |

---

#### `afx_multiply_stereo_volume`
Adjust left/right channel volumes independently.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `left` | `float` | `1` | Left channel multiplier |
| `right` | `float` | `1` | Right channel multiplier |

---

#### `afx_multiply_volume`
Multiply overall volume.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `factor` | `float` | — | Volume multiplier (0.5 = half, 2.0 = double) |

---

### Analysis & Utility Tools

#### `tools_detect_scenes`
Detect scene cuts in a clip based on luminosity changes.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `luminosity_threshold` | `int` | `10` | Sensitivity threshold |

**Returns:** `list` of `[start, end]` timestamp pairs.

---

#### `tools_find_video_period`
Find the period of repetitive motion in a video.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Source clip |
| `start_time` | `float` | `0.0` | Start time for analysis |

**Returns:** `float` — period in seconds.

---

#### `tools_find_audio_period`
Find the period of the audio signal (tempo detection).

| Parameter | Type | Default | Description |
|---|---|---|---|
| `clip_id` | `str` | — | Audio/video clip |

**Returns:** `float` — period in seconds.

---

#### `tools_drawing_color_gradient`
Create a color gradient image clip.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `size` | `list[int]` | — | `[width, height]` |
| `p1` | `list[int]` | — | `[x, y]` gradient start point |
| `p2` | `list[int]` | — | `[x, y]` gradient end point |
| `col1` | `list[int]` | — | `[R, G, B]` start color |
| `col2` | `list[int]` | — | `[R, G, B]` end color |
| `shape` | `str` | `"linear"` | Gradient shape (e.g. `"linear"`, `"radial"`) |
| `offset` | `float` | `0` | Gradient offset |

**Returns:** `str` — clip ID of the gradient image.

---

#### `tools_drawing_color_split`
Create a color split image clip.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `size` | `list[int]` | — | `[width, height]` |
| `x` | `int` | — | Split X coordinate |
| `y` | `int` | — | Split Y coordinate |
| `p1` | `list[int]` | — | `[x, y]` direction point 1 |
| `p2` | `list[int]` | — | `[x, y]` direction point 2 |
| `col1` | `list[int]` | — | `[R, G, B]` color 1 |
| `col2` | `list[int]` | — | `[R, G, B]` color 2 |
| `grad_width` | `int` | `0` | Gradient transition width |

**Returns:** `str` — clip ID.

---

#### `tools_file_to_subtitles`
Parse a subtitle file into structured data.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `filename` | `str` | — | Path to `.srt` file |
| `encoding` | `str` | `"utf-8"` | File encoding |

**Returns:** `list` of `[start, end, text]` entries.

---

#### `tools_check_installation`
Verify MoviePy and all dependencies are properly installed.

**Parameters:** None.  
**Returns:** Status message string.

---

## Prompt Templates

Prompts are pre-built instruction templates that guide the LLM through complex workflows. They are registered via `@mcp.prompt` and can be invoked by MCP clients.

### `demonstrate_kaleidoscope`

Creates a mesmerizing kaleidoscope animation. Suggested for clips with vibrant colors or geometric patterns.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip to apply to |

**Generated prompt text:**
> Apply the kaleidoscope effect to clip {clip_id} with 8 slices and keep it centered. This will create a complex radial symmetry perfect for psychedelic or abstract visuals.

---

### `glitch_effect_preset`

Applies a high-energy RGB split glitch effect. Best for action sequences or music videos.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip to apply to |

**Generated prompt text:**
> Apply the RGB sync effect to clip {clip_id} with the following offsets: Red channel offset by (10, 0), Blue channel offset by (-10, 0), and Green channel delayed by 0.05 seconds. This creates a classic chromatic aberration glitch look.

---

### `matrix_intro_preset`

Overlays a classic "Matrix" digital rain effect. Ideal for tech-themed intros or hacker aesthetic videos.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip to apply to |

**Generated prompt text:**
> Apply the Matrix digital rain effect to clip {clip_id} with speed=200, density=0.3, and character size of 20 pixels. The green code rain will overlay on your video, giving it that iconic cyberpunk feel.

---

### `auto_framing_for_tiktok`

Optimizes horizontal video for vertical platforms (TikTok/Reels). Uses face detection for centered framing.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip to apply to |

**Generated prompt text:**
> Apply the auto-framing effect to clip {clip_id} with a target aspect ratio of 0.5625 (9:16). The effect will automatically detect faces and smoothly track them, making your horizontal footage look perfect on mobile.

---

### `rotating_cube_transition`

Wraps the video onto a rotating 3D cube. A dynamic way to present content or transition between scenes.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip to apply to |

**Generated prompt text:**
> Apply the rotating cube effect to clip {clip_id} with a speed of 60 degrees per second in a horizontal direction. This will make your video appear as if it's painted on the sides of a spinning 3D cube.

---

### `slideshow_wizard`

Generates a professional slideshow from images with random transitions and text overlays. Uses Pydantic `Field` descriptors for parameter validation.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `images` | `list[str]` | ✅ | — | List of paths to image files |
| `duration_per_image` | `int` | ❌ | `5` | Duration per image (1–15s) |
| `transition_duration` | `float` | ❌ | `1.0` | Transition duration (0.5–2s) |
| `text_content` | `str` | ❌ | `""` | Text to overlay on each image |
| `font_file` | `str` | ❌ | `null` | Path to a `.ttf` font file |
| `font_size` | `int` | ❌ | `50` | Font size |
| `font_color` | `str` | ❌ | `"#FFFFFF"` | Hex color for text |
| `is_bold` | `bool` | ❌ | `false` | Bold text |
| `is_italic` | `bool` | ❌ | `false` | Italic text |
| `text_position` | `str` | ❌ | `"center"` | `"top"`, `"bottom"`, `"center"`, or `"[x,y]"` |
| `bg_color` | `str` | ❌ | `null` | Hex color for text background box |
| `bg_padding` | `int` | ❌ | `10` | Padding for text background (px) |
| `resolution` | `list[int]` | ❌ | `[1920, 1080]` | Output `[width, height]` |
| `fps` | `int` | ❌ | `30` | Output frame rate |

**Generated prompt text:**
> Create a {width}x{height} slideshow at {fps} fps using {N} images. Each image should display for {duration} seconds. Apply a random transition (fade, slide, or zoom) of {transition_duration}s between each clip. Overlay the following text: '{text}' using font '{font}' at size {size} with color {color} (Bold: {bool}, Italic: {bool}) at position '{pos}'. Text box background: {bg_color} with {padding}px padding.

---

### `title_card_generator`

Creates a title card with text on a solid color background. Perfect for introductions or chapter headers.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `text` | `str` | ✅ | — | Text to display |
| `bg_color` | `str` | ❌ | `"#000000"` | Hex background color |
| `font_file` | `str` | ❌ | `null` | Path to `.ttf` font |
| `font_size` | `int` | ❌ | `70` | Font size |
| `font_color` | `str` | ❌ | `"#FFFFFF"` | Hex text color |
| `duration` | `float` | ❌ | `3.0` | Duration (seconds) |
| `resolution` | `list[int]` | ❌ | `[1920, 1080]` | Output `[width, height]` |

**Generated prompt text:**
> Create a {width}x{height} title card with background color {bg_color}. Display the text '{text}' for {duration} seconds using font '{font}' at size {size} with color {color}. Center the text on the screen.

---

### `demonstrate_kaleidoscope_cube`

Demonstrates the combined KaleidoscopeCube effect.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clip_id` | `str` | ✅ | — | Clip to apply to |
| `kaleidoscope_slices` | `int` | ❌ | `12` | Kaleidoscope slices |
| `cube_speed` | `float` | ❌ | `90` | Cube rotation speed (deg/sec) |
| `cube_direction` | `str` | ❌ | `"horizontal"` | `"horizontal"` or `"vertical"` |

**Generated prompt text:**
> Apply the KaleidoscopeCube effect to clip {clip_id} with {slices} kaleidoscope slices, a cube rotation speed of {speed} deg/s in the {direction} direction. Then, save the resulting video as 'kaleidoscope_cube_demo.mp4'.

---

## Testing

Tests are located in `tests/test_e2e.py` and use `pytest`.

### Running Tests

```bash
uv run pytest tests/test_e2e.py
```

### Test Coverage

| Test Function | Coverage Area |
|---|---|
| `test_system` | `validate_path`, `register_clip`, `get_clip`, `delete_clip`, `list_clips`, MAX_CLIPS |
| `test_io` | `image_clip`, `image_sequence_clip`, `color_clip`, `write_videofile`, `video_file_clip`, `tools_ffmpeg_extract_subclip`, `write_gif` |
| `test_audio_io` | `audio_file_clip`, `write_audiofile` |
| `test_special_clips` | `text_clip`, `credits_clip`, `subtitles_clip`, `tools_file_to_subtitles` (mocked) |
| `test_vfx_config` | `set_position`, `set_start`, `set_end`, `set_duration`, `set_mask`, `set_audio`, compositing tools |
| `test_vfx_hit` | All `vfx_*` tools (comprehensive sweep) |
| `test_afx_hit` | All `afx_*` tools |
| `test_tools_hit` | `tools_detect_scenes`, `tools_find_video_period`, `tools_find_audio_period`, gradient/split tools |
| `test_max_clips` | `MAX_CLIPS` limit enforcement |
| `test_prompts` | `slideshow_wizard`, `title_card_generator`, `demonstrate_kaleidoscope` |
| `test_kaleidoscope_cube` | `KaleidoscopeCube` chained effect |
| `test_upload_endpoint` | `POST /upload` route (happy path) |
| `test_upload_endpoint_no_file` | `POST /upload` route (error case) |

---

## Project Structure

```
vidmagik-mcp/
├── main.py                    # MCP server — all tools, prompts, routes, CLI
├── custom_fx/                 # Custom MoviePy effects
│   ├── __init__.py            # Exports all custom effects
│   ├── auto_framing.py        # AutoFraming (face tracking + crop)
│   ├── chroma_key.py          # ChromaKey (green screen removal)
│   ├── clone_grid.py          # CloneGrid (tiled clones)
│   ├── kaleidoscope.py        # Kaleidoscope (radial symmetry)
│   ├── kaleidoscope_cube.py   # KaleidoscopeCube (chained effect)
│   ├── matrix.py              # Matrix (digital rain overlay)
│   ├── quad_mirror.py         # QuadMirror (four-way mirror)
│   ├── rgb_sync.py            # RGBSync (chromatic aberration)
│   └── rotating_cube.py       # RotatingCube (3D cube mapping)
├── tests/
│   └── test_e2e.py            # End-to-end test suite
├── media/                     # Media workspace (Docker volume mount)
├── Dockerfile                 # Container build (Python 3.12 + FFmpeg + ImageMagick)
├── docker-compose.yml         # Docker Compose config
├── pyproject.toml             # Python project metadata & dependencies
├── uv.lock                    # Dependency lock file
├── README.md                  # Project readme
├── CUSTOM_FX.md               # Custom effects documentation
├── LICENSE                    # MIT License
├── .gitignore                 # Git ignore rules
└── .dockerignore              # Docker ignore rules
```

---

## License

MIT

