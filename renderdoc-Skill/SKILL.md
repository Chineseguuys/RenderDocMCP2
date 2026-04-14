---
name: renderdoc-analyzer
description: >
  RenderDoc 抓帧逆向分析 Skill。当用户需要打开 .rdc 抓帧文件、分析特定 DrawCall 的渲染方案、
  逆向着色器代码、导出贴图/模型/Shader 到 Unity 时，触发此 Skill。
  触发关键词包括："rdc"、"抓帧"、"截帧"、"RenderDoc"、"DrawCall"、"逆向shader"、
  "渲染分析"、"着色器分析"、"导出模型"、"导出贴图"、"shader逆向"。
  此 Skill 要求 RenderDoc MCP Bridge 已配置并可用。
---

# RenderDoc 抓帧逆向分析

## 概述

此 Skill 提供从 RenderDoc 抓帧文件（.rdc）进行渲染逆向工程的完整工作流，涵盖：
- 打开并浏览 .rdc 抓帧文件
- 识别和定位特定渲染部件的 DrawCall
- 逆向分析着色器（顶点 + 片元）
- 导出贴图、模型、Shader 为 Unity 可用资产
- 生成渲染耗时统计和完整使用文档

## 核心原则

### ⚠️ 人工决策优先

**严禁自行决定分析范围。** 必须由用户明确指定要分析的部件或范围：
- 如果用户说"分析头发"→ 只分析头发相关 DrawCall
- 如果用户说"分析全部"→ 分析所有 DrawCall
- 如果用户说"分析这个 DrawCall"→ 只分析指定的 Event ID
- **如果用户没有指定分析范围** → 主动询问用户要分析哪些部件，提供 DrawCall 列表供选择

### ⚠️ 基于证据判断

**严禁凭经验猜测。** 所有判断必须基于实际数据：
- 识别 DrawCall 内容必须通过缩略图对比，不能仅凭面数猜测
- Shader 逆向必须基于 SPIR-V/DXBC 反编译，不能凭渲染效果推测算法
- CBuffer 参数必须从反射数据精确提取 byte offset，不能假设布局
- 纹理用途必须通过查看实际贴图内容确认，不能仅凭 slot 名猜测

## 工作流

整个分析流程分为 6 个阶段。根据用户需求执行部分或全部阶段。

### 阶段 1：打开抓帧

1. 检查 RenderDoc 是否在运行（`ping`）
2. 如未运行，使用 `launch_renderdoc` 启动并加载 .rdc 文件
3. 如已运行，使用 `open_capture` 打开指定文件
4. 等待 bridge 就绪（大文件可能需要 60-90 秒）
5. 使用 `get_capture_status` 确认 API 类型（Vulkan/D3D11/D3D12/OpenGL）

### 阶段 2：帧概览与 DrawCall 识别

1. `get_frame_summary` 获取帧统计（总 DrawCall 数、Dispatch 数等）
2. `get_draw_calls` 获取渲染层级结构，识别主要 Render Pass
3. `identify_drawcalls` 生成每个 DrawCall 的 RT 缩略图：
   - 指定 `output_dir` 保存缩略图 PNG
   - 指定 `render_target` 为主色彩 RT 的资源 ID
   - 限定 `event_id_min`/`event_id_max` 到主渲染 Pass 范围
4. **查看缩略图**逐一比对，精确识别每个 DrawCall 渲染的内容（皮肤、头发、眼睛、装备等）
5. 将识别结果汇报给用户，**等待用户指定要深入分析的部件**

### 阶段 3：Shader 逆向分析

对用户指定的目标 DrawCall：

1. `reverse_shader` 获取片元着色器完整数据：
   - SPIR-V/DXBC 反编译
   - CBuffer 反射数据（精确 byte offset）
   - 绑定纹理列表（资源 ID、尺寸、推断角色）
   - 运行时 CBuffer 值
2. `reverse_shader` 获取顶点着色器数据
3. `get_pipeline_state` 获取完整管线状态（RT 格式、Viewport、混合模式、深度测试等）
4. `get_bound_textures` 确认纹理绑定的实际资源 ID
5. `export_drawcall` 导出完整 DrawCall 数据（所有平台反汇编 + 纹理 PNG + summary.json）
6. **查看导出的纹理图片**确认每张贴图的实际内容和用途

逆向代码时的精确性要求（详见 `references/workflow.md`）：
- 所有 helper 函数必须 1:1 从 SPIR-V/DXBC 指令翻译
- 所有魔法数字必须从常量池精确提取，注释来源
- CBuffer 布局必须精确到 byte offset
- 循环结构必须从控制流精确还原

### 阶段 4：Unity 资产导出

当用户要求导出到 Unity 时：

1. **创建输出目录结构**:
   ```
   <OutputName>/
   ├── <Name>.shader        # Unity ShaderLab + HLSL
   ├── Textures/            # 所有关联纹理
   └── Models/              # 网格模型 (.fbx/.obj)
   ```

