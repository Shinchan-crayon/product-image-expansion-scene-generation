# 来源与能力边界

## 来源项目

- 项目：[VikramxD/PicPilot](https://github.com/VikramxD/PicPilot)
- 许可证：MIT License
- 对应能力：SDXL Generation、SDXL Outpainting
- 当前主服务路径：
  - `/api/v2/generate/sdxl`
  - `/api/v2/painting/sdxl_outpainting`

## 原项目提供的能力

PicPilot 的公开仓库说明和代码支持：

- 使用 SDXL 与 LoRA 从 Prompt 生成高质量图片；
- 使用 negative prompt、生成数量、推理步数和 guidance scale 控制生成；
- 使用 SDXL Outpainting 将已有图片扩展到目标宽度和高度；
- 设置原图缩放方式和自定义缩放比例；
- 设置原图在新画布中的对齐位置；
- 分别控制左、右、上、下是否扩展；
- 设置生成区域与原图的重叠比例；
- 返回 S3 URL 或 Base64 图片结果；
- 使用 Docker 启动服务；
- 项目说明建议使用高性能 GPU。

## ThinkAI 的整理

本 Skill 没有复制 PicPilot 代码，也不是 PicPilot 官方 Skill。

ThinkAI 完成了：

- 将 SDXL Generation 用于营销场景和背景方向探索；
- 将 SDXL Outpainting 用于保留真实商品主体的画布扩展；
- 定义横图、竖图、留白和渠道适配流程；
- 增加商品真实性、品牌文字、安全区和场景一致性检查；
- 增加 Prompt、参数、候选结果、人工验收和返工记录；
- 将局部遮罩编辑和图片转视频保留为其他独立 Skill。

## 不包含

- 自动部署 PicPilot 或提供 GPU；
- 局部遮罩修复；
- 图片转视频；
- 将 AI 生成的商品外观冒充真实商品；
- 未经授权使用商品、品牌、人物或场景素材；
- 虚构商品功能、认证、配件、包装或使用效果；
- 自动决定图片可以直接发布。

## 运行与数据注意事项

- PicPilot 的模型需要较强 GPU，生成速度和可用尺寸受显存影响。
- 当前 SDXL 服务代码显式使用 CUDA 设备，部署者应检查实际设备配置。
- 生成结果可以通过 S3 URL 或 Base64 返回；部署者应检查存储权限、有效期、隐私和清理策略。
- Outpainting 接口代码与部分测试示例存在路径或返回字段差异，实际执行应以当前部署的 `api/picpilot.py` 和实时接口响应为准。
- 商品图片属于商业素材时，应确认部署环境和外部存储满足内部数据要求。
