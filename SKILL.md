---
name: product-image-expansion-scene-generation
description: Plan, configure, and review product-image canvas expansion and marketing-scene generation using PicPilot's SDXL Generation and SDXL Outpainting capabilities. Use when the user wants to adapt an existing product image to a wider or taller aspect ratio, add surrounding lifestyle or studio context, generate scene concepts or background candidates, or prepare channel-specific product visuals while preserving the real product subject. Requires a source image for outpainting and access to a running PicPilot service.
---

# 商品图片扩展与场景生成

使用 PicPilot 的 SDXL Generation 生成场景方向或背景候选，并使用 SDXL Outpainting 扩展已有商品图片的画布，为商品补充与原图匹配的摄影棚、生活方式或营销场景。

## 边界

- 默认保留已有商品主体，只扩展商品周围的画布和场景。
- SDXL 纯文本生成只用于场景概念、背景候选或不要求商品真实性的视觉草案。
- 不把 AI 重新生成的商品外观当作真实商品图。
- 商品结构、颜色、材质、Logo、包装文字、规格和数量不得被擅自改变。
- 局部遮罩修复属于“商品图片局部编辑” Skill。
- 图片转视频属于“商品图片转营销视频” Skill。
- 不自行部署 PicPilot；生成前确认用户已有可访问的服务和 GPU 环境。

## 选择执行模式

### 模式 A：扩展已有商品图

适用于：

- 将方图扩展为横图或竖图；
- 为商品周围补充背景和留白；
- 将摄影棚背景延展到新的画布；
- 为广告文案预留安全区域。

使用 SDXL Outpainting，并将真实商品主体保留在原始画面区域。

### 模式 B：生成场景方向

适用于：

- 生成摄影棚、家居、户外或节日场景候选；
- 探索背景配色、光线和道具组合；
- 为后续拍摄或扩图提供视觉参考。

使用 SDXL Generation。输出必须标记为“AI 场景候选”，不能作为真实商品外观证据。

### 模式 C：场景候选辅助扩图

先使用 SDXL Generation 确定场景方向，再将选定方向改写为 Outpainting Prompt，扩展真实商品原图。最终仍以保留原商品主体的扩图结果为交付物。

## 收集输入

开始前确认：

- 执行模式；
- 原始商品图片，模式 A/C 必填；
- 商品名称、规格和真实外观说明；
- 目标渠道和目标宽高比；
- 画布尺寸；
- 商品在画布中的对齐位置；
- 需要扩展的方向；
- 场景主题、环境、时间、光线和道具；
- 必须保留的商品特征；
- 禁止出现的内容；
- 文案安全区或留白位置；
- PicPilot 服务地址；
- 可选生成参数。

如果目标渠道、宽高比或商品保留项不明确，先要求补充，不自行决定。

## 执行流程

1. 核对原图使用权限、商品真实性和目标渠道。
2. 确定执行模式及最终交付物。
3. 记录商品主体边界、Logo、文字、颜色、材质、阴影和必须保留的细节。
4. 根据渠道选择目标尺寸、宽高比和安全区。
5. 确定商品在新画布中的对齐方式和扩展方向。
6. 编写场景 Prompt，明确环境、背景、光线、道具、构图和禁止项。
7. 需要场景探索时，先使用 SDXL Generation 生成候选方向。
8. 使用 SDXL Outpainting 提交原图、目标尺寸、对齐、重叠和扩展方向参数。
9. 保存 Prompt、参数、输出结果和处理耗时。
10. 对比原图与结果，重点检查原始商品区域是否被改变。
11. 检查扩展区域的边缘、透视、光影、纹理、道具尺度和安全区。
12. 不合格时，优先调整画布布局、重叠区域和 Prompt。
13. 人工选择最终版本，并记录适用渠道与修改说明。

接口、参数和记录格式见 [references/usage-guide.md](references/usage-guide.md)。

## Outpainting Prompt 模板

