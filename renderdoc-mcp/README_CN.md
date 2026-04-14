# RenderDoc MCP Server

一个**全功能**的 [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) 服务器，用于 [RenderDoc](https://renderdoc.org/) GPU 截帧分析 —— 让 AI 智能体能够分析 GPU 截帧、检查渲染状态、**逆向还原着色器**、自动匹配贴图、调试着色器执行和分析性能。

[English](README.md) | **中文**

---

## 功能概览（37 个工具）

### 📦 截帧管理
| 工具 | 说明 |
|------|------|
| `load_capture` | 加载 `.rdc` 截帧文件 |
| `close_capture` | 关闭已加载的截帧 |
| `list_captures` | 列出所有已加载的截帧 |
| `switch_capture` | 在多个截帧之间切换 |
| `launch_renderdoc` | 🆕 **启动 RenderDoc 并打开 .rdc 文件**：自动查找 qrenderdoc，启动后等待 MCP 桥接就绪 |
| `debug_vulkan_bindings` | 🆕 **诊断 Vulkan descriptor 绑定**：dump 原始 descriptor set 数据，排查纹理导出问题 |

### 📊 帧信息 & 图形 API
| 工具 | 说明 |
|------|------|
| `get_api_properties` | 图形 API 类型（D3D11/D3D12/Vulkan/GL）、渲染器、降级状态 |
| `get_frame_info` | 帧号、时间戳、Draw/Dispatch/调用统计 |

### 🎨 绘制调用
| 工具 | 说明 |
|------|------|
| `get_actions` | 获取帧内所有绘制调用、Dispatch、Marker（支持层级结构） |
| `set_event` | 将回放定位到指定事件，后续所有查询反映该事件后的状态 |

### 🗂️ 资源检查
| 工具 | 说明 |
|------|------|
| `get_textures` | 列出所有纹理（尺寸、格式、Mip 级别、数组大小等） |
| `get_buffers` | 列出所有缓冲区（大小、创建标志） |
| `get_resources` | 列出**全部**资源（纹理、缓冲区、着色器、管线对象等） |
| `get_resource_usage` | 追踪某个资源在帧内的使用方式 |

### 🔧 管线状态
| 工具 | 说明 |
|------|------|
| `get_pipeline_state` | 查看当前绑定的着色器、渲染目标、深度目标、视口 |

### 💎 着色器基础检查
| 工具 | 说明 |
|------|------|
| `get_shader_reflection` | 着色器反射信息（输入/输出、常量缓冲区、纹理、采样器） |
| `disassemble_shader` | 获取着色器反汇编（DXBC、SPIR-V、GLSL 等） |
| `get_all_disassembly_targets` | 列出所有可用的反汇编语言目标 |

### 🔮 着色器逆向还原
| 工具 | 说明 |
|------|------|
| `reverse_shader` | **一站式着色器分析**：所有格式的反编译（HLSL/GLSL + 中间语言）、嵌入源码、反射数据、**常量缓冲区实时值**、绑定贴图自动角色识别、采样器状态 |
| `get_shader_source` | 提取着色器原始源码（从调试信息或高级语言反编译） |

### 🎯 贴图自动对应
| 工具 | 说明 |
|------|------|
| `get_bound_textures` | **自动映射**着色器纹理槽位 → 实际绑定的纹理，并**智能推断贴图用途**（漫反射/法线/金属度/粗糙度/AO/自发光等） |
| `get_bound_samplers` | 获取每个采样器槽位的状态（滤波模式、寻址模式） |

### 📋 常量缓冲区实时值
| 工具 | 说明 |
|------|------|
| `get_cbuffer_contents` | 读取着色器常量缓冲区的**实际运行时数值**（浮点数、整数、矩阵、颜色等） |

### 📤 一键 DrawCall 导出
| 工具 | 说明 |
|------|------|
| `export_drawcall` | 一键导出一个绘制调用的**全部信息**：着色器代码（所有反汇编格式 + 源码）、所有绑定贴图存为 PNG（以槽位和角色命名）、常量缓冲区值、管线状态 |
| `export_to_unity` | 🆕 **一键导出 Unity 可用资源**：Mesh 导出为 .obj + .fbx（含正确坐标系转换、法线/UV）、纹理绑定信息（用 `save_texture` 单独导出）、生成 Unity 材质定义 JSON、生成 C# 编辑器一键导入脚本 |

### 🔍 智能识别
| 工具 | 说明 |
|------|------|
| `identify_drawcalls` | 🆕 **智能识别每个 DrawCall 的渲染内容**：逐 DrawCall 截取 RT 缩略图、Shader 分组、纹理绑定、屏幕空间包围盒和覆盖率 |
| `analyze_lighting` | 🆕 **灯光分析**：检测 PBR/Blinn-Phong 光照模型、提取 cbuffer 灯光参数、识别阴影贴图和环境 CubeMap |

### 🖼️ 纹理操作
| 工具 | 说明 |
|------|------|
| `pick_pixel` | 读取纹理上指定像素的 RGBA 值 |
| `get_texture_minmax` | 获取纹理中的最小/最大像素值 |
| `save_texture` | 导出纹理为 PNG/JPG/BMP/TGA/HDR/EXR/DDS 格式 |

### 📝 缓冲区数据
| 工具 | 说明 |
|------|------|
| `get_buffer_data` | 读取缓冲区原始数据（十六进制 + Base64） |

### 🔍 像素历史
| 工具 | 说明 |
|------|------|
| `pixel_history` | 查看一个像素在整帧内的完整修改历史 |

### 🐛 着色器调试
| 工具 | 说明 |
|------|------|
| `debug_pixel` | 逐步跟踪像素着色器执行过程 |
| `debug_vertex` | 逐步跟踪顶点着色器执行过程 |

### ⚡ 性能计数器
| 工具 | 说明 |
|------|------|
| `enumerate_counters` | 列出可用的 GPU 性能计数器 |
| `fetch_counters` | 获取指定计数器的值 |

### 📐 网格数据
| 工具 | 说明 |
|------|------|
| `get_post_vs_data` | 获取顶点着色器后的网格输出信息 |

### 🚨 调试消息
| 工具 | 说明 |
|------|------|
| `get_debug_messages` | 获取图形驱动的验证错误/警告/信息 |

---

## 前置条件

1. **RenderDoc** 已安装（v1.20+）
2. **Python 3.10+**（必须与 RenderDoc 编译时的 Python 版本匹配，或使用 RenderDoc 自带的 Python）
3. `renderdoc` Python 模块（`.pyd` / `.so`）可访问

## 安装

```bash
cd renderdoc-mcp
pip install -e .
```

## 配置

设置 `RENDERDOC_MODULE_PATH` 环境变量，指向 RenderDoc Python 模块所在目录：

```bash
# Windows（典型安装路径）
set RENDERDOC_MODULE_PATH=C:\Program Files\RenderDoc

# Linux
export RENDERDOC_MODULE_PATH=/usr/lib/renderdoc
```

### MCP 客户端配置

添加到 MCP 配置文件（如 `~/.workbuddy/mcp.json`）：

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

或者使用安装后的脚本：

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

---

## 使用示例

### 基础流程
```
1. load_capture("path/to/capture.rdc")     → 加载截帧
2. get_actions()                             → 查看所有绘制调用
3. set_event(142)                            → 定位到第 142 号事件
4. get_pipeline_state()                      → 查看绑定了哪些着色器和渲染目标
5. get_textures()                            → 列出所有纹理
6. pick_pixel(texture_id=5, x=100, y=200)   → 读取像素值
7. pixel_history(texture_id=3, x=50, y=50)  → 查看像素修改历史
8. save_texture(texture_id=5, output_path="rt0.png")  → 导出纹理
```

### 🔮 着色器逆向还原
```
1. set_event(142)                            → 定位到目标绘制调用
2. reverse_shader("fragment")                → 获取像素着色器的全部信息：
                                                - HLSL/GLSL 反编译源码
                                                - 所有绑定贴图 + 自动识别的角色
                                                - 常量缓冲区实际值（矩阵、颜色等）
                                                - 完整反射数据
3. get_shader_source("vertex")               → 获取顶点着色器源码
4. get_bound_textures("fragment")            → 查看：槽位 0 = 漫反射, 槽位 1 = 法线, 槽位 2 = PBR 贴图...
5. get_cbuffer_contents("fragment", 0)       → 读取材质参数（颜色、粗糙度、金属度的实际值）
```

### 📤 一键导出 DrawCall
```
1. export_drawcall(142, "C:/output/drawcall_142")
   → 自动创建文件夹，包含：
      fragment_HLSL.txt                      （反编译的像素着色器）
      fragment_DXBC.txt                      （字节码反汇编）
      vertex_HLSL.txt                        （反编译的顶点着色器）
      fragment_slot0__MainTex_albedo.png     （漫反射贴图）
      fragment_slot1__BumpMap_normal.png     （法线贴图）
      fragment_slot2__MetallicMap_metallic.png （金属度贴图）
      fragment_slot3__OcclusionMap_ao.png    （环境光遮蔽贴图）
      ... 以及 JSON 格式的常量缓冲区值和管线状态
```

### 🎮 一键导出到 Unity
```
1. export_to_unity(73, "C:/output/eye_model", "eye_ball")
   → 自动创建文件夹，包含：
      eye_ball.obj                            （3D模型：OBJ格式）
      eye_ball.fbx                            （3D模型：FBX 7.4 ASCII，Unity/Unreal/Blender通用）
      eye_ball_material.json                  （Unity材质定义：属性映射Standard/URP/HDRP）
      eye_ball_UnityImport.cs                 （C#编辑器脚本：一键导入+自动赋材质）
      eye_ball_unity_export.json              （完整导出摘要）
   → 同时返回纹理绑定信息（含 resourceId），例如：
      slot0: albedo  → save_texture(resource_id=268775, output_path="eye_ball_albedo.png")
      slot1: normal  → save_texture(resource_id=270039, output_path="eye_ball_normal.png")

2. 导出纹理（按需）：
   - 对返回的每个纹理调用 save_texture(resource_id=XXX, output_path=...)
   - 或使用 export_drawcall 一次性导出全部纹理

3. 在Unity中使用：
   - 将导出文件夹复制到 Assets/ 目录
   - 将 eye_ball_UnityImport.cs 放入 Assets/Editor/
   - 菜单栏选择 RenderDoc > Import eye_ball
   - 自动导入模型+创建材质+赋贴图！
```

### 🎯 贴图角色自动识别

`get_bound_textures` 和 `reverse_shader` 会根据着色器变量名和纹理格式自动推断贴图用途：

| 识别关键词 | 推断角色 |
|-----------|---------|
| `_MainTex`、`diffuse`、`baseColor`、`albedo` | `albedo`（漫反射/基础色） |
| `_BumpMap`、`normalMap`、`_NRM` | `normal`（法线贴图） |
| `_MetallicMap`、`metalness` | `metallic`（金属度） |
| `_Roughness`、`smoothness` | `roughness`（粗糙度） |
| `_OcclusionMap`、`ao` | `ambient_occlusion`（环境光遮蔽） |
| `_EmissionMap`、`emissive`、`glow` | `emissive`（自发光） |
| `specular`、`spec` | `specular`（高光） |
| `height`、`displacement`、`parallax` | `height`（高度图） |
| `opacity`、`alpha`、`mask` | `opacity`（透明度） |
| `shadow`、`shadowmap` | `shadow_map`（阴影贴图） |
| `env`、`cubemap`、`skybox`、`reflection` | `environment`（环境贴图） |
| `lightmap`、`lm_` | `lightmap`（光照贴图） |
| BC5/RG 格式纹理 | `normal`（格式启发式推断） |
| BC6H/HDR 格式纹理 | `environment`（格式启发式推断） |

### 性能分析
```
1. enumerate_counters()                      → 查看可用的 GPU 计数器
2. fetch_counters("1,2,3")                   → 获取每个绘制调用的计数器值
```

---

## 项目结构

```
renderdoc-mcp/
├── pyproject.toml          # 项目配置 + 依赖声明
├── README.md               # 英文文档
├── README_CN.md            # 中文文档（本文件）
├── MANUAL_CN.md            # 完整使用手册
├── SETUP_GUIDE.md          # 安装配置报告
└── src/
    ├── __init__.py
    ├── server.py           # MCP 工具定义（37 个工具，基于 FastMCP）
    ├── rd_wrapper.py       # RenderDoc API 封装层（本地直连备用方案）
    └── ipc_client.py       # 文件 IPC 客户端

RenderDoc 扩展（单独安装）：
  %APPDATA%/qrenderdoc/extensions/renderdoc_mcp/__init__.py
```

**架构**：
```
[AI/IDE] ←stdio→ [MCP Server (Python 3.10+)] ←文件IPC→ [RenderDoc 扩展 (Python 3.6)]
```

- **`server.py`** — 注册 37 个 MCP 工具，通过 stdio 与 AI 客户端通信
- **`ipc_client.py`** — 文件 IPC 桥接 Python 3.10+ 与 RenderDoc 内置 Python 3.6
- **`rd_wrapper.py`** — RenderDoc API 直连封装（备用方案）
- **扩展 `__init__.py`** — 在 RenderDoc 内部运行，执行 GPU 命令，通过 IPC 返回结果

## 注意事项

- **多 API 支持**：D3D11 ✅ 和 Vulkan/ANGLE ✅ 已测试通过。D3D12 和 OpenGL 也应兼容（已包含兼容性 fallback）
- **Tessellation 着色器**：完整支持 Hull/Domain 着色器阶段（D3D11/D3D12）
- 支持**同时加载多个截帧**——加载多个后可随时切换
- 所有资源 ID 都是数字整型，方便在不同工具间传递
- 纹理导出支持 PNG、JPG、BMP、TGA、HDR、EXR、DDS 格式
- 着色器调试返回逐步变量追踪（限制为 50 步以控制输出大小）
- 缓冲区数据同时以十六进制和 Base64 格式返回
- 服务器通过**文件 IPC** 与 RenderDoc 通信——无 Python 版本冲突
- 着色器逆向还原会尝试所有可用的反汇编目标，包括高级语言（HLSL/GLSL）和低级格式（DXBC/SPIR-V/GCN ISA）
- 贴图角色推断基于着色器变量命名约定和纹理格式分析，覆盖主流游戏引擎的命名习惯
- **模型导出质量提升**（v1.5.0）：DX11 左手坐标系 → 右手坐标系自动转换（X 轴翻转 + 缠绕方向反转）、`baseVertex` + `indexOffset` 正确偏移、索引重映射精确提取 DrawCall 顶点、压缩编码法线自动检测与丢弃（让导入工具重算）、UV 翻转可控

## 许可证

MIT
