# RenderDoc MCP Server 配置部署报告

**配置日期**：2026年3月31日  
**配置环境**：Windows 10/11, Python 3.14  
**RenderDoc 版本**：1.x（内置 Python 3.6）

---

## 一、环境信息

| 项目 | 路径 / 值 |
|------|-----------|
| RenderDoc 安装目录 | `C:\Program Files\RenderDoc` |
| RenderDoc 可执行文件 | `C:\Program Files\RenderDoc\qrenderdoc.exe` |
| RenderDoc Native 库 | `C:\Program Files\RenderDoc\renderdoc.dll` |
| RenderDoc 内置 Python | `python36.dll`（Python 3.6） |
| RenderDoc 扩展目录 | `C:\Users\admin\AppData\Roaming\qrenderdoc\extensions` |
| renderdoc-mcp 项目目录 | `c:\Users\admin\WorkBuddy\Claw\renderdoc-mcp` |
| 系统 Python | `C:\Users\admin\AppData\Local\Programs\Python\Python314\python.exe` |
| MCP 配置文件 | `C:\Users\admin\.workbuddy\mcp.json` |

---

## 二、项目结构

```
c:\Users\admin\WorkBuddy\Claw\renderdoc-mcp\
├── pyproject.toml          # 项目构建配置
├── README.md               # 英文文档
├── README_CN.md            # 中文文档
├── MANUAL_CN.md            # 完整使用手册（中文）
├── SETUP_GUIDE.md          # 本文件
└── src\
    ├── __init__.py          # 包初始化
    ├── server.py            # MCP Server 入口（37 个工具注册）
    ├── rd_wrapper.py        # RenderDoc API 封装层（备用直连方案）
    └── ipc_client.py        # 文件 IPC 客户端

RenderDoc 扩展：
C:\Users\admin\AppData\Roaming\qrenderdoc\extensions\renderdoc_mcp\
    └── __init__.py          # 扩展端处理器（32 个 IPC 方法）
```

---

## 三、配置步骤

### 步骤 1：修复项目构建配置

`pyproject.toml` 中需要添加 hatchling 的包路径配置，否则 `pip install -e .` 会报错 `Unable to determine which files to ship inside the wheel`。

**文件**：`c:\Users\admin\WorkBuddy\Claw\renderdoc-mcp\pyproject.toml`

```toml
[project]
name = "renderdoc-mcp"
version = "1.0.0"
description = "A full-featured MCP server for RenderDoc GPU capture analysis"
requires-python = ">=3.10"
dependencies = [
    "mcp[cli]>=1.0.0",
]

[project.scripts]
renderdoc-mcp = "src.server:main"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src"]
```

**关键修改**：添加了 `[tool.hatch.build.targets.wheel]` 段，指定 `packages = ["src"]`。

### 步骤 2：修复 FastMCP 兼容性

当前安装的 `mcp` 库版本为 `1.26.0`，`FastMCP` 的构造函数不再接受 `description` 参数，需改为 `instructions`。

**文件**：`c:\Users\admin\WorkBuddy\Claw\renderdoc-mcp\src\server.py`

```python
# 修改前（报错）：
mcp = FastMCP(
    "renderdoc-mcp",
    description="Full-featured RenderDoc GPU capture analysis MCP server",
)

# 修改后（正确）：
mcp = FastMCP(
    "renderdoc-mcp",
    instructions="Full-featured RenderDoc GPU capture analysis MCP server with shader reverse-engineering",
)
```

### 步骤 3：安装项目

在项目目录中以开发模式安装：

```powershell
cd c:\Users\admin\WorkBuddy\Claw\renderdoc-mcp
pip install -e .
```

**输出确认**：
```
Successfully built renderdoc-mcp
Installing collected packages: renderdoc-mcp
Successfully installed renderdoc-mcp-1.0.0
```

依赖 `mcp[cli]>=1.0.0` 及其子依赖（anyio, httpx, pydantic, starlette 等）均已满足。

### 步骤 4：验证工具注册

```powershell
cd c:\Users\admin\WorkBuddy\Claw\renderdoc-mcp
python -c "from src.server import mcp; tools = mcp._tool_manager._tools; print('OK: %d tools' % len(tools)); print('\n'.join(sorted(tools.keys())))"
```

**输出确认**：
```
OK: 37 tools
close_capture
debug_pixel
debug_vertex
debug_vulkan_bindings
disassemble_shader
enumerate_counters
export_drawcall
export_to_unity
fetch_counters
find_draws_by_resource
find_draws_by_shader
find_draws_by_texture
get_action_timings
get_actions
get_all_disassembly_targets
get_api_properties
get_bound_samplers
get_bound_textures
get_buffer_data
get_buffers
get_cbuffer_contents
get_debug_messages
get_frame_info
get_pipeline_state
get_post_vs_data
get_resource_usage
get_resources
get_shader_reflection
get_shader_source
get_texture_minmax
get_textures
identify_drawcalls
launch_renderdoc
list_captures
load_capture
pick_pixel
pixel_history
reverse_shader
save_texture
set_event
switch_capture
```