2. **导出纹理** — 使用 `save_texture` 按实际资源 ID 导出每张贴图
   - 命名规则：`<Part>_<Role>.png`（如 `Hair_Albedo.png`）
   - 不导出 Shadow Map 和深度贴图（Unity 自有系统）

3. **导出模型** — 使用 `export_to_unity` 导出 .obj + .fbx
   - 如果目标部件有多个 DrawCall，每个 DrawCall 单独导出为一个 Part

4. **编写 Unity Shader** — 基于逆向的 GLSL/HLSL 精确转换为 ShaderLab 格式：
   - 保留所有原始算法（sRGB 近似、自定义 BRDF、Wrap Lighting 等）
   - 适配 Unity API：阴影系统、多光源 API、Reflection Probe
   - 所有 Helper 函数保持 1:1 一致
   - 包含 Forward Pass + ShadowCaster Pass + DepthOnly Pass
   - 所有参数暴露为 Properties 并分组

### 阶段 5：渲染耗时统计

1. `enumerate_counters` 检查可用的 GPU 性能计数器
2. `fetch_counters` 获取 GPU Duration（计数器 ID=1）和其他指标
3. 统计内容包括：
   - 目标 DrawCall 的 GPU Duration（µs）
   - 与同帧其他 DrawCall 的耗时对比
   - 整帧渲染预算占比
   - Shader 性能指标（VGPRs、二进制大小、纹理采样次数）
   - 移动端性能预估（如适用）
   - 优化建议

### 阶段 6：文档生成

生成完整使用文档，包含：
- 目录结构说明
- 每张纹理的通道用途、Unity 导入设置、Shader 中使用方式
- 模型网格统计和导入设置
- Shader 参数面板分组详解
- 渲染耗时统计数据
- 快速上手步骤
- 已知限制和与原始渲染的差异

## MCP 工具速查

| 工具 | 用途 | 阶段 |
|------|------|------|
| `ping` | 检查 RenderDoc 是否在线 | 1 |
| `launch_renderdoc` | 启动 RenderDoc 并加载 .rdc | 1 |
| `open_capture` | 在已运行的 RenderDoc 中打开文件 | 1 |
| `get_frame_summary` | 获取帧概览统计 | 2 |
| `get_draw_calls` | 获取 DrawCall 层级结构 | 2 |
| `identify_drawcalls` | 生成 DrawCall RT 缩略图 | 2 |
| `reverse_shader` | 逆向着色器（反编译+纹理+CBuffer） | 3 |
| `get_pipeline_state` | 获取完整管线状态 | 3 |
| `get_bound_textures` | 获取纹理绑定详情 | 3 |
| `export_drawcall` | 导出 DrawCall 完整数据 | 3 |
| `save_texture` | 按资源 ID 导出纹理为 PNG | 4 |
| `export_to_unity` | 导出网格为 .obj/.fbx | 4 |
| `get_texture_info` | 查看纹理元数据 | 3/4 |
| `enumerate_counters` | 列出可用 GPU 计数器 | 5 |
| `fetch_counters` | 获取 GPU 性能数据 | 5 |
| `find_draws_by_shader` | 按 shader 名查找 DrawCall | 2/3 |
| `find_draws_by_texture` | 按纹理名查找 DrawCall | 2/3 |

## SPIR-V → HLSL 类型映射参考

| GLSL (SPIR-V) | HLSL (Unity) |
|----------------|-------------|
| `vec2/vec3/vec4` | `float2/float3/float4` |
| `mat3/mat4` | `float3x3/float4x4` |
| `inversesqrt(x)` | `rsqrt(x)` |
| `clamp(x, 0, 1)` | `saturate(x)` |
| `texture(sampler, uv)` | `SAMPLE_TEXTURE2D(tex, samp, uv)` |
| `textureLod(sampler, uv, lod)` | `SAMPLE_TEXTURE2D_LOD(tex, samp, uv, lod)` |
| `discard` | `clip(value)` |
| `gl_FragCoord` | `SV_POSITION` (float4) |
| `mix(a, b, t)` | `lerp(a, b, t)` |
| `fract(x)` | `frac(x)` |
| `mod(x, y)` | `fmod(x, y)` |
| `layout(set=N, binding=M)` | `CBUFFER_START / TEXTURE2D` |

## 注意事项

- 在调用任何 MCP 工具前，先用 `mcp_get_tool_description` 获取该工具的参数 schema
- 大文件（>200MB）的 `launch_renderdoc` 超时时间最长 90 秒
- `identify_drawcalls` 需要指定正确的 `render_target` 资源 ID 才能生成有意义的缩略图
- `save_texture` 的 `resource_id` 是实际资源 ID（如 96980），不是 shader 变量名中的数字（如 res7）
- GPU 性能计数器在某些驱动/GPU 上可能不可用
- 逆向出的 Shader 移植到 Unity 时，阴影、环境贴图、多光源循环需要适配 URP/HDRP API
