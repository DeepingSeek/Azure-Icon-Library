# Azure Icon Library

这个仓库是一个面向本人博客、教程和培训材料的图标资源与检索目录。

仓库中整理了用于 Azure 架构图、技术文章和教学讲义的官方产品图标，以及少量其他来源的品牌资源。内容按分类放置，并提供目录索引和短名称别名，方便在 Markdown、HTML、幻灯片或绘图脚本中复用。

> 本仓库不是 Microsoft 官方资源仓库，也未声称获得微软或任何第三方的品牌授权或背书。

## 仓库里有什么

| 路径 | 内容 |
|---|---|
| `icons/azure/` | 从 Microsoft Azure Public Service Icons V25 解压出的 721 个 SVG，按官方分类存放 |
| `icons/learn-ai-services/` | 9 个来自 Microsoft Learn / Azure AI Services 页面引用资源的 SVG |
| `icons/notionnext/` | NotionNext 的 Logo 和 favicon 等品牌资源 |
| `icons/office/` | Microsoft 365 应用图标（Teams、Word、Excel、PowerPoint、Outlook、SharePoint），48×48 SVG |
| `icons/github/` | GitHub 标识（github-mark.svg） |
| `terms/` | 随图标包提供的 Microsoft 使用条款与常见问题 PDF |
| `catalog.json` | 图标目录索引，共 730 条记录，包含相对路径、分类和服务名 |
| `aliases.json` | 常用短名到 SVG 文件的映射，供本地绘图脚本使用 |

## 来源说明

### Azure 官方图标

- 来源页面：[Azure icons \| Microsoft Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/icons/)
- 使用的图标包：Azure Public Service Icons V25
- 下载日期：2026-12-03
- 解压资源：`icons/azure/`

需要原始压缩包或当前更新后的图标包时，请前往上面的 Microsoft 官方页面下载，不要到第三方站点寻找该资源。

微软名称、Azure 名称、产品名称和图标版权与商标权均属于 Microsoft 及其关联方。

### Microsoft Learn AI 服务图标

`icons/learn-ai-services/` 中的图标来自 Microsoft Learn 页面
[What are AI services?](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)
所引用的官方 SVG。文件包括 Speech、Translator、Language、Vision、Custom Vision、Immersive Reader、Document Intelligence、Content Safety 和 Azure AI Search。

这些图标与 V25 压缩包中的对应资源可能来自同一体系，但并未逐个确认版本一致性；保存时保持独立目录，以便使用时能区分来源。

### Microsoft 365 应用图标

- 来源：Microsoft Fluent / Microsoft 365 品牌图标 CDN，文件名形如 `<应用>_48x1.svg`，资源版本 `fabric-cdn-prod_20251008.001`
- 下载日期：2026-12-14
- 文件：`icons/office/` 下的 `teams`、`word`、`excel`、`powerpoint`、`outlook`、`sharepoint`（`_48x1.svg`），别名见 `aliases.json`
- 商标与图标版权归 Microsoft 所有，使用须遵守上文“版权与使用边界”中的 Microsoft 条款；不得裁剪、变形，不得用于暗示认可

### GitHub 标识

- 来源：NotionNext 项目 `public/images/starter/github-mark.svg`（GitHub 官方标识的 SVG 形式），复制时间 2026-12-14
- 文件：`icons/github/github-mark.svg`，别名 `github`
- GitHub 标识的使用须遵守 GitHub 的 logo 使用指南；不要用于暗示与 GitHub 的合作或认可

### NotionNext 品牌资源

`icons/notionnext/` 中的资源来自本机已有的 NotionNext 项目，复制自其 `public/` 目录。

NotionNext 的名称、Logo 和品牌资源及相关权利归其相应权利人所有。本仓库仅保存原始风格的品牌文件，便于个人教程和技术演示使用，不表示任何隶属关系、认可或授权。

### 模型发布方标识（第三方图标包，仅外链，未入库）