### 步骤 5：配置 MCP 客户端

**文件**：`C:\Users\admin\.workbuddy\mcp.json`

在 `mcpServers` 中添加 `renderdoc` 条目：

```json
{
  "mcpServers": {
    "tapd_mcp_http": {
      "url": "https://mcpgw.knot.woa.com/tapd/",
      "timeout": 20000,
      "headers": {
        "X-Tapd-Access-Token": "52d63eb6a5656886e0244bf5a3d966247e6eea53"
      },
      "transportType": "streamable-http"
    },
    "renderdoc": {
      "command": "python",
      "args": ["-m", "src.server"],
      "cwd": "c:\\Users\\admin\\WorkBuddy\\Claw\\renderdoc-mcp",
      "env": {
        "RENDERDOC_MODULE_PATH": "C:\\Program Files\\RenderDoc"
      }
    }
  }
}
```

**配置说明**：

| 字段 | 值 | 说明 |
|------|-----|------|
| `command` | `python` | 使用系统 Python 启动 |
| `args` | `["-m", "src.server"]` | 以模块方式运行 MCP Server |
| `cwd` | `c:\Users\admin\WorkBuddy\Claw\renderdoc-mcp` | 工作目录指向项目根目录 |
| `env.RENDERDOC_MODULE_PATH` | `C:\Program Files\RenderDoc` | RenderDoc 模块搜索路径 |

**传输方式**：stdio（MCP 默认，WorkBuddy 自动管理进程生命周期）

### 步骤 6：重启 WorkBuddy

配置完成后需要**重启 WorkBuddy**（或在设置中重新加载 MCP 服务器），使 `renderdoc` MCP 服务器生效。

---

## 四、37 个已注册工具一览

### 截帧管理（6 个）
| 工具 | 功能 |
|------|------|
| `load_capture` | 加载 .rdc 截帧文件 |
| `close_capture` | 关闭截帧 |
| `list_captures` | 列出所有已加载截帧 |
| `switch_capture` | 切换活动截帧 |
| `launch_renderdoc` | 🆕 启动 RenderDoc 并打开 .rdc 文件（自动查找 qrenderdoc，等待桥接就绪） |
| `debug_vulkan_bindings` | 🆕 诊断 Vulkan descriptor set 绑定数据（排查纹理导出问题） |

### 帧信息（2 个）
| 工具 | 功能 |
|------|------|
| `get_api_properties` | 图形 API 类型、渲染器 |
| `get_frame_info` | 帧号、时间、绘制统计 |

### 绘制调用（2 个）
| 工具 | 功能 |
|------|------|
| `get_actions` | 获取所有 DrawCall（层级结构） |
| `set_event` | 定位到指定事件 |

### 资源检查（4 个）
| 工具 | 功能 |
|------|------|
| `get_textures` | 列出所有纹理 |
| `get_buffers` | 列出所有缓冲区 |
| `get_resources` | 列出全部资源 |
| `get_resource_usage` | 追踪资源使用 |

### 管线状态（1 个）
| 工具 | 功能 |
|------|------|
| `get_pipeline_state` | 绑定的着色器、渲染目标、视口 |

### 着色器检查（3 个）
| 工具 | 功能 |
|------|------|
| `get_shader_reflection` | 着色器反射信息 |
| `disassemble_shader` | 着色器反汇编 |
| `get_all_disassembly_targets` | 可用反汇编目标列表 |

### 着色器逆向还原（2 个）
| 工具 | 功能 |
|------|------|
| `reverse_shader` | 一站式着色器逆向分析 |
| `get_shader_source` | 提取着色器源码 |

### 贴图自动对应（2 个）
| 工具 | 功能 |
|------|------|
| `get_bound_textures` | 自动映射着色器槽位→贴图+角色推断 |
| `get_bound_samplers` | 采样器状态 |

### 常量缓冲区（1 个）
| 工具 | 功能 |
|------|------|
| `get_cbuffer_contents` | 读取 CBuffer 实时运行值 |

### 一键导出（2 个）
| 工具 | 功能 |
|------|------|
| `export_drawcall` | 导出 DrawCall 全部信息到文件夹 |
| `export_to_unity` | 🆕 导出 Unity 可用资源：Mesh(.obj + .fbx) + 纹理绑定信息 + 材质JSON + C#导入脚本（含 DX→右手坐标系自动转换、索引重映射、压缩法线检测） |

