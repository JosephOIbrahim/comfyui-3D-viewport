<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="comfyui-3D-viewport" width="480">
  </picture>
</p>

# A 3D viewport with real camera lenses, for ComfyUI.

Frame a shot in a desktop window, then save the depth, normals and camera for ControlNet and 3D workflows.

<br>

<a href="#01-install"><img src="assets/readme/open-the-viewport.svg" alt="Open the viewport" height="64"></a>

<sub>Early project, no releases yet<br>Needs Python 3.10 to 3.12 and a GPU with OpenGL 3.3.</sub>

<br>

<img src="assets/readme/viewport.png" alt="The viewport with its default scene: a gray cube on a dark floor, over a grid" width="760">

<sub>The default scene. Drop in your own model to replace it.</sub>

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Open it and load a model |
| **[02 Controls](#02-controls)** | Learn the mouse and keys |
| **[03 Send it to ComfyUI](#03-send-it-to-comfyui)** | Send a shot to ComfyUI |
| **[04 When you get stuck](#04-when-you-get-stuck)** | Fix something that isn't working |
| **[05 Reference](#05-reference)** | Read the formats and design notes |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

**1. Get the code**

```bash
git clone https://github.com/JosephOIbrahim/comfyui-3D-viewport
cd comfyui-3D-viewport
```

<br>

**2. Install the libraries**

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

On macOS or Linux, the second line is `source .venv/bin/activate`.

<br>

**3. Open the viewport**

```bash
python src/viewport.py
```

A window opens with a cube on a grid. **Drag a model onto it to load it.** USD, GLB, glTF, OBJ and PLY all work.

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 Controls

| To do this | Use |
|:---|:---|
| **Orbit** | Alt + left drag |
| **Pan** | Alt + middle drag |
| **Zoom** | Scroll |
| **Frame the scene** | F |
| **Change camera and lens** | 1 to 4, or 0 for a plain 45° view |
| **Save depth and normals** | P |
| **Save the camera** | L |

<br>

<details>
<summary><strong>See the camera presets and every other key</strong></summary>

<br>

| Key | Camera |
|:---|:---|
| **1** | ARRI Alexa 35 with Cooke Anamorphic 40mm |
| **2** | RED V-RAPTOR with Atlas Orion 65mm |
| **3** | Sony VENICE 2 with Cooke S7/i 50mm |
| **4** | ARRI Alexa 35 Super 35 with Cooke S7/i 25mm |

<br>

| Key | What it does |
|:---|:---|
| **W** | Change shading |
| **G** | Change lights |
| **E** | Change background |
| **T** | Start or stop the turntable |
| **H** | Show or hide the overlay |
| **Tab** or click | Select an object |
| **Esc** | Deselect, or stop the turntable |
| **B** | Connect to ComfyUI |

</details>

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Send it to ComfyUI

```mermaid
flowchart TD
    accTitle: From viewport to ComfyUI
    accDescr: You frame a shot and press P and L. The viewport writes the depth, normal and camera files. You load them in ComfyUI.
    A["You frame<br/>a shot"] --> B["Depth and<br/>normals saved"]
    B --> C["Camera<br/>saved"]
    C --> D["You load them<br/>in ComfyUI"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is the viewport. Gray is you.</sub>

<br>

**Files are the simple route.** They are written to the folder you started from.

| Press | You get | Use it with |
|:---|:---|:---|
| **P** | `depth_aov.png` and `normal_aov.png` | ControlNet |
| **L** | `camera_export.json` | Load3D and other camera nodes |

<br>

**A live link needs something listening.** The viewport sends its camera on `ws://127.0.0.1:8766`, and posts to `/api/camera` and `/api/aov` on ComfyUI. This repo doesn't include the ComfyUI side.

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 When you get stuck

| What you see | Try this first |
|:---|:---|
| **`No module named 'animation'`** | Run `python src/viewport.py`, not `python -m src.viewport` |
| **`usd-core` won't install** | Check your Python version. Use 3.12 |
| **A black window** | Update your GPU driver |
| **Tiny text on a 4K screen** | Run `set QT_SCALE_FACTOR=1.5` before you open it |
| **`python` opens the Microsoft Store** | Reinstall Python and tick **Add python.exe to PATH** |

**[Report a problem](https://github.com/JosephOIbrahim/comfyui-3D-viewport/issues)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | A slower install, diagrams and the file map |
| **[Data formats](docs/integration_contract.md)** | The camera file and every message |
| **[Design decision](docs/architecture_decision.md)** | Why it is built this way |
| **[Comfy-Cozy](https://github.com/JosephOIbrahim/Comfy-Cozy)** | The ComfyUI co-pilot this was built beside |

<br>

### License

**There is no license file, so default copyright applies.**
