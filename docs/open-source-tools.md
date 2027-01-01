# 工图AI 可用开源工具清单（GitHub）

原则：偏向小商户、投资成本低。优先宽松协议（MIT / Apache-2.0），可商用；GPL/AGPL 类只做参考或独立进程调用，接入前核对协议。

## 1. 参数化建模（产品尺寸/结构 → 真模型）
- CadQuery（github.com/CadQuery/cadquery，约6.5k星）：Python 参数化 CAD，导出 STEP、DXF、STL、3MF。适合服务器端按尺寸参数生成模型。
- build123d（github.com/gumyr/build123d，约4.4k星，Apache-2.0）：CadQuery 同内核的现代 Python CAD 库，2D/3D，适合 3D 打印、CNC、激光切割类制造文件。
- OpenSCAD（约11k星，GPL）：脚本建模，适合简单几何产品；协议注意。
- FreeCAD（约34k星，LGPL-2.1）：完整参数化 CAD，可做工程图；体积大，适合后台批处理而非轻量网页。

## 2. 图纸导出（工厂能打开的格式）
- ezdxf（github.com/mozman/ezdxf，MIT）：生成/修改 DXF 图纸，支持多版本，drawing 插件可导出 PNG/PDF/SVG。这是把现有三视图升级为 DXF 的首选，轻量、零成本。
- CadQuery/build123d 自带 STEP/DXF/STL 导出：从参数模型直接出制造文件。

## 3. 文字 → CAD（AI 生成模型代码）
- TextoCAD（github.com/harisharandangi/textocad）：自然语言描述 → CadQuery/OpenSCAD 参数脚本，导出 STEP/STL/GLB/3MF，自带 AI key 本地跑。协议需核对。
- Text-to-CadQuery（github.com/Text-to-CadQuery/Text-to-CadQuery）：文本生成 CadQuery 的研究项目与数据集，适合借鉴提示词/生成方法。
- Vibe_CADing：LLM 写 CAD 代码、执行报错自动修复的 harness，适合借鉴重试机制。

## 4. 网页 3D 预览
- Three.js（MIT）：浏览器里旋转查看 STL/GLB 模型，小商家不用装软件。
- model-viewer（Apache-2.0）：一行标签嵌入 3D 模型预览，适合移动端。

## 5. 包装刀版/平面展开
- ezdxf 同样适用于包装展开图 DXF；配合 SVG 生成做刀版示意。

## 建议接入顺序（按赚钱速度）
1. ezdxf：图纸包新增 DXF 导出——工厂最认的格式，立刻提升付费理由。
2. Three.js/model-viewer：生成结果加 3D 旋转预览，提升演示效果。
3. build123d/CadQuery：常见品类（杯、瓶、盒、支架）参数模板 → STEP/STL，商家可直接打样。
4. TextoCAD 思路：AI 写参数脚本，逐步扩品类。

注：星数与协议为 2027-01-01 查询时数据，正式接入前逐项核对仓库 LICENSE。