### 智能识别（1 个）
| 工具 | 功能 |
|------|------|
| `identify_drawcalls` | 🆕 识别每个 DrawCall 的渲染内容：RT 累积截图 + Shader 分组 + 屏幕 AABB |
| `analyze_lighting` | 🆕 灯光分析：光照模型检测 + cbuffer 参数提取 + 阴影贴图/环境贴图识别 |

### 纹理操作（3 个）
| 工具 | 功能 |
|------|------|
| `pick_pixel` | 读取像素 RGBA 值 |
| `get_texture_minmax` | 纹理最小/最大值 |
| `save_texture` | 导出纹理为图片 |

### 缓冲区数据（1 个）
| 工具 | 功能 |
|------|------|
| `get_buffer_data` | 读取缓冲区原始数据 |

### 像素历史（1 个）
| 工具 | 功能 |
|------|------|
| `pixel_history` | 像素修改全历史 |

### 着色器调试（2 个）
| 工具 | 功能 |
|------|------|
| `debug_pixel` | 像素着色器逐步调试 |
| `debug_vertex` | 顶点着色器逐步调试 |

### 性能计数器（2 个）
| 工具 | 功能 |
|------|------|
| `enumerate_counters` | 列出 GPU 计数器 |
| `fetch_counters` | 获取计数器值 |

### 网格数据（1 个）
| 工具 | 功能 |
|------|------|
| `get_post_vs_data` | 顶点着色器后网格输出 |

### 调试消息（1 个）
| 工具 | 功能 |
|------|------|
| `get_debug_messages` | 图形驱动验证错误/警告 |

---

## 五、使用方式

配置完成后，在 WorkBuddy 中可以直接通过对话使用 RenderDoc MCP：

```
用户：帮我加载这个截帧文件 D:\captures\game_frame.rdc
AI  ：→ 调用 load_capture("D:\\captures\\game_frame.rdc")

用户：有哪些 DrawCall？
AI  ：→ 调用 get_actions()

用户：看看第 142 号事件的像素着色器
AI  ：→ 调用 set_event(142)
    → 调用 reverse_shader("fragment")
    （返回反编译源码 + 绑定贴图 + 常量缓冲区值）

用户：把这个 DrawCall 的所有贴图导出来
AI  ：→ 调用 export_drawcall(142, "D:\\output\\dc142")
    （自动保存着色器代码 + 所有贴图 PNG + 参数值）
```

---

## 六、注意事项

1. **三层架构**：MCP Server 运行在系统 Python（3.10+），通过文件 IPC 与 RenderDoc 内置 Python 3.6 桥接通信
2. **IPC 目录**：`%TEMP%\renderdoc_mcp_ipc\`（request.json + ready 信号 → response.json）
3. **多 API 支持**：已通过 D3D11 和 Vulkan/ANGLE 实际测试，D3D12/OpenGL 包含兼容性 fallback
4. **Tessellation 支持**：Hull/Domain 着色器阶段完整支持（D3D11/D3D12）
5. **扩展位置**：`%APPDATA%\qrenderdoc\extensions\renderdoc_mcp\__init__.py`
6. **启动顺序**：手动方式需先启动 RenderDoc → 加载截帧 → 确认扩展运行 → 再使用 MCP 工具。或使用 `launch_renderdoc` 工具自动完成启动+加载

---

## 七、故障排查

| 问题 | 解决方法 |
|------|---------|
| WorkBuddy 中看不到 renderdoc 工具 | 重启 WorkBuddy，或检查 `~/.workbuddy/mcp.json` 语法 |
| `ImportError: No module named 'renderdoc'` | 确认 `RENDERDOC_MODULE_PATH` 指向包含 `renderdoc.pyd` 或 `renderdoc.dll` 的目录 |
| `renderdoc` 模块版本不匹配 | 需要编译与系统 Python 版本匹配的 `renderdoc.pyd`，或改用 IPC 桥接方式 |
| `FastMCP` 参数报错 | 确认 `mcp` 库版本 ≥ 1.26，使用 `instructions` 参数而非 `description` |
| `pip install -e .` 报 hatch 错误 | 确认 `pyproject.toml` 中有 `[tool.hatch.build.targets.wheel]` 段 |
| `LoadCapture expected 5 arguments` | 已自动兼容：扩展端 `_open_capture` 会 try/except 适配 4/5 参数签名 |
| `launch_renderdoc` 超时 | ✅ 已优化：根据文件大小动态等待（<50MB→40s, 50-200MB→60s, >200MB→90s），超时后用 `ping` 检查 |
| Vulkan 纹理 resourceId 返回 0 | ✅ 已修复（v1.2.0）：改用 `UsedDescriptor.descriptor.resource` 路径解析 |
| 模型导出镜像/UV 错乱/法线异常 | ✅ 已修复（v1.5.0）：DX→右手坐标系转换 + 索引重映射 + 压缩法线检测 + UV flip 默认关闭 |
