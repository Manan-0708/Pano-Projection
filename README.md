# Pano Projection 🎨🌐

[![Unity](https://img.shields.io/badge/Made%20with-Unity-000000?style=for-the-badge&logo=unity&logoColor=white)](https://unity.com/)
[![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![HLSL/ShaderLab](https://img.shields.io/badge/Shaders-HLSL%2FShaderLab-555555?style=for-the-badge)](https://docs.unity3d.com/Manual/SL-Shader.html)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Manan-0708/Pano-Projection/releases)
[![GitHub Pages](https://img.shields.io/badge/Deployed-GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)](https://manan-0708.github.io/Pano-Projection/)

> **Pano Projection** is a high-performance Windows desktop application built with Unity for non-destructive painting, layering, perspective ruler snapping, and frame-by-frame animation directly on 360° equirectangular panoramas.

---

## 🌐 Live Website & Download

* **Website**: [https://manan-0708.github.io/Pano-Projection/](https://manan-0708.github.io/Pano-Projection/)
* **Pre-built Executable (.zip)**: [Download for Windows (v1.1.0)](https://github.com/Manan-0708/Pano-Projection/releases/tag/V_1.1.0)
* **Direct Web Zip Download**: [Final Build.zip](https://manan-0708.github.io/Pano-Projection/Final%20Build.zip)

---

## 🌟 Key Features

- **🎨 Smart Brush Engine (GPU Accelerated)**:
  - Real-time spherical painting using custom HLSL shaders (`PanoramaBrush`, `PanoramaEraser`).
  - **FOV Adaptive Scaling**: Keeps screen-space stroke width consistent regardless of perspective zoom.
  - Smooth line interpolation and customizable hardness, opacity, and color palette.

- **📚 N-Ary Tree Layer Hierarchy**:
  - Professional layered workflow with support for **Paint Layers**, **Folder/Group Layers**, **Animation Layers**, and **Camera Layers**.
  - Non-destructive alpha compositing, visibility toggle, opacity sliders, and reordering.

- **🎬 Timeline & Traditional Animation**:
  - Frame-by-frame panoramic animation with real-time **Onion Skinning** (`OnionSkinShader`).
  - Bezier curve camera paths with keyframing and smooth playback.

- **📐 Dynamic 3D Perspective Grid & Rulers**:
  - Vanishing point snapping across 7 grid axis modes (*All Box*, *Infinite Walls*, *Floor*, *Spherical Globe*, *Horizon Only*, etc.).
  - 45° diagonal snapping and straight-line locked drawing.

- **🛡️ Memory FailSafe & Safe Allocator**:
  - Intelligent VRAM/RAM protection (`MemoryFailSafe.cs`, `SafeAllocator.cs`) preventing out-of-memory crashes during high-resolution texture allocation and deep undo/redo states.

---

## 🏗️ Architecture & Pipeline

### 1. High-Level System Architecture

```mermaid
graph TD
    A[User Input / GUI - PanoramaStudioUI] --> B[Interaction Engine - PanoramaPaintGPU]
    B --> C[Layer Manager - PanoramaLayerManager]
    B --> D[Perspective & Grid Composite Shader]
    
    subgraph "Core Data & State Management"
        C --> E[N-Ary Layer Tree Node - LayerNode / GroupLayer / PaintLayer]
        C --> F[Memory FailSafe & Safe Allocator]
        C --> G[Project I/O - PanoramaProjectIO]
    end

    subgraph "GPU Shader Pipeline"
        H[PanoramaBrush.shader] --> I[RenderTexture Blit / Compositing]
        J[PanoramaProjection.shader] --> K[Post-Processing Viewport Blit]
        L[PanoramaGridComposite.shader] --> K
        M[OnionSkinShader.shader] --> K
    end

    B --> H
    E --> I
    I --> J
```

---

### 2. 360° Equirectangular Rendering & Ray-Casting Flowchart

```mermaid
flowchart TD
    Start([User Clicks / Moves Mouse in Viewport]) --> RayCast[Raycast from Viewport Camera into 3D Space]
    RayCast --> MathIntersect[Compute Ray-Sphere Intersection P = O + tD]
    MathIntersect --> SphericalCoord[Convert Cartesian 3D Point P to Spherical Coordinates theta, phi]
    
    SphericalCoord --> UVCalc["Map to Equirectangular UV Space:
    u = theta / 2pi + 0.5
    v = phi / pi + 0.5"]
    
    UVCalc --> SnappingCheck{Is Snapping / Ruler Enabled?}
    SnappingCheck -- Yes --> SnapGrid[Snap UV to Closest Vanishing Vector / Horizon Grid Line]
    SnappingCheck -- No --> ActiveLayer
    SnapGrid --> ActiveLayer[Retrieve Active Paint Layer RenderTexture]

    ActiveLayer --> SmartBrush{Is Smart Brush Active?}
    SmartBrush -- Yes --> FOVScale[Scale Brush UV Radius by Current Camera FOV]
    SmartBrush -- No --> GPUBrit[Pass UV & Brush Parameters to GPU]
    FOVScale --> GPUBrit

    GPUBrit --> ShaderPass[Execute PanoramaBrush.shader / PanoramaEraser.shader]
    ShaderPass --> HistoryStack[Push Frame to Undo Stack via SafeAllocator]
    HistoryStack --> CompositePass[Composite All Visible Layers in N-Ary Tree]
    CompositePass --> FinalBlit[Blit to Screen via PanoramaProjectionEffect]
    FinalBlit --> End([Frame Displayed to Artist])
```

---

### 3. Data Structures & Mathematical Foundation (DSA)

#### A. N-Ary Tree Layer Structure
Layer nodes are organized in a recursive composite tree structure:
$$\text{LayerTree} = \text{Node}(\text{id}, \text{name}, \text{opacity}, \text{visibility}, [\text{Children}])$$

```mermaid
graph TD
    Root[Root GroupLayer] --> Group1[Folder Layer: Background]
    Root --> Group2[Folder Layer: Characters]
    Root --> CamLayer[Camera Animation Layer]
    
    Group1 --> LayerA[PaintLayer: HDRI Sky]
    Group1 --> LayerB[PaintLayer: Grid Rulers]
    
    Group2 --> LayerC[PaintLayer: Frame 01]
    Group2 --> LayerD[PaintLayer: Frame 02 - AnimationLayer]
```

#### B. Equirectangular Projection Math
Given a unit camera direction vector $\mathbf{d} = (x, y, z)$, the mapping to equirectangular UV space $(u, v) \in [0, 1]^2$ is calculated as:

$$\phi = \arcsin(y), \quad \theta = \operatorname{atan2}(z, x)$$

$$u = \frac{\theta}{2\pi} + 0.5, \quad v = \frac{\phi}{\pi} + 0.5$$

#### C. Memory Guard & Safe Texture Allocator Pattern
To maintain 60 FPS real-time painting without triggering garbage collection spikes or VRAM exhaustion, texture memory allocation is guarded dynamically:

```
[Paint Request] ──► [SafeAllocator] ──► Query Available VRAM / MemoryTracker
                                                 │
                                     ┌───────────┴───────────┐
                                     ▼                       ▼
                           Memory Safe (< 85%)     Memory Critical (≥ 85%)
                                     │                       │
                         Allocate RenderTexture    Purge Redo Stack & Block
```

---

## 🎨 Shader Component Matrix

| Shader Name | File Path | Purpose | Key Parameters |
| :--- | :--- | :--- | :--- |
| **Panorama Projection** | [`PanoramaProjection.shader`](file:///d:/Minor%20Project/PanoProjection/Assets/Shaders/PanoramaProjection.shader) | Screen-space equirectangular viewer & camera distortion blit | `_PanoramaTex`, `_Perspective`, `_FisheyePerspective`, `_CameraRotation` |
| **Panorama Brush** | [`PanoramaBrush.shader`](file:///d:/Minor%20Project/PanoProjection/Assets/Shaders/PanoramaBrush.shader) | Spherical texture painting with seamless edge wrapping | `_BrushUV`, `_BrushSize`, `_BrushColor`, `_Hardness` |
| **Panorama Eraser** | [`PanoramaEraser.shader`](file:///d:/Minor%20Project/PanoProjection/Assets/Shaders/PanoramaEraser.shader) | Alpha-blend mask eraser for paint layers | `_BrushUV`, `_EraserSize`, `_Opacity` |
| **Grid Composite** | [`PanoramaGridComposite.shader`](file:///d:/Minor%20Project/PanoProjection/Assets/Shaders/PanoramaGridComposite.shader) | Renders perspective vanishing lines & 3D grid overlays | `_GridSubdivisions`, `_GridAxisMode`, `_GridColorX/Y/Z` |
| **Onion Skinning** | [`OnionSkinShader.shader`](file:///d:/Minor%20Project/PanoProjection/Assets/Shaders/OnionSkinShader.shader) | Blend previous/next frame opacity for animation preview | `_PrevFrame`, `_NextFrame`, `_OnionOpacity` |

---

## 🖥️ System Requirements

| Specification | Minimum Requirement | Recommended |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **Processor** | Intel Core i5-6400 / AMD Ryzen 5 1600 | Intel Core i7-10700 / AMD Ryzen 7 5800X |
| **Memory (RAM)** | 8 GB RAM | 16 GB RAM |
| **Graphics (GPU)** | DX11 compatible (NVIDIA GTX 960 / AMD RX 470) | NVIDIA GTX 1070 / RTX series |
| **Storage** | 500 MB available space | 2 GB SSD space |

---

## 🚀 Getting Started & Local Setup

### Running Pre-Built Executable
1. Download `Final Build.zip` from [Releases](https://github.com/Manan-0708/Pano-Projection/releases/tag/V_1.1.0) or [Website](https://manan-0708.github.io/Pano-Projection/).
2. Extract the `.zip` archive to any directory.
3. Launch **`PanoProjection.exe`**.

### Opening Source Code in Unity
1. Clone the repository:
   ```bash
   git clone https://github.com/Manan-0708/Pano-Projection.git
   ```
2. Open **Unity Hub** and click **Add** $\rightarrow$ select the cloned folder `PanoProjection`.
3. Recommended Unity Version: **Unity 2022.3 LTS** (or newer).
4. Open scene: `Assets/Scenes/SampleScene.unity`.
5. Press **Play** in Unity Editor.

---

## ⌨️ Shortcuts & Controls

| Action | Control / Keybinding |
| :--- | :--- |
| **Orbit Camera** | Right Click + Drag |
| **Pan Camera** | Middle Mouse Button + Drag |
| **Zoom View** | Mouse Scroll Wheel |
| **Toggle Snapping Ruler** | `S` |
| **Toggle Diagonal Snapping** | `F` |
| **Toggle Perspective Grid** | `G` |
| **Toggle Eraser Mode** | `E` |
| **Undo / Redo** | `Ctrl + Z` / `Ctrl + Y` |
| **Save Project** | `Ctrl + S` |

---

## 👥 Development Team

* **Manan Shukla** - Core Developer ([GitHub](https://github.com/Manan-0708))
* **Sujal Kaintura** - Core Developer
* **Aryan Dharoch** - Core Developer

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.
