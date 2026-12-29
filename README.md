# TA-Learning（技术美术学习仓库）

技术美术（Technical Artist）学习记录与代码实践：连接美术与程序，覆盖图形学基础、Shader 与实时渲染、Unity / Unreal 渲染管线、DCC 工具开发与美术资产管线。

## 📚 学习路线（Roadmap）

### 1. 数学与图形学基础
- [ ] 线性代数：向量、矩阵、坐标空间变换（模型 / 视图 / 投影 / 齐次裁剪空间）
- [ ] 着色数学：点积与法线、半角向量、反射 / 折射、菲涅尔（Fresnel）
- [ ] 渲染管线：图元装配、光栅化、深度测试、模板缓冲、混合（Blend）
- [ ] 光照模型：Lambert / Half-Lambert、Blinn-Phong、PBR（GGX 高光 + Smith 几何 + Schlick 菲涅尔）

### 2. Shader 与材质表现
- [ ] Shader 语法：HLSL / ShaderLab（Unity）或 GLSL，Surface / Fragment / Vertex Shader
- [ ] 常见效果：UV 流动与极坐标、溶解（噪声 + 步进）、边缘光（Rim Light）、描边（外扩 / 后处理）
- [ ] 贴图采样进阶：法线贴图切线空间变换、MatCap、Detail 叠加、屏幕空间 UV 折射
- [ ] 高级渲染：深度差（软粒子 / 水深）、屏幕后处理（Bloom / 色调映射 / 风格化滤镜）、阴影与自定义阴影投射

### 3. 引擎与渲染管线
- [ ] **Unity URP**：Shader Graph、URP Renderer Feature、自定义 Pass（C# ScriptableRenderPass）
- [ ] **Unity 内置管线 / HDRP**：前向渲染与多 Pass 灯光、Decal 贴花系统
- [ ] **Unreal Engine**：材质编辑器、Material Parameter Collection、Niagara 特效与蓝图通信
- [ ] 性能优化：SetPass Call / Draw Call 合批（SRP Batcher / GPU Instancing / Static Batching）、FillRate 与带宽、LOD 与剔除

### 4. DCC 与工具链开发（Python）
- [ ] Python 基础与面向对象，熟悉常用标准库与正则
- [ ] **Maya**：`maya.cmds` / OpenMaya API、骨骼绑定辅助脚本、批量重命名与导出工具
- [ ] **Blender**：`bpy` API、自定义插件（Add-on）与面板开发、资产检查脚本
- [ ] **美术管线**：FBX 导入导出规范、贴图命名与压缩规范、P4 / Git LFS 版本管理、CI 自动化资源校验

### 5. 特效、程序化与综合项目
- [ ] 粒子系统（Unity VFX Graph / Shuriken、Unreal Niagara）与材质联动
- [ ] 程序化生成：Houdini 基础、SDF 建模与 Raymarching、程序化噪声
- [ ] 综合 Demo：完整角色卡通渲染方案（三渲二：Ramp 阴影 + 描边 + 高光形状化 + 面部 SDF 阴影）

## 📁 目录结构规划

| 目录 | 内容说明 |
| :--- | :--- |
| `01-graphics-math/` | 图形学数学推导笔记、公式速查与可视化脚本 |
| `02-shaders/` | Shader 练习（基础光照、溶解、描边、卡通渲染、屏幕后处理等） |
| `03-unity-pipeline/` | URP 自定义渲染 Pass、Renderer Feature 与工具脚本 |
| `04-dcc-tools/` | Maya / Blender Python 工具脚本与插件 |
| `05-houdini-procedural/` | Houdini 程序化建模与资产导出实验 |
| `notes/` | 学习笔记、踩坑记录与参考资料整理 |

## 🛠️ 常用工具

- 引擎：Unity（URP）、Unreal Engine 5
- DCC：Blender、Autodesk Maya、Substance 3D Painter / Designer、Houdini
- 调试与性能分析：RenderDoc、Frame Debugger、PIX / Nsight Graphics
- 开发环境：VS Code / Rider、Python 3、Git + Git LFS

## 🔗 推荐学习资源

- **《Real-Time Rendering》**（实时渲染圣经，官网 realtimerendering.com）
- **《GPU Gems》系列**（NVIDIA 官方免费在线阅读）
- **《Shader 入门精要》**（Unity Shader 经典入门）
- **LearnOpenGL**（图形学管线与光照实践）
- **Catlike Coding**（Unity C# 与渲染进阶教程）
- 各引擎官方文档：Unity Manual / Scriptable Render Pipeline、Unreal Engine Documentation

---
> 持续更新学习笔记与可运行的示例代码。每个示例尽量附带：效果截图、实现原理说明与性能开销分析。
# TA-Learning
技术美术（Technical Art）学习仓库：Shader 与渲染、图形学基础、DCC 工具开发与美术管线实践
