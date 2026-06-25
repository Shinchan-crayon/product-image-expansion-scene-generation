# 商品图片扩展与场景生成

基于 PicPilot 的 SDXL Generation 与 SDXL Outpainting 能力，为商品图片扩展画布、补充营销场景，并适配横图、竖图和不同渠道比例。

## 适用场景

- 将方形商品图扩展为横版或竖版素材；
- 为商品周围补充摄影棚、家居或生活方式背景；
- 为广告标题和卖点文案预留安全区域；
- 生成背景、光线、道具和构图候选；
- 将选定场景方向应用到真实商品原图的外围扩展。

默认保留已有商品主体，只生成商品周围的场景。局部遮罩修复和图片转视频不在本 Skill 范围内。

## 安装

```bash
npx skills add https://github.com/Shinchan-crayon/product-image-expansion-scene-generation
```

## 使用示例

```text
请把这张方形商品图规划成 16:9 横版广告图，商品放在右侧，左侧预留文案区域，并为 PicPilot 编写 Outpainting Prompt。
```

```text
请为这款咖啡杯生成 3 个不包含具体商品外观的生活方式场景方向，再选一个方向用于扩展真实商品原图。
```

## 使用前提

- 模式 A/C 需要提供真实商品原图；
- 已部署或能够访问 PicPilot；
- 运行环境具备 PicPilot 所需的 GPU 资源；
- 原图具有合法使用权限；
- 最终结果由人工检查商品真实性、品牌规范和平台合规。

## 文件

- `SKILL.md`：模式选择、执行流程、Prompt 和验收规则；
- `references/source-and-scope.md`：来源能力、许可证和使用边界；
- `references/usage-guide.md`：接口参数、尺寸规划和任务记录模板；
- `references/quality-checklist.md`：商品一致性、场景质量和渠道适配检查表；
- `agents/openai.yaml`：Skill 展示元数据。

## 来源与整理

- 工具来源：[VikramxD/PicPilot](https://github.com/VikramxD/PicPilot)
- 上游项目许可：MIT License

本 Skill 基于 PicPilot 的公开 SDXL Generation 和 SDXL Outpainting 能力，由 ThinkAI 进行中文化、场景分离和流程封装。它不是 PicPilot 官方 Skill，未复制上游源代码。
