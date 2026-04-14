# RenderDoc MCP Server

**English** | [中文](README_CN.md)

A **full-featured** [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for [RenderDoc](https://renderdoc.org/) — enabling AI agents to analyze GPU captures, inspect rendering state, **reverse-engineer shaders**, auto-match textures, and profile performance.

## Features (37 Tools)

### 📦 Capture Management
| Tool | Description |
|------|-------------|
| `load_capture` | Load a `.rdc` capture file for analysis |
| `close_capture` | Close a loaded capture |
| `list_captures` | List all loaded captures |
| `switch_capture` | Switch between multiple loaded captures |
| `launch_renderdoc` | 🆕 **Launch RenderDoc and open a .rdc file**: auto-finds qrenderdoc, starts it, waits for MCP bridge ready |
| `debug_vulkan_bindings` | 🆕 **Debug Vulkan descriptor bindings**: dump raw descriptor set data for diagnosing texture export issues |

### 📊 Frame & API Info
| Tool | Description |
|------|-------------|
| `get_api_properties` | Graphics API type, renderer, degradation status |
| `get_frame_info` | Frame number, timing, draw/dispatch/call statistics |

### 🎨 Actions (Draw Calls)
| Tool | Description |
|------|-------------|
| `get_actions` | List all draw calls, dispatches, and markers (hierarchical) |
| `set_event` | Move replay to a specific event for state inspection |

### 🗂️ Resource Inspection
| Tool | Description |
|------|-------------|
| `get_textures` | List all textures (dimensions, format, mips, array size) |
| `get_buffers` | List all buffers (size, creation flags) |
| `get_resources` | List ALL resources (textures, buffers, shaders, pipelines...) |
| `get_resource_usage` | Track how a resource is used across the frame |

### 🔧 Pipeline State
| Tool | Description |
|------|-------------|
| `get_pipeline_state` | Bound shaders, render targets, depth target, viewport |

### 💎 Shader Inspection
| Tool | Description |
|------|-------------|
| `get_shader_reflection` | Inputs, outputs, constant buffers, samplers, resources |
| `disassemble_shader` | Get shader disassembly (DXBC, SPIR-V, GLSL, etc.) |
| `get_all_disassembly_targets` | List available disassembly languages |

### 🔮 Shader Reverse-Engineering *(NEW)*
| Tool | Description |
|------|-------------|
| `reverse_shader` | **One-stop shader analysis**: disassembly in ALL formats (HLSL/GLSL decompile + IL), embedded source, reflection, **live cbuffer values**, bound textures with auto-role detection, samplers |
| `get_shader_source` | Extract original HLSL/GLSL source (from debug info or decompilation) |

### 🎯 Auto Texture-Shader Binding *(NEW)*
| Tool | Description |
|------|-------------|
| `get_bound_textures` | **Auto-maps** shader texture slots → actual textures with **role inference** (albedo, normal, roughness, metallic, AO, emissive, etc.) |
| `get_bound_samplers` | Sampler state per shader slot (filter, address mode) |

### 📋 Constant Buffer Values *(NEW)*
| Tool | Description |
|------|-------------|
| `get_cbuffer_contents` | Read **live runtime values** of shader constant buffers (floats, ints, matrices) |

### 📤 One-Shot DrawCall Export *(NEW)*
| Tool | Description |
|------|-------------|
| `export_drawcall` | Export **everything** about a draw call: shaders (all disassembly formats + source), all bound textures as PNG (named by role), cbuffer values, pipeline state |
| `export_to_unity` | 🆕 **Export Unity-ready assets**: mesh as .obj + .fbx (with correct coordinate system conversion, normals/UVs), texture binding info (use `save_texture` to export textures), Unity material JSON, C# editor import script |

### 🔍 Smart Identification
| Tool | Description |
|------|-------------|
| `identify_drawcalls` | 🆕 **Identify what each DrawCall renders**: per-action RT thumbnails, shader grouping, bound texture info, screen-space bounding box and coverage |
| `analyze_lighting` | 🆕 **Analyze lighting setup**: detect PBR/Blinn-Phong model, extract cbuffer light params, identify shadow maps and environment cubemaps |

### 🖼️ Texture Operations
| Tool | Description |
|------|-------------|
| `pick_pixel` | Read RGBA value at a specific pixel |
| `get_texture_minmax` | Get min/max pixel values in a texture |
| `save_texture` | Export texture to PNG/JPG/BMP/TGA/HDR/EXR/DDS |

### 📝 Buffer Data
| Tool | Description |
|------|-------------|
| `get_buffer_data` | Read raw buffer contents (hex + base64) |

### 🔍 Pixel History
| Tool | Description |
|------|-------------|
| `pixel_history` | Full modification history of a pixel across the frame |

### 🐛 Shader Debugging
| Tool | Description |
|------|-------------|
| `debug_pixel` | Step-by-step pixel shader execution trace |
| `debug_vertex` | Step-by-step vertex shader execution trace |

### ⚡ Performance Counters
| Tool | Description |
|------|-------------|
| `enumerate_counters` | List available GPU performance counters |
| `fetch_counters` | Fetch values for specific counters |

### 📐 Mesh Data
| Tool | Description |
|------|-------------|
| `get_post_vs_data` | Post-vertex-shader mesh output info |

### 🚨 Debug Messages
| Tool | Description |
|------|-------------|
| `get_debug_messages` | API validation errors/warnings from the driver |

## Prerequisites

1. **RenderDoc** installed (v1.20+)
2. **Python 3.10+** (must match the Python version RenderDoc was compiled with, or use the bundled one)
3. The `renderdoc` Python module (`.pyd` / `.so`) accessible

## Installation

```bash
cd renderdoc-mcp
pip install -e .
```

## Configuration

Set the `RENDERDOC_MODULE_PATH` environment variable to the directory containing the RenderDoc Python module:

```bash
# Windows (typical RenderDoc installation)
set RENDERDOC_MODULE_PATH=C:\Program Files\RenderDoc

# Linux
export RENDERDOC_MODULE_PATH=/usr/lib/renderdoc
```

### MCP Client Configuration

Add to your MCP config (e.g. `~/.workbuddy/mcp.json`):

```json
{
  "mcpServers": {
    "renderdoc": {
      "command": "python",
      "args": ["-m", "src.server"],
      "cwd": "/path/to/renderdoc-mcp",
      "env": {
        "RENDERDOC_MODULE_PATH": "C:\\Program Files\\RenderDoc"
      }
    }
  }
}
```

Or using the installed script:

```json
{
  "mcpServers": {
    "renderdoc": {
      "command": "renderdoc-mcp",
      "env": {
        "RENDERDOC_MODULE_PATH": "C:\\Program Files\\RenderDoc"
      }
    }
  }
}
```

## Usage Examples

### Basic workflow
```
1. load_capture("path/to/capture.rdc")     → Load a capture
2. get_actions()                             → See all draw calls
3. set_event(142)                            → Move to draw call #142
4. get_pipeline_state()                      → See what shaders/targets are bound
5. get_textures()                            → List all textures
6. pick_pixel(texture_id=5, x=100, y=200)   → Read pixel value
7. pixel_history(texture_id=3, x=50, y=50)  → See how a pixel was modified
8. save_texture(texture_id=5, output_path="rt0.png")  → Export texture
```

### 🔮 Shader reverse-engineering (NEW)
```
1. set_event(142)                            → Position at the draw call
2. reverse_shader("fragment")                → Get EVERYTHING about the pixel shader:
                                                - HLSL/GLSL decompiled source
                                                - All bound textures with auto-detected roles
                                                - Live constant buffer values (matrices, colors, etc.)
                                                - Full reflection data
3. get_shader_source("vertex")               → Get vertex shader source code
4. get_bound_textures("fragment")            → See: slot 0 = albedo, slot 1 = normal, slot 2 = PBR map...
5. get_cbuffer_contents("fragment", 0)       → Read material parameters (color, roughness, metallic values)
```

### 📤 One-shot drawcall export (NEW)
```
1. export_drawcall(142, "C:/output/drawcall_142")
   → Creates a folder with:
      fragment_HLSL.txt                      (decompiled pixel shader)
      fragment_DXBC.txt                      (raw bytecode disassembly)
      vertex_HLSL.txt                        (decompiled vertex shader)
      fragment_slot0__MainTex_albedo.png     (diffuse texture)
      fragment_slot1__BumpMap_normal.png     (normal map)
      fragment_slot2__MetallicMap_metallic.png
      fragment_slot3__OcclusionMap_ao.png
      ... plus constant buffer values and pipeline state in the JSON result
```

### 🎯 Texture role auto-detection
The `get_bound_textures` and `reverse_shader` tools automatically infer texture roles
from shader variable names and texture formats:

| Detected Keywords | Inferred Role |
|-------------------|---------------|
| `_MainTex`, `diffuse`, `baseColor`, `albedo` | `albedo` |
| `_BumpMap`, `normalMap`, `_NRM` | `normal` |
| `_MetallicMap`, `metalness` | `metallic` |
| `_Roughness`, `smoothness` | `roughness` |
| `_OcclusionMap`, `ao` | `ambient_occlusion` |
| `_EmissionMap`, `emissive`, `glow` | `emissive` |
| BC5/RG format textures | `normal` (format heuristic) |
| BC6H/HDR format textures | `environment` (format heuristic) |

### Performance analysis
```
1. enumerate_counters()                      → See available counters
2. fetch_counters("1,2,3")                   → Get counter values per draw call
```

## Architecture

```
[AI / IDE] ←stdio→ [MCP Server (server.py)] ←file IPC→ [RenderDoc Extension (__init__.py)]
                     Python 3.10+                          Python 3.6 (RenderDoc built-in)
                     37 MCP tools                          pyrenderdoc API
                     ipc_client.py                         %TEMP%/renderdoc_mcp_ipc/
```

```
renderdoc-mcp/
├── pyproject.toml          # Project config + dependencies
├── README.md               # English docs
├── README_CN.md            # Chinese docs
├── MANUAL_CN.md            # Full usage manual (Chinese)
├── SETUP_GUIDE.md          # Setup report
└── src/
    ├── __init__.py
    ├── server.py           # MCP tool definitions (35 tools, FastMCP)
    ├── rd_wrapper.py       # RenderDoc API wrapper (local mode, backup)
    └── ipc_client.py       # File IPC client for RenderDoc bridge

RenderDoc Extension (installed separately):
  %APPDATA%/qrenderdoc/extensions/renderdoc_mcp/__init__.py
```

- **`server.py`** — Registers 35 MCP tools, communicates via stdio with AI clients
- **`ipc_client.py`** — File-based IPC to bridge Python 3.10+ ↔ RenderDoc's Python 3.6
- **`rd_wrapper.py`** — Direct RenderDoc API wrapper (backup, for same-Python scenarios)
- **Extension `__init__.py`** — Runs inside RenderDoc, executes GPU commands, returns results via IPC

## Notes

- **Multi-API support**: Tested with D3D11 ✅ and Vulkan/ANGLE ✅. D3D12 and OpenGL should also work (compatibility fallbacks included)
- **Tessellation shaders**: Hull/Domain shader stages fully supported for D3D11/D3D12
- Supports **multiple simultaneous captures** — load several and switch between them
- All resource IDs are numeric integers for easy passing between tools
- Texture save supports PNG, JPG, BMP, TGA, HDR, EXR, and DDS formats
- Shader debugging returns step-by-step variable traces (limited to 50 steps for output size)
- Buffer data is returned as both hex and base64 for flexibility
- The server communicates with RenderDoc via **file IPC** — no Python version conflicts
- Shader reverse-engineering tries all available disassembly targets (HLSL/GLSL + DXBC/SPIR-V/GCN ISA)
- Texture role inference covers major game engine naming conventions
- **Model export quality** (v1.5.0): DX11 left-hand → right-hand coordinate system conversion (X-axis flip + winding reversal), `baseVertex` + `indexOffset` correct application, index remapping for precise vertex extraction, packed normal detection (auto-discard encoded tangent frames), UV flip control

## License

MIT
