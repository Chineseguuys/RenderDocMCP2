# RenderDoc 分析详细工作流参考

## 1. DrawCall 识别技巧

### 1.1 通过缩略图差分法识别

最可靠的识别方式是比较**相邻 DrawCall** 的 RT 缩略图差异：

```
EID N-1 的缩略图：只有脸
EID N 的缩略图：脸 + 头发出现了
→ EID N 就是头发的 DrawCall
```

**操作步骤**:
1. 对主 Colour Pass 范围执行 `identify_drawcalls`，保存缩略图
2. 按 Event ID 顺序查看缩略图，找到目标部件**首次出现**的帧
3. 同一 shader 组内的多个 DrawCall 通常属于同一部件的不同网格分组

### 1.2 辅助识别手段

| 方法 | 工具 | 适用场景 |
|------|------|---------|
| 按 shader 查找 | `find_draws_by_shader` | 已知 shader ID 时查找所有使用者 |
| 按纹理查找 | `find_draws_by_texture` | 已知纹理名时查找所有使用者 |
| 面数判断 | `identify_drawcalls` 输出 | 辅助参考，**不能作为唯一依据** |
| 屏幕 bbox | `identify_drawcalls` 输出 | 判断物体在屏幕上的位置 |

## 2. Shader 逆向精确性指南

### 2.1 SPIR-V 翻译规则

每条 SPIR-V 指令必须有对应的 GLSL/HLSL 代码，不允许省略或合并：

| SPIR-V 操作 | GLSL 等价 | 注意事项 |
|-------------|----------|---------|
| `Dot(a, b)` | `dot(a, b)` | 确认操作数维度 |
| `GLSL.std.450::FClamp(x, 0, 1)` | `clamp(x, 0.0, 1.0)` | 可用 saturate |
| `GLSL.std.450::FMax(x, y)` | `max(x, y)` | — |
| `GLSL.std.450::FMin(x, y)` | `min(x, y)` | — |
| `GLSL.std.450::InverseSqrt(x)` | `inversesqrt(x)` / `rsqrt(x)` | — |
| `GLSL.std.450::Sqrt(x)` | `sqrt(x)` | — |
| `GLSL.std.450::FAbs(x)` | `abs(x)` | — |
| `GLSL.std.450::Floor(x)` | `floor(x)` | — |
| `GLSL.std.450::Round(x)` | `round(x)` | — |
| `ImageSampleImplicitLod` | `texture()` / `SAMPLE_TEXTURE2D()` | 确认 UV 来源 |
| `ImageSampleDrefExplicitLod` | `texture(shadow, vec3(uv, ref))` | 深度比较采样 |
| `Kill()` | `discard` / `clip()` | Alpha Test |
| `Select(cond, a, b)` | `cond ? a : b` | — |
| `Bitcast(int → uint)` | `asuint()` / `floatBitsToInt()` | 保持位模式 |
| `CompositeConstruct` | 向量构造 `float3(x, y, z)` | — |
| `SpecId(N)` | 特化常量 | Unity 中改为 uniform 或 #define |

### 2.2 CBuffer 布局提取

从 SPIR-V 的 `[[Offset(N)]]` 注解精确提取每个字段的字节偏移：

```
struct _158 : [[Block]] {
  int _child0 : [[Offset(0)]];      // → offset 0
  float3 _child1 : [[Offset(16)]];  // → offset 16 (注意 16 字节对齐)
  float4 _child2 : [[Offset(32)]];  // → offset 32
  ...
}
```

**关键规则**:
- `float` = 4 bytes, `vec2` = 8 bytes, `vec3` = 12 bytes (但对齐到 16), `vec4` = 16 bytes
- 数组 stride 从 `[[ArrayStride(N)]]` 读取
- 实际运行时值从 `reverse_shader` 的 `cbufferValues` 或 `export_drawcall` 的 `summary.json` 获取

### 2.3 常量值提取

SPIR-V 常量池中的所有浮点数必须精确保留，不要"简化"：

```
// SPIR-V 常量池
0.3053  → sRGB 近似系数（不是 0.3 也不是 1/3）
0.6822  → sRGB 近似系数（不是 0.7）
0.0125  → sRGB 近似偏移
0.3183  → 1/π（不要写成 0.318 或 1.0/3.14159）
0.0079  → 最小粗糙度下限（不是 0.008 也不是 0.01）
```

在生成的代码中注释每个魔法数字的来源。

### 2.4 控制流还原

SPIR-V 的 if/else/while 结构必须精确还原：

- **条件分支**: `Select` + `Branch` → `if/else`
- **循环**: `LoopMerge` + `BranchConditional` → `while/for`
- **特殊模式**: 多光源循环通常是 `while(index < maxLights)` + `lightMask & lightFlags` 检查