```text
扩展原图周围的画布，保留原始商品主体及原始画面区域不变。

目标场景：
{{scene}}

环境与背景：
{{environment}}

光线与氛围：
{{lighting}}

可使用的道具：
{{props}}

构图与留白：
{{composition}}

必须保持不变：
- 商品形状、结构、颜色、材质和比例；
- 商品 Logo、标签、包装文字、规格和数量；
- 原图中的商品边缘、相机角度和主要光影；
- {{required_details}}

禁止出现：
- 额外商品、重复结构或不存在的配件；
- 虚构文字、认证、功能或使用效果；
- 遮挡商品主体的道具；
- 不合理的反射、阴影、透视和比例；
- {{forbidden_content}}
```

## SDXL 场景候选 Prompt 模板

```text
生成一个不包含具体品牌商品的电商摄影场景参考。

场景主题：{{scene}}
背景材质与颜色：{{background}}
光线：{{lighting}}
道具：{{props}}
相机角度与构图：{{composition}}
目标渠道与宽高比：{{channel_ratio}}
需要预留的文案区域：{{safe_area}}

不要生成品牌 Logo、包装文字、认证标识或具体商品细节。
输出只作为背景和构图参考。
```

## 输出

每个任务至少输出：

- 执行模式与任务说明；
- 原图和商品保留项；
- 目标尺寸、宽高比、对齐和扩展方向；
- 最终 Prompt 与负面 Prompt；
- 生成参数记录；
- 场景候选或扩图候选；
- 原图与结果对比检查；
- 渠道适配和安全区检查；
- 人工验收结论；
- 最终图片和使用说明。

## 质量检查

- [ ] 原图具有使用权限
- [ ] 商品主体与原图保持一致
- [ ] Logo、文字、包装和规格没有被修改或虚构
- [ ] 新画布尺寸与目标渠道一致
- [ ] 商品位置、比例和安全区符合构图要求
- [ ] 原图与扩展区域衔接自然
- [ ] 光线、阴影、透视、景深和纹理一致
- [ ] 道具尺寸合理且没有遮挡商品
- [ ] 没有新增虚假功能、效果、认证或配件
- [ ] AI 场景候选已明确标记
- [ ] 最终结果经过人工审核

完整检查表见 [references/quality-checklist.md](references/quality-checklist.md)。

## 异常处理

| 异常 | 处理 |
|---|---|
| 原商品区域被改变 | 检查画布缩放和重叠设置，减少对原图区域的生成影响 |
| 扩展边缘明显 | 调整 overlap percentage，补充背景材质和光线描述 |
| 商品比例异常 | 核对 resize option、alignment 和目标尺寸 |
| 场景与商品不协调 | 收紧场景主题、色彩、光源和道具要求 |
| 道具遮挡商品 | 在 Prompt 中明确主体优先与禁用区域 |
| Logo 或文字变形 | 不让生成区域覆盖原始文字，必要时人工后期修复 |
| 接口字段或返回不一致 | 以当前 `api/picpilot.py` 注册路径和服务实际响应为准 |
| GPU 或服务失败 | 检查服务状态、显存、输入尺寸、Base64 和存储配置 |
| 结果可能误导消费者 | 停止发布，恢复真实商品信息并人工复核 |

## 最小验证

使用同一张真实商品图完成三个渠道版本：

1. 方图扩展为横版广告图；
2. 方图扩展为竖版内容图；
3. 保持原比例，只增加一侧文案留白。

验证通过需要满足：

- 三个任务均能返回结果；
- 原始商品主体基本保持一致；
- 扩展区域与原图自然衔接；
- 安全区和主体位置符合渠道要求；
- 没有虚构商品属性；
- Prompt 与参数记录可用于复现和返工。

## 来源

- 工具来源：[VikramxD/PicPilot](https://github.com/VikramxD/PicPilot)。
- 来源能力、许可证、运行限制和 ThinkAI 整理边界见 [references/source-and-scope.md](references/source-and-scope.md)。