模型目录页（[Azure AI Foundry 模型目录](https://ai.azure.com/catalog/models)）中的发布方标识以内嵌数据形式存在，没有可外链的图片地址，因此没有保存到本库。文档中实际引用的是第三方图标包 `@lobehub/icons-static-svg`，经 unpkg 分发：

- 平台：unpkg，包名 `@lobehub/icons-static-svg`，版本为 `latest`（会随发布变化）
- 官方仓库：[lobehub/lobe-icons](https://github.com/lobehub/lobe-icons)（LobeHub 组织，核对日期 2026-12-10）
- 图标目录：[icons/](https://unpkg.com/@lobehub/icons-static-svg@latest/icons/)（unpkg 目录列表，核对日期 2026-12-10，返回 `200`）
- 地址格式：`https://unpkg.com/@lobehub/icons-static-svg@latest/icons/<名称>.svg`
- 已使用的文件：`openai.svg`、`anthropic.svg`、`mistral.svg`、`moonshot.svg`、`deepseek-color.svg`、`xai.svg`、`microsoft-color.svg`、`azureai-color.svg`（Microsoft AI）、`fal-color.svg`
- 核对日期：2026-12-10，以上地址均返回 `200` 且类型为 `image/svg+xml`
- 这些标识的商标归各发布方所有，图标包并非发布方官方发布，使用前需自行确认授权。

需要新的发布方标识时，先到这个图标包的 `icons/` 目录查找，再回到文档中核对地址；不要从模型目录页的内嵌数据中取图。

## 版权与使用边界

本仓库中的素材属于不同权利来源。除明确标注外，不授予任何比来源许可更广的权利，也不将任何第三方版权或商标所有权转让给用户。

在发布文章、公开仓库、课程或商业培训材料前，请以 `terms/` 中的原始条款及 Microsoft 官方页面的最新说明为准。一般情况下，Microsoft 官方图标可用于技术架构图、文档、培训材料和演示内容，但通常需要遵守以下限制：

- 不裁剪、翻转、旋转或变形；
- 不将 Microsoft 产品图标用于暗示 Microsoft 对个人作品、产品或服务的认可；
- 不用微软图标代表本人或组织的独立产品、服务或品牌；
- 其他用途应另行取得相应许可。

本仓库用于个人博客、教程和培训整理，目标是方便引用和持续维护，并非对资产作开源授权声明，也不代表承诺可以无限制分发或商用。

如需公开使用：

1. 保留原始来源链接和适当的品牌说明；
2. 下载或使用前核对 Microsoft 官方页面的最新条款；
3. 不要移除文件中的版权、商标或必要的来源元数据；
4. 对 NotionNext 等第三方品牌资源单独核对相应许可；
5. 不确定时，联系权利人或使用不依赖第三方商标的自绘图形。

本仓库不为素材的适用性、当前有效性或任何使用结果提供保证。使用者应自行确认各素材在特定场景中的授权状态。

## 使用方式

目录索引用于快速检索：

- 在 `catalog.json` 中按 `service`、`category` 或 `path` 查找图标；
- 在 `aliases.json` 中读取绘图脚本使用的短名称；
- 在文章或演示文稿中直接引用 `icons/` 下的 SVG 或 PNG；
- 优先使用原始 SVG，以保留矢量缩放效果；如需固定像素尺寸，再导出 PNG。

例如，在本地绘图脚本中可以通过别名读取文件：

```json
{
  "cosmos": {
    "path": "azure/databases/10121-icon-service-Azure-Cosmos-DB.svg",
    "note": "Azure Public Service Icons V25"
  }
}
```

## 补充或更新图标

1. 先下载素材并核对当前官方许可。
2. 将文件放入对应来源目录，不覆盖已有来源说明。
3. 在 `catalog.json` 中增加目录项，至少包含 `path`、`category` 和 `service`。
4. 对常用图标，在 `aliases.json` 中增加短名，并写明来源说明。
5. 更新本 README 中的数量、版本和下载日期。

已知缺口：

- Document Intelligence 的新版图标与旧的 Form Recognizers 图标可能同时存在；
- 未确认包含独立的 "Content Understanding" 图标；
- 未确认包含独立的 "Microsoft Entra ID" 图标；
- 部分旧服务或分类名称可能与 Microsoft 当前服务名称不一致。