## 3. Unity Shader 转换模板

### 3.1 ShaderLab 骨架

```hlsl
Shader "Custom/<ShaderName>"
{
    Properties
    {
        [Header(Textures)]
        _MainTex ("Albedo", 2D) = "white" {}
        // ... 其他纹理

        [Header(Material)]
        _Param1 ("参数1", Range(0, 1)) = 0.5
        // ... 其他参数
    }

    SubShader
    {
        Tags { "RenderType"="<Opaque|TransparentCutout>" "Queue"="<Geometry|AlphaTest>" "RenderPipeline"="UniversalPipeline" }

        Pass
        {
            Name "ForwardLit"
            Tags { "LightMode" = "UniversalForward" }
            // Cull/ZWrite/ZTest 从 get_pipeline_state 读取
            HLSLPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #pragma multi_compile _ _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE
            #pragma multi_compile _ _ADDITIONAL_LIGHTS
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"
            // ... shader 代码
            ENDHLSL
        }

        // ShadowCaster Pass（如果有 Alpha Test）
        Pass { Name "ShadowCaster" Tags { "LightMode"="ShadowCaster" } ... }

        // DepthOnly Pass
        Pass { Name "DepthOnly" Tags { "LightMode"="DepthOnly" } ... }
    }
    FallBack "Universal Render Pipeline/Lit"
}
```

### 3.2 API 适配对照

| 原始渲染 | Unity URP 适配 |
|---------|---------------|
| 手写 PCF 阴影采样 | `TransformWorldToShadowCoord` + `GetMainLight(shadowCoord)` |
| 手写光照循环 `for(i=0; i<maxLights; i++)` | `GetAdditionalLightsCount()` + `GetAdditionalLight(i, worldPos)` |
| 自定义环境贴图投影 | Unity Reflection Probe 自动处理 |
| `gl_FragCoord` 用于 dithering | URP 后处理链替代 |
| 特化常量 `SpecId(N)` | `#pragma shader_feature` 或 uniform |

### 3.3 纹理采样适配

```hlsl
// GLSL (原始)
layout(set=2, binding=0) uniform sampler2D u_Tex;
vec4 col = texture(u_Tex, uv);

// Unity HLSL (转换后)
TEXTURE2D(_Tex);  SAMPLER(sampler_Tex);
float4 col = SAMPLE_TEXTURE2D(_Tex, sampler_Tex, uv);
```

## 4. 性能分析模板

### 4.1 GPU 计数器 ID 参考

| ID | 名称 | 含义 |
|----|------|------|
| 1 | GPU Duration | DrawCall GPU 耗时（秒） |
| 2 | Input Vertices Read | 输入顶点数 |
| 3 | Input Primitives | 输入图元数 |
| 5 | Rasterizer Invocations | 光栅化器调用次数 |
| 6 | Rasterized Primitives | 实际光栅化的图元数 |
| 7 | Samples Passed | 通过深度/模板测试的采样点 |
| 8 | VS Invocations | 顶点着色器调用次数 |
| 12 | PS Invocations | 像素着色器调用次数 |

### 4.2 性能瓶颈判断

| 指标 | VS-bound | PS-bound | 带宽限制 |
|------|----------|----------|---------|
| 症状 | 高面数低覆盖 | 低面数高覆盖 | 大纹理频繁采样 |
| GPU Duration/三角面 | 高 | 低 | — |
| VS Invocations | 很高 | 正常 | — |
| PS Invocations | 低 | 很高 | — |
| 优化方向 | LOD / 减面 | 简化 shader / 降分辨率 | 纹理压缩 / mipmap |

### 4.3 移动端预估倍率

移动端 GPU 性能通常是桌面端的 1/5 ~ 1/20，粗略预估：

| 平台 | 相对 PC 性能 | 预估倍率 |
|------|-------------|---------|
| 旗舰 (Snapdragon 8 Gen 3 / A17 Pro) | ~1/5 | ×4~6 |
| 中端 (Snapdragon 7 Gen 1 / A15) | ~1/10 | ×8~12 |
| 低端 (Snapdragon 680 / A13) | ~1/20 | ×15~25 |

## 5. 文档生成模板

完整文档应包含以下章节：

1. **目录结构** — 列出所有输出文件
2. **纹理资产** — 每张贴图：分辨率、资源ID、通道用途、Unity导入设置、Shader使用方式、内存预算
3. **模型资产** — 网格统计、顶点格式、UV通道、骨骼绑定、导入设置
4. **Shader使用** — 参数面板分组、渲染管线配置
5. **渲染耗时** — GPU Duration、帧预算占比、瓶颈分析、优化建议
6. **快速上手** — 步骤式操作指南
7. **已知限制** — 与原始渲染的差异和解决方案
