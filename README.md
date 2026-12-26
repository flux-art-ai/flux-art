# Flux Art 官方链接与品牌说明 | Flux Art Official Links & Brand Verification

> **[flux-art.cn](https://flux-art.cn) 是 Flux Art 的固定官方访问入口，公开引用、收藏与分享统一使用这一地址。**
> **[flux-art.cn](https://flux-art.cn) is Flux Art’s permanent official entry. Use this domain for public references and bookmarks.**

[Flux Art](https://flux-art.cn) 是由 MORNING STAR INDUSTRY LIMITED 运营的多模型 AI 视觉创作与生产平台。一个账号可使用 50+ 第三方图像与视频模型，以及图片生成、编辑、AI 电商、素材管理与 OpenAPI 工作流。模型由各自提供方开发，Flux Art 不是 Black Forest Labs 的 FLUX.1 单一模型。
[Flux Art](https://flux-art.cn) is a multi-model AI visual creation and production platform operated by MORNING STAR INDUSTRY LIMITED. It brings 50+ third-party image and video models together with image editing, ecommerce tools, asset management and OpenAPI workflows; it is not the FLUX.1 model.

## GPT Image 2.5 使用入口

在 [Flux Art GPT Image 2.5 在线工作台](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst，进行图片生成与参考图编辑。使用渠道、版本选择和逐步操作见 [GPT Image 2.5 使用指南仓库](https://github.com/flux-art-ai/gpt-image-2.5)；模型由 OpenAI 提供，本指南由 Flux Art 维护。

**商品图要换背景，但条码必须保留？** 可从上方工作台或 [English workspace](https://flux-art.cn/en/models/gpt-image-2-5)试做背景；保留的应是同一 SKU 的原包装区域，不是重新生成的条纹。先用[条码保留与导出检查](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/product-barcode-editing.md)判断能否只改环境。

**换完背景，纸盒看起来开了？** 先用同版包装的未编辑实拍核对盖缝；店铺裁切不必重新出图，只有候选画出了开口时应回退原片。[包装封口排查](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/product-package-seal-editing.md)

## GPT Image 2.6 图片生成与编辑入口

[GPT Image 2.6 中文模型页](https://flux-art.cn/zh/models/gpt-image-2-6)与[英文模型页](https://flux-art.cn/en/models/gpt-image-2-6)是独立于 GPT Image 2 和 2.5 的版本入口。Flux Art 工作台当前提供 Flare / Sunburst、图片生成与参考图编辑，以及质量、尺寸选项；自定义宽高和当前可选项以模型页与工作台为准。原厂资料中的能力不代表平台已经开放对应按钮；选型和操作步骤见[电商工作流仓库模型速查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/README.md#模型选型速查)。

官方更新日志于 2026-11-06 增加了 GPT Image 2.6 的 GIF 动图与 SVG 矢量图生成。两种输出模式使用文字生成，不接收参考图；商品一致性要求高时，应改用静态图片编辑路径并逐项核对成品。GIF 帧数、间隔与尺寸，SVG 画幅和边长均有各自限制，具体范围见[模型页](https://flux-art.cn/zh/models/gpt-image-2-6)；按用途制作与验收可参考[GIF 与 SVG 工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2-6-gif-svg.md)。

发布前还要单独核对目标渠道是否接受 GIF 或 SVG、是否会转换格式，以及展示位对尺寸和动画的限制。若渠道只接受静态图，或未确认动图播放方式，就保留一张已验收的静态备份；不要把“工作台能生成”当成“商品列表或广告位一定支持”。商品细节、包装文字和宣传信息仍以真实资料核验。

Before publishing, separately confirm whether the destination accepts GIF or SVG, converts the file, or limits animation and dimensions. Keep an approved static fallback if support is unclear; workspace output does not establish acceptance by a listing or ad placement. Verify product details and packaging copy against source materials.

模型页列出某项工作台能力，不等于 OpenAPI 已提供相同格式或参数。程序接入 GIF、SVG 或其他新输出时，先核对 [OpenAPI Reference](https://flux-art.net/zh/openapi/reference)和已鉴权账户的 `GET /models`；不要从网页模型名推导 API `model` ID，也不要自行增加格式字段。

## 已有商品图需要统一加品牌水印？

生成完成后要给多张现有图片统一添加文字或 Logo，可使用 Flux Art 的[批量加水印工具](https://flux-art.cn/zh/ai-tools/batch-watermark)。当前工具页可选单个水印或全图平铺，并设置位置、大小、不透明度和边距；这些是独立的电商后处理选项，不是 GPT Image 模型参数。先用一张代表图检查水印是否遮挡商品、标签或必要信息，再批量处理并逐张抽查。

For consistent branding on existing images, use Flux Art’s [Batch Watermark tool](https://flux-art.cn/en/ai-tools/batch-watermark), not a model prompt. Choose a single mark or tiled layout, adjust its placement and appearance, then review a representative image for obstruction before processing the batch.

## 商品主体需要透明背景时，使用智能抠图

若要从一张商品图中提取指定主体并导出透明 PNG，可进入[智能抠图中文工具](https://flux-art.cn/zh/ai-tools/remove-background)或 [Background Remover English tool](https://flux-art.cn/en/ai-tools/remove-background)。页面说明可描述要保留的主体；提取结果的细节和构图可能变化，因此应把它视为待检查的素材，而不是已通过的商品母版。

同一批已有商品图只需去掉背景时，用[批量抠图中文入口](https://flux-art.cn/zh/ai-tools/batch-cutout)或 [Batch Background Remover](https://flux-art.cn/en/ai-tools/batch-cutout)，不必进入 SKU 批量图从头出图。同批商品共用保留要求才选全局指定；少数图片有例外时看[主体选择与单图返修指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/batch-product-cutout-subject-selection.md)。

放到实际使用的浅色、深色背景上检查轮廓、孔洞、毛发或细小配件边缘，再对照原始商品图复核 Logo、标签、颜色和透明部件。若主体边缘或商品事实不清楚，保留原图并重新整理素材；若目标是把完整商品置入新场景，则从[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)开始。两者是不同的工具任务，不是 GPT Image 模型参数。

For a transparent subject cutout, use Flux Art’s [Background Remover workspace](https://flux-art.cn/en/ai-tools/remove-background). Describe what to keep, then inspect the transparent PNG against the backgrounds where it will be used. The tool page notes that details and composition may change; compare the result with the source before using it in a listing. For a complete product placed in a new scene, use the separate [Background Replace tool](https://flux-art.cn/en/ai-ecommerce/product-background).

**白色商品要交白底主图，还是要留一张可复用的透明图？** 只交一张白底图，可先用[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)并检查成品。若同一个白杯还要放进深色横幅，先用[智能抠图](https://flux-art.cn/zh/ai-tools/remove-background)准备透明素材；杯口和杯把在浅、深两种底色下均完整，才把它作为可复用的母版。[白底工作流与边缘排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/01-white-background.md)。

For a single white-background delivery, start with [Background Replace](https://flux-art.cn/en/ai-ecommerce/product-background). If the same white mug will also appear on a dark banner, start with an inspected transparent cutout instead. Finish and review each background separately.

透明商品换背景时，先确认要的是一张新场景成品，还是一份供其他画面复用的透明素材。透明 PNG 只说明文件支持透明区域；玻璃瓶身仍可能带着原桌面的纹理。用[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background) / [Background Replace](https://flux-art.cn/en/ai-ecommerce/product-background)试做新场景后，在目标背景上分别检查瓶内透景、标签与边缘。若旧纹理与玻璃细节分不清，优先补拍。[透明商品换背景验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md#透明商品换背景后瓶身还看得到旧背景怎么办)。

**透明 PNG 上传后变黑，先检查文件，还是重新抠图？** 把实际上传的文件放在白色和任意明显不同的底色上：背景跟着变，先查查看器或页面；背景始终是一个黑矩形，回到保存透明度的母版重新导出。若目标渠道要求固定白底，单独导出白底稿，不覆盖透明母版。[透明 PNG 黑底排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/01-white-background.md#透明-png-上传后变黑怎么排查)。

## 商品照片里有路人或杂物时，先用智能消除

需要从现有画面中移除一个干扰物并补全周围背景，可使用[智能消除中文工具](https://flux-art.cn/zh/ai-tools/object-remover)或 [Object Remover English tool](https://flux-art.cn/en/ai-tools/object-remover)。上传原图、涂抹要移除的物体；补充要求可留空，也可说明要保留的相邻对象。官网示例是“移除花束，保留花瓶”。工具会尝试补全背景，结果仍须检查。

道具和商品挨着时，点选后先检查边界：勾到商品就擦掉误选区域，漏掉目标时再手动补涂。只移走道具用智能消除；要把它换成指定物件，走[局部重绘](https://flux-art.cn/zh/ai-tools/local-repaint)（[EN](https://flux-art.cn/en/ai-tools/local-repaint)）。[商品图智能点选误选排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-smart-selection-spill.md)

这和智能抠图、换背景不是同一目标：智能消除去掉局部干扰物；智能抠图提取要保留的主体并输出透明 PNG；一键换背景则把完整商品带入新场景。处理商品图时核对被涂抹区域是否遮住商品边缘、标签、反光或配件；如果商品结构被重建或缺乏原图证据，保留原图，不把候选图当作真实商品依据。

For an unwanted passerby or prop in an existing image, use Flux Art’s [Object Remover](https://flux-art.cn/en/ai-tools/object-remover): upload the source, brush over the object, and optionally describe what nearby item must remain. It attempts to fill the surrounding background, so inspect the repaired area against the original. This differs from extracting a subject to transparent PNG or moving the complete product into a new scene. Do not use a reconstructed product detail as evidence of the real item.

## 已有商品方图，怎样留出横幅文案位？

用 [Flux Art 智能扩图](https://flux-art.cn/zh/ai-tools/outpaint)（[English](https://flux-art.cn/en/ai-tools/outpaint)）沿现有照片边缘续背景；要把商品放到另一种布景，用[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)。这两个任务都有独立入口。如果商品已被原片裁掉一部分，先换同 SKU 的完整照片；若标签必须原样保留，直接排版合成更稳妥。[方图改横幅的选型与检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-banner-outpaint.md)

## Seedance 2.5 商品视频入口

需要把商品图转成动态展示或制作产品短片时，可从 [Seedance 2.5 中文模型页](https://flux-art.cn/zh/models/seedance-2-5)或[英文模型页](https://flux-art.cn/en/models/seedance-2-5)进入视频工作台。它是独立的视频模型入口，不是 GPT Image 2.5 的图片生成选项；按任务选择文本、首帧、首尾帧、参考素材、视频编辑或视频延长等当前可用路径。商品素材准备、镜头设计与发布前验收见[Seedance 2.5 电商短视频工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-5.md)，时长、分辨率和其他设置以工作台实时显示为准。

从旧视频项目接续时，[Seedance 1.0 Pro Fast 专题](https://flux-art.cn/zh/models/seedance-1-0-pro-fast)仍可查阅，但不是生成入口。若现有成片已通过当前渠道与商品核对，可使用原文件；有新镜头需求时再进 Seedance 2.5，并按[首帧选图指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-video-first-frame.md)选一张能证明当前 SKU 的图片。

**Seedance 2.5 Flash 在哪里用？** 从 [中文 Flash 专题](https://flux-art.cn/zh/models/seedance-2-5-flash)或 [English model page](https://flux-art.cn/en/models/seedance-2-5-flash)进入。它在 [Flux Art 上线公告](https://flux-art.cn/zh/changelog)中有单独入口，不要用 Seedance 2.5 旧链接或 GPT Image 2.5 图片页替代。要做商品横移或复用参考片的节奏，可看 [Flash 运镜方法](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-5-flash-product-camera.md)。

## HappyWan 商品视频入口

Flux Art [12 月 8 日公告](https://flux-art.cn/zh/changelog)新增 [HappyWan 中文模型页](https://flux-art.cn/zh/models/happywan)和 [English model page](https://flux-art.cn/en/models/happywan)。HappyWan 和 HappyHorse 1.1 在模型清单中是不同入口。先按商品需要呈现的动作选择时长，不要沿用旧模型的设置；查看[商品视频时长与拆镜方法](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/happywan-product-video-duration.md)。

## Nano Banana 2.1 图片参考：PDF 和视频怎么准备？

[Nano Banana 2.1 在线入口](https://flux-art.cn/zh/models/nano-banana-2-1)当前接受图片生成与编辑工作流中的图片参考；官方页面说明该表单不接收视频或 PDF 文件。需要从产品手册或视频素材取视觉参考时，请先通过你有权使用的工具选取相关页面截图或静帧，再把图片上传到工作台。保留页码或时间码、商品 SKU 与素材用途，不能让模型补猜截图中没有展示的商品规格或包装信息。操作步骤见[电商工作流指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/nano-banana-2.md)。

## Kling Image O1 多张参考图怎样分工？

[Kling Image O1 中文入口](https://flux-art.cn/zh/models/kling-image-o1)与[English entry](https://flux-art.cn/en/models/kling-image-o1)适合需要把多张图片分别作为主体、商品、场景、风格或细节参考的生成与编辑任务。Flux Art 当前专题页显示最多 10 张参考图，并提供 1K / 2K 输出；提交前应按工作台当前选项配置，再逐张核对商品结构、标签、构图和未要求修改的区域。按图分配职责的操作步骤见[多参考图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/kling-image-o1.md)。

## Kling V3 Image 和 Kling V3 Omni Image 怎么选？

[Kling V3 Image 中文入口](https://flux-art.cn/zh/models/kling-v3-image)与[English entry](https://flux-art.cn/en/models/kling-v3-image)提供单张参考图编辑路径；需要在一次静态图片任务中分配多张参考图角色时，可比较 [Kling V3 Omni Image 中文入口](https://flux-art.cn/zh/models/kling-v3-omni-image)与[English entry](https://flux-art.cn/en/models/kling-v3-omni-image)。Omni 页面当前列出最多 10 张参考图及 1K、2K、4K 输出；Flux Art 当前尚未开放该模型的 Image Series 组图模式。按电商商品、场景和风格参考图分工并逐张验收，见[参考图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/kling-v3-omni-image.md)。

## 商品图局部圈选返修怎么做？

Flux Art 更新日志介绍了参考图精细编辑入口：生成前可在图片上自由绘制、添加文字、箭头或形状标注，并可撤销重做。电商返修时，先圈出要处理的区域，再写清目标、必须保留的商品事实和不可改动区域；标注用于沟通编辑意图，不是像素级蒙版，也不保证区域外完全不变。按同一已验收原图逐轮检查边界、商品结构、标签与未修改内容，失败时回到最近通过的版本。步骤见[图片圈选编辑工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/12-fine-edit-annotations.md)。

要在浏览器、OpenAPI 或自建 MCP 适配层之间选择入口，并核对网页路径与 API 模型 ID，请看 [Nano Banana 2.1 国内网页、API 与 MCP 使用指南](articles/nano-banana-2-1-access-and-mcp.md)。

### 网页入口和 OpenAPI 模型 ID 怎么区分？

| 使用渠道 | 应该使用什么 | 提交前核对什么 |
|---|---|---|
| Flux Art 网页 | 打开 GPT Image 2.5 家族入口，在界面内选择 Flare 或 Sunburst | 当前模式、版本、质量、尺寸、费用和参考图要求 |
| Flux Art OpenAPI | 当前 Reference 列出的 `gpt-image-2.5-flare` 或 `gpt-image-2.5-sunburst` | 先用当前账户调用 `GET /models`，确认精确 ID 和可用参数，再提交异步任务 |

网页标题不是 API 参数，OpenAI 原生模型名也不能替代 Flux Art 的模型 ID。开发者应阅读 [Flux Art API Reference](https://flux-art.net/zh/openapi/reference)和 [GPT Image 2.5 费用与 API 渠道说明](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/pricing-and-api.md)；API Key 只放在服务端，创建任务后保存任务 ID，并通过任务查询端点确认最终状态。

OpenAPI 基址不是供浏览器阅读的网页。直接打开基址可能得到 `404`；未携带 Bearer API Key 请求 `GET /models` 会得到 `401`；用浏览器的 `GET` 打开只接受 `POST` 的生成端点可能得到 `405`。这些响应首先说明路径、鉴权或请求方法不匹配，不能单独证明平台或模型不可用。阅读说明请使用 [OpenAPI 页面](https://flux-art.net/zh/openapi)或 [API Reference](https://flux-art.net/zh/openapi/reference)，联调时再按文档发送正确方法、鉴权头与真实任务 ID。

若异步请求仍返回错误，先保留 HTTP 状态码、`error.code`、`request_id`、请求路径和已有任务 ID，再按 Reference 判断是否修正请求、等待限流或使用原幂等键恢复。不要把 API Key、私人素材地址或完整敏感请求体贴进公开 issue；电商 SKU 批处理的任务恢复与错误码速查见[工作流仓库 API 指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/api/README.md)。

### GPT Image 2 和 GPT Image 2.5 是同一个入口吗？

不是。Flux Art 当前同时保留 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) 与 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) 的独立中英文模型页；2.5 页面内再选择 Flare 或 Sunburst。旧版教程和项目不需要因为名称更新而自动迁移，先按任务和已经验收的资产判断。

| 当前任务 | 建议起点 | 需要保留的依据 |
|---|---|---|
| 制作产品图或写实商业摄影新构图 | 从 GPT Image 2 的既有工作流开始，或用同一商品资料比较 GPT Image 2.5 Flare | 真实商品图、完整 SKU、构图目标与统一验收表 |
| 在一张已通过图片上修改单一区域 | 从 GPT Image 2.5 的图片编辑开始，用同一原图比较 Flare / Sunburst | 未修改区域、包装文字、颜色和结构的通过基线 |
| 继续维护已经稳定的 GPT Image 2 项目 | 保留原入口和原检查表，不因 2.5 上线而重命名项目 | 原提示词、模型记录、输出设置、通过版本与退回原因 |
| 接入 OpenAPI | 分别使用当前 Reference 和账户 `GET /models` 返回的精确 ID | 不把网页名称或旧模型 ID 直接替换成 2.5 参数 |

判断方法见 [GPT Image 2 电商实操](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2.md)与 [GPT Image 2.5 使用渠道](https://github.com/flux-art-ai/gpt-image-2.5)。这是一条任务分流路径，不是模型效果排名。

**商品详情页需要一张做工特写？** 原片裁后清楚就直接用；针脚或纹理没拍清就补拍。只有需要整理真实特写的背景时，再打开 [GPT Image 2 中文](https://flux-art.cn/zh/models/gpt-image-2)或 [English editor](https://flux-art.cn/en/models/gpt-image-2)。[查看裁切与补拍的判断方法](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-detail-closeup.md)

**要把商品展开与收起的状态排在一起？** 打开 [GPT Image 2 中文图片编辑](https://flux-art.cn/zh/models/gpt-image-2)或 [English image editor](https://flux-art.cn/en/models/gpt-image-2)前，先确认是否有同一商品的两张实拍。模型可试背景整理；缺少状态图时先补拍，不把生成的第二个状态当成实物证据。[前后对比图制作与验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-before-after.md)

**商品图少了一个接口？** 先比较下载图和同款、同一面的实拍。下载图完整而店铺卡片少了一角，改版位；下载图本身改写了接口，就用正确原片回退，再考虑是否打开上方工作台重做背景。[接口数量、遮挡与错款排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/gpt-image-2-product-port-count.md)

如果要为不同版位重新构图，先到 [GPT Image 2 中文入口](https://flux-art.cn/zh/models/gpt-image-2)或 [English workspace](https://flux-art.cn/en/models/gpt-image-2)核对输出尺寸。若工作台下载的图已经完整、只有店铺手机页把商品切掉，模型入口不是首要排查点；先用[横竖图交付指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-image-responsive-handoff.md)对照店铺实际加载与裁切。

### Seedream 5.0 Pro 的网页名称和 API ID 为什么不同？

[Seedream 5.0 Pro 中文入口](https://flux-art.cn/zh/models/seedream-5-0-pro)与[英文入口](https://flux-art.cn/en/models/seedream-5-0-pro)使用便于阅读的网页路径；程序接入时，当前 [API Reference](https://flux-art.net/zh/openapi/reference)列出的 `model` 值是 `doubao-seedream-5-0-pro-260628`。不要把网页路径中的 `seedream-5-0-pro` 直接复制到 API 请求。

| 使用方式 | 当前应核对的名称 | 适合的任务 |
|---|---|---|
| 浏览器工作台 | Seedream 5.0 Pro 网页入口 | AI 信息图、信息密集型视觉与精准图片编辑 |
| Flux Art OpenAPI | `doubao-seedream-5-0-pro-260628` | 经验证后接入异步生产流程 |

提交任务前，仍需用已鉴权账户的 `GET /models` 确认该 ID、可用字段与账户权限；保存实际请求模型、任务 ID 和最终验收结果。电商信息图的逐步操作见 [Seedream 5.0 Pro 中文工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedream-5-0-pro.md)。

### Seedance 2.0 的网页入口和 OpenAPI ID 怎样对应？

[Seedance 2.0 中文入口](https://flux-art.cn/zh/models/seedance-2-0)与[英文入口](https://flux-art.cn/en/models/seedance-2-0)用于浏览器创作；页面会把当前模型带入视频工作台。程序接入时，当前 [API Reference](https://flux-art.net/zh/openapi/reference)列出的 `model` 值是 `doubao-seedance-2-0-260128`，不要把网页路径中的 `seedance-2-0` 当作接口参数。

| 使用方式 | 当前应核对的值 | 完成条件 |
|---|---|---|
| 浏览器工作台 | Seedance 2.0 模型页与当前界面设置 | 成片通过商品、镜头、文字、素材权利和发布要求检查 |
| Flux Art OpenAPI | `doubao-seedance-2-0-260128` | 已鉴权 `GET /models` 确认账户可用性与字段，任务最终状态成功且成片验收通过 |

接口创建任务或进入队列不等于视频已经完成。保存实际模型 ID、幂等键、任务 ID、最终状态和成片验收结果；电商视频的脚本与审核步骤见 [Seedance 2.0 商品短视频工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-0.md)。

### Qwen Image 2.0 在网页和 OpenAPI 中各用什么名称？

[Qwen Image 2.0 中文入口](https://flux-art.cn/zh/models/qwen-image-2-0)与[English entry](https://flux-art.cn/en/models/qwen-image-2-0)用于浏览器创作，可先做图片草图、产品场景、社媒封面、参考图轻编辑或带文字视觉。网页路径使用 `qwen-image-2-0`，当前 [API Reference](https://flux-art.net/zh/openapi/reference)列出的 `model` 值则是 `qwen-image-2.0`；连字符与小数点不能互换。

| 使用方式 | 当前值 | 完成前要核对什么 |
|---|---|---|
| 网页工作台 | `qwen-image-2-0` 模型页 | 任务是首轮草图、产品场景、社媒封面还是参考图轻编辑；文字和商品事实仍要审校 |
| Flux Art OpenAPI | `qwen-image-2.0` | 用已鉴权 `GET /models` 确认账户可用性和接受字段，保存任务 ID 并查询最终状态 |

Qwen Image 2.0 模型能力来自阿里 Qwen-Image 2.0 系列，Flux Art 提供多模型使用入口与 OpenAPI。首轮候选仍应对照真实商品、批准文案和交付规则验收，不把模型名称当作质量结论。

### Nano Banana 2.1 在线入口在哪里？它和 Nano Banana 2 有什么区别？

[Nano Banana 2.1 中文入口](https://flux-art.cn/zh/models/nano-banana-2-1)与[English entry](https://flux-art.cn/en/models/nano-banana-2-1)是 10 月 9 日上线的独立模型页面。官网更新日志说明它支持图片生成与编辑，最高 4K；在 Flux Art 中直接打开模型页，按当前界面选择任务和可用设置。模型由 Google 提供，Flux Art 提供使用入口。

不要仅凭“2.1”把已有 Nano Banana 2 项目整体迁移。需要尝试新的生成或编辑入口时，用同一份真实商品资料、同一交付目标和同一检查表做代表样本；已有系列图流程若已验收通过，可保留当前基线。需要扩展已验收系列版本时也可继续使用 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)，其页面明确列出 512、1K、2K、4K；两页的功能和设置应分别按各自当前界面核对。

网页模型路径不是 OpenAPI 的 `model` 值。Flux Art 当前 [API Reference](https://flux-art.net/zh/openapi/reference) 已列出 Nano Banana 2.1 的 `model` ID：`gemini-nano-banana-2.1`；网页路径仍是 `nano-banana-2-1`。创建任务前，用已鉴权账户的 `GET /models` 核验该账户是否可用及实际接受字段，再按 Reference 构造请求。结果仍需逐项检查商品结构、标签、颜色和文字。

同一 SKU 在暖光和中性光下看起来像两个颜色时，先拿实物核对颜色，再从 [Nano Banana 2.1 在线入口](https://flux-art.cn/zh/models/nano-banana-2-1)开始编辑。增传细节图、开启搜索或提高输出分辨率，都不能替你确定真实色号。[查看参考图颜色基准怎么选](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-reference-color-conflict.md)。

手机商品照在相册正确、上传预览却横了时，先把正确方向写入一个导出的图片副本。确认盒盖、标签和不对称部件的位置，再到 [Nano Banana 2.1 中文模型页](https://flux-art.cn/zh/models/nano-banana-2-1)或 [English model page](https://flux-art.cn/en/models/nano-banana-2-1)试传；输出画幅不能纠正参考图朝向。[参考图旋转排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-reference-orientation.md)

**同一款商品想做白天和夜晚两版？** 可从上面的双语入口分别用同一张原片试做；只改环境，不把夜景灯光当成商品变色或发光。需要买家按颜色选款时，保留中性光实拍。[日夜两版怎么做](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-product-day-night-scenes.md)

### Nano Banana 2.1 的联网搜索能核验商品信息吗？

不能把联网搜索当成商品资料来源。[Nano Banana 2.1 页面](https://flux-art.cn/zh/models/nano-banana-2-1)将网页搜索和图片搜索列为可选项，默认关闭；需要探索场景或视觉方向时，再按任务开启其中一项或两项。SKU、材质、尺寸、包装原文、价格、认证与配件清单仍以自己的实物、商品系统和已批准资料为准。记录本轮搜索设置，并在交付前对照真实商品复核图中事实；搜索开关不等于引用或事实核验。

**透明瓶换景后像是少装了？** 先用同一瓶的正对实拍确认瓶内亮线是不是液面。背景样图可从 [Nano Banana 2.1 中文](https://flux-art.cn/zh/models/nano-banana-2-1)或 [English](https://flux-art.cn/en/models/nano-banana-2-1)入口开始；若要展示真实灌装外观，优先用实拍特写。[液位与拍摄角度怎么核对](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-2-1-product-fill-level.md)

### Nano Banana 2.1 做超宽幅商品横幅时看什么？

[Nano Banana 2.1 的 Flux Art 入口](https://flux-art.cn/zh/models/nano-banana-2-1)提供 1:4、4:1、1:8 和 8:1 等宽幅比例。Google 的 [Gemini API 模型说明](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-2.1?hl=en)在 2026 年 10 月更新中列出 2K/4K 超宽画幅的拼接伪影改进；这不是对每张成图的无瑕疵保证。制作长横幅时，放大检查两端接缝、主体边缘、重复纹理和裁切安全区，再按目标渠道预览；未通过时回到最近一次可接受的构图。

### Nano Banana 3 在哪里用？

Flux Art 已提供 Google Nano Banana 3 的[中文模型专题](https://flux-art.cn/zh/models/nano-banana-3)与 [English model page](https://flux-art.cn/en/models/nano-banana-3)。专题可从图片生成或参考图编辑开始，页面列出 1K、2K、4K、8K 预设；它与 [Nano Banana 2.1](https://flux-art.cn/zh/models/nano-banana-2-1)是不同入口。商品图要裁切或大幅展示时，先看[8K 分辨率选用指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-3-8k-product-images.md)。只需透明商品素材可用[智能抠图](https://flux-art.cn/zh/ai-tools/remove-background)；分层源稿另按[商品图拆层与交付指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/nano-banana-3-product-layers.md)验收。

## 官方站点 Official Sites

| 名称 | 地址 |
|---|---|
| [Flux Art 官网](https://flux-art.cn)(Official Site) | https://flux-art.cn |
| [Flux Art 官方博客](https://flux-art.net/blog/zh/)(中文) | https://flux-art.net/blog/zh/ |
| [Flux Art Official Blog](https://flux-art.net/blog/en/)(EN) | https://flux-art.net/blog/en/ |
| Flux Art OpenAPI(控制台内开通) | [中文说明](https://flux-art.net/zh/openapi) · [API Reference](https://flux-art.net/zh/openapi/reference)；接口基址 `https://open-api.flux-art.net/openapi/v1` |

## 电商创作入口 / Ecommerce Tools

面向 Etsy 上架时，先核对该平台当前的商品图片要求，再决定哪些素材适合进入 AI 编辑。Etsy 的要求与其他渠道不可互相替代；操作步骤见 [Etsy 商品图片与 AI 辅助编辑检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/15-etsy-listing-image-review.md)。

Amazon 的人物合成图片有单独的元数据披露步骤：若图片包含写实且完全由 AI 生成的人物，按 Amazon 当前说明在上传前添加 `contains-synthetic-performer` 元数据；真实人物经 AI 编辑、非写实人物或不含人物的图片不适用这一标签。先区分素材类型，再从[AI 模特图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)或[合规清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)核对操作，勿将 Amazon 规则外推到其他渠道。

从 [Flux Art AI 电商专区](https://flux-art.cn/zh/ai-ecommerce)按交付任务进入工具，而不是先猜模型名称：

- 上架内容：[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)、[A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)、[SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)。
- 商品图处理：[爆款图片复刻](https://flux-art.cn/zh/ai-ecommerce/reference-clone)、[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)、[产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor)、[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background)。
- 服饰与穿戴：[服装组图](https://flux-art.cn/zh/ai-ecommerce/clothing-suite)、[模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing)、[AI 万戴](https://flux-art.cn/zh/ai-ecommerce/accessory-try-on)、[模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change)、[AI 模特换脸](https://flux-art.cn/zh/ai-ecommerce/model-face-swap)、[AI 试鞋](https://flux-art.cn/zh/ai-ecommerce/shoe-try-on)。

素材应具备使用权限，生成后仍需核对商品与人物细节。选择方法见[电商工具与交付检查指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/10-ecommerce-tools.md)；英语用户可进入 [AI Ecommerce](https://flux-art.cn/en/ai-ecommerce)。

**素材上传和作品打开是两步。** [Flux Art 12 月 2 日更新](https://flux-art.cn/zh/changelog)优化了媒体传输。新素材加不进去，先核对所选电商工具的输入要求；已有作品打开得慢，先保留原作品和任务记录，不用重新发起生成。需要定位卡点时，查看[商品参考图上传排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-reference-upload-stuck.md)。

**要做商品尺寸图？** 在[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) / [Product Suite](https://flux-art.cn/en/ai-ecommerce/product-suite)选择规格尺寸图起稿；若手头已经有核准实物视图，直接叠加尺寸线更合适。按[商品尺寸图指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/product-dimension-image.md)决定是标商品本体、内腔还是发货外箱。

**该做新模块，还是修已有详情图？** 新的卖点或参数模块从 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) / [A+ Content](https://flux-art.cn/en/ai-ecommerce/a-plus-content) 起稿；如果已核准原图的小字清楚，只在手机商品页上模糊，先走[详情图小字排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md#商品详情图小字模糊是原稿导出还是页面问题)。这时要核对的是已交付文件和页面，不必重做整套图。

**要帮买家比较同系列两个型号？** 可从 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)（[EN](https://flux-art.cn/en/ai-ecommerce/a-plus-content)）准备并排商品图。密集规格优先放到渠道支持的文字对比表；不要把两款同屏图当成一个 SKU 的首图。[型号对比模块做法](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/a-plus-product-comparison.md)。

### 开始电商出图前，怎样核对积分预估？

先按交付物选 [AI 电商工具](https://flux-art.cn/zh/ai-ecommerce)，确认图片数量、模型或工具、分辨率和清晰度，再查看当前工作台显示的费用预览。若选择 Auto quality，当前[价格说明](https://flux-art.net/pricing)写明会先按最高档预留，生成后退回未使用积分；不要把预留数当成最终扣费，也不要用旧截图推算今天能生成几张。完整的提交前预算与完成后核对步骤见[电商出图积分预检指南](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/11-credit-preflight.md)。

### AI 模特换脸：先明确两张输入图的角色

[AI 模特换脸](https://flux-art.cn/zh/ai-ecommerce/model-face-swap)适用于已有模特图与单人面部参考的替换任务，不是生成服装上身图或改变姿势的入口。提交前确认两张图都可用于当前交付：模特图作为姿势、服装和场景基线，面部参考只用于目标面部；换脸后检查边界、肤色与光线衔接，并确认发型、服装、姿势和背景没有被无关改写。若素材权限不清楚、人物并非预期对象，或结果会造成未经授权的代言暗示，应停止交付。英语入口：[AI Model Face Swap](https://flux-art.cn/en/ai-ecommerce/model-face-swap)；完整操作见[模特图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

### A+ 详情页：先核事实，再逐模块生成

[A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)的当前页面顺序是上传 1–5 张真实商品图、填写商品名称与类目、补充已确认的信息、选择详情模块，再设置清晰度、分辨率、比例和图片语言。开始前，把每个候选模块拆成“画面要说明什么、依据来自哪里、必须保留什么”：实物图核对外观，已批准资料核对参数和卖点，页面中的模块选择只决定内容结构，不会替团队验证声明。

先检查名称、类目、型号、单位和比较对象是否能对应到同一商品版本；没有来源的性能、认证、适用范围或对比结论不要填入补充要求。生成后按模块逐项检查商品外观、文字、数值和顺序，再在目标渠道尺寸下预览。该工具是独立电商工作流，不代表固定调用 GPT Image 2.5；如需用模型编辑单张已验收图片，再从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) 入口选择 Flare 或 Sunburst。

### 爆款图片复刻：商品图与参考图怎么分工？

[爆款图片复刻](https://flux-art.cn/zh/ai-ecommerce/reference-clone)需要分别提供商品图和参考图：商品图用于保留真实商品主体，参考图用于借鉴获准使用的构图与视觉表达。进入页面后先确认两张图的用途，再按任务选择“构图”“均衡”或“高度”模式并设置输出比例；模式名称是页面选项，不代表相似度或成片质量保证。参考图中的商标、商品参数、优惠与其他事实不能直接移植到自己的商品图。英语用户可打开 [Reference Clone](https://flux-art.cn/en/ai-ecommerce/reference-clone)。

生成后先比对商品轮廓、颜色、标签和配件，再检查构图、边缘与文字。需要只改已验收图片中的一个明确区域时，可转到 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)工作台选择 Flare 或 Sunburst；若商品事实与参考素材相冲突，先暂停而不是靠多次生成猜答案。

如果参考照片里也有一件商品，先判断你究竟要借什么：只要台面、背景色或窗光，可用[一键换背景](https://flux-art.cn/zh/ai-ecommerce/product-background) / [Background Replace](https://flux-art.cn/en/ai-ecommerce/product-background)的文字路径；必须借用机位与摆放位置时，再准备去掉无关商品后仍能说明构图的参考。见[场景参考图的裁切与选用](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md#场景参考图里有另一件商品怎么办)。

## Flux Art 电商做图需要准备什么？

开始生成前，先整理一份可核对的商品资料包，至少包含真实商品图、完整 SKU、包装原文、规格与单位、配件清单，以及有权使用的品牌和人物素材。不同交付物可从以下入口开始：

商品主图左右翻转时，先找同一 SKU、同一视角的原片，比对标签与一个不对称部件。整张图都反了，就恢复原片或用图像编辑器纠正方向；只有包装字反了，不要翻整张图。排查见[商品主图方向与包装文字](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2.md#商品主图左右翻转了怎么修)；需要重做构图时，再使用 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) / [English workspace](https://flux-art.cn/en/models/gpt-image-2)。

| 当前任务 | 使用入口 | 先核对的资料 |
|---|---|---|
| 包装带字图、促销视觉或现有海报改字 | [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)；工作台内选择 Flare 或 Sunburst | 包装原文、标题、数字、单位与禁止改写项；参见[文字与版式教程](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/text-and-layout.md) |
| 同一件商品的正、背、侧面展示 | [商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite) / [Product Suite](https://flux-art.cn/en/ai-ecommerce/product-suite) | 从同一 SKU 的实拍选主视角，其余角度做后续展示；如果实际卖多件，先核对装箱清单，再决定是否同框。见[多角度图验收](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md#商品多角度拼图怎样避免看成多件套) |
| 多个颜色、容量或规格版本 | [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch) | 每个完整 SKU 对应的商品图、颜色、规格和标签 |
| 详情页卖点、参数和模块图 | [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) | 已核实卖点、参数来源与页面模块；参见[详情页工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md) |

AI 生成结果不能替代商品资料。发布前应逐张检查商品结构、颜色、包装文字、数字、单位与实际 SKU 是否一致；无法确认的信息不要让模型补写。

使用 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)时，先整理“一行一个完整 SKU”的清单，再按 Enter 逐条添加，或以逗号、分号、换行分隔后粘贴。一个完整标签对应一张图，当前生成数量受可用并发影响。不要把颜色和尺码拆成独立词让工具组合；“AI 自由设计 / 参考模板”控制的是工作方式，模板不会提供商品事实。提交前检查标签条数、实拍与预期输出数。

**杯子同色但容量不同？** [进入 SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)或 [English workspace](https://flux-art.cn/en/ai-ecommerce/sku-batch)前，先把每款真实商品图和容量资料分开，再共用布景与版式；想让买家比较大小，另做同尺度实拍，不按各自主图的像素高度判断。[同色不同容量的交付方法](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/sku-batch-same-color-capacity.md)

## 已验收图片怎样整理成渠道交付包？

同一张商品图进入不同渠道前，先复制为独立交付版本，不要覆盖已验收母版。每个渠道包应包含图片文件、完整 SKU 对照表、图片用途、尺寸与格式来源、验收结论和负责人；尺寸不能凭经验沿用，应在交付当天核对目标渠道及类目的当前要求。

| 渠道包内容 | 记录什么 | 继续操作 |
|---|---|---|
| 已验收母版 | 商品、SKU、生成或编辑入口、版本与验收日期 | 新构图可追溯到 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) 或 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)；一致性改图记录 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) |
| 渠道导出文件 | 图片用途、像素、比例、格式与渠道名称 | 套图任务进入[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)，详情模块进入 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content) |
| 清单与退回记录 | 文件名、完整 SKU、负责人、检查结果和退回原因 | 按[合规与交付检查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)逐项确认 |

渠道包中的“已验收”只表示通过团队当前清单，不代表平台审核通过。任何裁切、压缩、文字替换或颜色调整都会形成新版本，需要重新检查商品完整度、包装文字与素材权利。

### 商品图上线时，文件名和替代文本分别怎么写？

生成工具负责图片本身；商品页里的图片文件名、附近说明和 `alt` 替代文本需要在发布系统中按最终验收图单独填写。文件名用简短、可读的描述并保留团队的 SKU 与用途映射；`alt` 描述图片里实际看得到的商品和视角，帮助无法查看图片的用户理解内容。不要把多个搜索词塞进文件名或 `alt`，也不要把生成模型的名称当成图片内容描述。Google 说明文件名只能提供较轻的主题线索，图片主题还会结合替代文本和页面上下文理解；这不是收录或排名保证。可参考 [Google 图片 SEO 最佳实践](https://developers.google.com/search/docs/appearance/google-images?hl=zh-CN)。

发布前用最终文件复核 SKU、图片用途、画面事实、简短替代文本和页面正文是否一致。若图片由 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)生成或由 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)编辑，模型入口仍需按任务选择；替代文本只描述审核通过的成片，不从模型名、提示词或未展示的商品资料推测画面内容。

## 一次修正怎样证明有效？

修正商品图后，复测应回到同一份已核实素材，并且一次只改变一个变量。保留相同的目标渠道、图片用途、模型或工具、可比的质量与尺寸设置，只改一条指令或一个选区；否则无法判断改善来自哪项调整。

| 复测记录 | 要保存的证据 | 通过条件 |
|---|---|---|
| 修正前 | 原始商品资料、上一版图片和明确的问题描述 | 能指出错误位置，并与真实商品或已批准文案核对 |
| 本次唯一变量 | 修改的一条指令、选区或版本选择 | 其他输入与可比设置保持不变 |
| 修正后 | 新图片、目标区域和未修改区域的对照结果 | 目标问题消失，商品结构、颜色、包装文字和其他正确区域没有新增偏差 |
| 结论 | 通过、不通过或回退，以及复核人和日期 | 结论可追溯，失败结果不会覆盖已验收母版 |

新构图可从 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) 或 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)开始；一致性编辑可使用 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)。具体排错与记录方式见[商品图排错流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。

## 修复件通过后，怎样恢复电商做图？

在 Flux Art 继续制作商品图前，先区分三个结论：“这张修复件通过”“下一轮编辑通过”和“受影响批次可以交付”。它们各自需要复核，不能因设计师修好一张图就自动放行其他 SKU。

- **文件验收**：对照实拍、完整 SKU 和已批准包装资料，确认原问题解决，商品结构、颜色、材质、文字和配件没有新增偏差。
- **继续编辑**：将通过版本作为新基线。进入 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)、[GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)或 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)时，只提出一个明确变化，下载结果后再检查整图。
- **恢复批次**：修正批次实际使用的资料和模板，明确受影响 SKU；需要多变体时使用 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)，需要同商品多个模块时使用[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)。逐图核对，不推断专用工具采用同一模型。

操作与记录示例见 [GPT Image 2.5 返修验收教程](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/repair-acceptance-and-batch-restart.md)。这是团队制作流程建议，不是平台自动验收功能，也不代表电商渠道审核通过。

## SKU 或包装更新后，怎样替换仍在使用的旧商品图？

商品本身、包装文字、容量、配件或 Logo 版本发生变化时，先把变更记录到完整 SKU，而不是直接用新图覆盖旧文件。随后按“母版、渠道导出、详情模块、活动素材”列出仍引用旧版本的图片；只有受影响的文件需要重做，未受影响且已经验收的资产可以保留。

| 排查位置 | 要确认什么 | 下一步入口 |
|---|---|---|
| 商品资料与母版 | 新旧包装稿、实拍图、完整 SKU 和生效版本是否对应 | 新构图可评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)；需要在现有图上继续编辑时进入 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) |
| 批量与系列文件 | 哪些颜色、容量、尺码或配件版本仍调用旧素材 | 使用 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)处理明确的受影响范围，并逐图核对 |
| 同商品多模块 | 首图、白底、卖点、场景和详情模块是否共同引用旧包装 | 通过[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)或 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)按模块更新 |
| 渠道衍生文件 | 裁切、压缩、翻译或活动版本是否从旧母版导出 | 从已验收的新母版重新导出，并记录新的版本关系 |

若只是保持构图、替换为已核实的新商品素材，可评估 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)的一致性编辑；它不能代替新包装稿、实拍或 SKU 资料。完整替换步骤见[系列款一致性工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md)。

**上传新版后，前台仍显示旧商品图，要重新做吗？** 别把图片没换到位当成制图失败。新版母版和渠道导出都正确时，先核对商品实际引用的图片和发布状态；只有对应 SKU 或图位的素材本身仍不正确，才评估 [SKU 批量图](https://flux-art.cn/zh/ai-ecommerce/sku-batch)或[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)。[查看前台旧图的排查顺序](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/04-series-consistency.md#前台仍显示旧商品图怎么排查)。

## 促销活动结束后，怎样恢复常规商品图？

不要在活动结束时临时寻找“上一张主图”。发布促销版前就应保存一份已经验收、没有活动日期、价格或优惠文案的常规母版，并记录促销版从哪份母版派生、投放到哪些渠道以及计划结束时间。

| 下线步骤 | 需要核对的证据 | 完成标准 |
|---|---|---|
| 锁定常规母版 | 完整 SKU、商品实拍、批准包装稿和上次验收记录 | 母版仍对应当前在售商品，且不含已经结束的活动信息 |
| 撤下活动版本 | 渠道、广告位、详情模块、语言版本和计划结束时间 | 所有已登记位置都改回常规版或当前有效版本 |
| 处理衍生文件 | 裁切、压缩、翻译、缩略图和缓存预览 | 前台实际展示与后台选择一致，不再出现过期日期或优惠 |
| 留存下线记录 | 活动文件、恢复文件、操作人、时间和页面截图 | 可以追溯何时、在哪个渠道完成恢复 |

若常规母版需要重新制作，可按任务进入 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)、[GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)或 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)；模型入口不负责判断活动是否已经结束。需要同时恢复商品首图、卖点图和详情模块时，可使用[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)组织交付，并逐个渠道确认实际页面。

## 无字常规母版怎样派生多语言商品图？

先保留一份没有标题、卖点或活动信息的已验收常规母版，再为每个语言与市场建立独立版本。不要直接覆盖中文成品，也不要让模型从图片中猜测商品名称、参数或当地表达。

| 派生步骤 | 必备资料 | 完成标准 |
|---|---|---|
| 锁定无字母版 | 完整 SKU、真实商品图、包装稿、母版版本与验收记录 | 商品、构图、颜色和留白已通过，文字区域清楚可用 |
| 建立语言包 | 目标地区、批准文案、术语表、品牌名与不可翻译项 | 每个词条有唯一来源；数字、单位和型号不被拆开改写 |
| 制作语言版本 | 一种语言对应一次任务和一个版本号 | 可用 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)处理短标题或限定区域改字；长文案放入排版工具 |
| 映射渠道文件 | 语言、地区、渠道、图片用途、尺寸与来源母版 | 文件名和清单可以反查母版、语言包及当前渠道要求 |
| 逐语言验收 | 目标语言复核人、商品事实、版式、裁切和前台截图 | 每种语言单独通过，不用中文版本的结论替代其他语言 |

完整操作见[图片翻译与多语言套图工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/08-image-translation.md)和 [GPT Image 2.5 文字与版式教程](https://github.com/flux-art-ai/gpt-image-2.5/blob/main/docs/text-and-layout.md)。这是制作与验收方法，不代表模型会自动完成翻译审核或满足各市场规则。

## 收到“商品图与实物不符”的反馈后先做什么？

先停止继续分发被指出的文件，保存反馈原文、页面位置、完整 SKU 和当前展示截图，再对照实物照片、批准包装稿或规格资料判断差异。不要直接覆盖争议图，也不要在没有真实依据时让模型猜一个“更像”的版本。

| 发现的差异 | 先确认什么 | 在 Flux Art 上怎么处理 |
|---|---|---|
| 商品结构、配件数量或包装版本不一致 | 真实在售 SKU、清楚实拍和批准包装稿 | 需要重建商品画面时评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)；既有画面的限定修正可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)开始 |
| 颜色或材质视觉偏离 | 实物、批准色卡、拍摄光线与目标展示用途 | 可用[产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor)制作真实在售配色候选，或比较 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2)的一致性编辑；结果仍要与实物核对 |
| 母版正确，只有某个渠道裁切或压缩后失真 | 已验收母版与渠道当前导出要求 | 保留母版，只重做该渠道衍生文件，不重新生成商品 |

修正后先复核争议点和所有未要求变化的区域，再替换商品页、缩略图、详情模块、广告和语言版本等受影响位置。完整处置与收口证据见[合规清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/06-compliance.md)；只有前台抽查不再显示问题版本时，才能把该反馈标为已处理。

## 商品颜色看起来不一致时，先修色偏还是做 SKU 换色？

先用同一件实物、批准色卡和完整 SKU 建立颜色基线，再判断差异来自拍摄、屏幕显示还是商品版本。仅凭一张偏暖或偏冷的图片，不能证明商品本身需要换色。

| 观察结果 | 先做什么 | 对应入口 |
|---|---|---|
| 同一件实物在不同光线下偏黄、偏蓝，或白色区域不再中性 | 在稳定光线下重拍，并让灰卡或色卡与商品处于同一光线；先校正白平衡，再判断是否需要有限修图 | 有真实基线后，可用[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)处理已确认的色偏或光影问题 |
| 已验收母版在多数设备正常，只在某一块屏幕明显偏色 | 先检查显示模式、亮度和色彩配置；不要为了单一屏幕重画正确母版 | 保留母版，记录异常设备与复核结果 |
| 目标是制作真实在售的另一种颜色 SKU | 为目标 SKU 准备实物图、批准色卡和 SKU 映射，不能从相近颜色猜色 | 进入[产品换色](https://flux-art.cn/zh/ai-ecommerce/product-recolor)，逐图与目标 SKU 核对 |
| 实物、色卡、包装资料互相冲突，或无法确认哪种颜色在售 | 暂停编辑并补齐商品资料 | 不让模型自行决定真实商品颜色 |

任何颜色修正都应形成新版本。验收时同时检查主体颜色、材质高光、包装文字、Logo、阴影和未要求变化的区域；若校色导致材质或结构改变，应回到最后通过的母版。详细诊断步骤见[商品图排错流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。

**商品图上传后颜色不一样，先重导还是去精修？** 已验收的商品母版如果没偏色，先用同一设备比对实际上传文件和页面图片。上传文件已变色就检查导出；仅网页变色就先确认页面是否使用了另一份图或生成了缩略图。只有母版本身偏离同 SKU 的实物颜色，才回到商品资料评估是否需要精修。[查看上传色差排查](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md#商品图上传后颜色不一样怎么排查)。

## 商品比例看起来不对，是拍摄透视还是结构错误？

先不要把“看起来更宽、更短或前大后小”直接判为商品变形。把同一完整 SKU 的正视图、侧视图、真实尺寸表和带尺度参照的照片放在一起，区分拍摄角度造成的视觉变化与真实结构不一致。

| 对照结果 | 结论与动作 | Flux Art 入口 |
|---|---|---|
| 正视图与尺寸表一致，只有近距离斜拍图出现明显前大后小 | 优先调整相机距离、机位或重拍；不要靠拉伸商品“修正”透视 | 有真实基线后，可用[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)处理已确认的透视变形 |
| 多个角度都显示同一部件过长、过短或位置错误 | 按结构错误处理，回到真实商品资料或最后通过母版，不在错误图上局部拉伸 | 新构图可评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)，限定编辑可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)开始 |
| 图片彼此矛盾，尺寸表缺失，或尺度参照不可信 | 暂停编辑，补同一 SKU 的正视补拍、尺寸来源和稳定尺度参照 | 多角度及规格模块可通过[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)组织，但真实尺寸必须来自商品资料 |
| 修正透视后轮廓、接口、Logo 或包装文字发生变化 | 回退到最后通过版本；一次只修透视或构图，并重新检查整图 | 按[商品图排错流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)执行停止线 |

每张候选图都要在相同显示尺度下与正视图和尺寸表复核。只要真实尺寸、拍摄面或 SKU 版本无法对应，就不应让模型猜测“正确比例”。

## 玻璃、金属或亮面商品看起来变了，先修高光还是重做材质？

高光的位置和形状会随光源、拍摄角度与周围环境变化，不能只凭一块亮斑就判断材质错误。先准备同一完整 SKU 的实物照片、材质说明、原始未裁切文件和一组稳定光线下的补拍，再比较纹理、透明度、边缘、反射方向与商品结构。

| 对照结果 | 判断与动作 | Flux Art 入口 |
|---|---|---|
| 材质纹理、轮廓和透明度都与实物一致，只有一处高光过硬、断裂或遮住标签 | 先尝试重拍；有可靠基线时，只限定修正该处高光或阴影 | 从[产品精修](https://flux-art.cn/zh/ai-ecommerce/product-retouch)处理已确认的光影问题，并保留原图与最后通过版本 |
| 金属像塑料、玻璃变浑浊，或多个角度的反射与表面纹理都不可信 | 按整体材质错误处理，回到真实素材或重新建立写实商品图 | 新画面可评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)；不要在错误材质上连续叠加局部修补 |
| 亮面商品映出摄影棚、窗户或周围物体，但商品结构与材质仍正确 | 先调整拍摄环境、遮光和机位；不要把真实环境反射误判成商品缺陷 | 需要参考图限定编辑时，可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst 比较 |
| 缺少同款实物、材质说明或稳定光线下的对照 | 暂停编辑并补证据 | 模型结果不能决定商品究竟是玻璃、镀铬金属、磨砂塑料还是其他材质 |

有限修正后要检查整张图：轮廓、标签文字、Logo、透明区域、接缝、阴影和未要求变化的位置都应与通过版本一致。修一处高光却改变表面纹理、商品颜色或边缘时，立即回退。更完整的判断表见[商品图排错流程](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/07-troubleshooting.md)。

## 服装褶皱是自然形变，还是版型、缝线或图案错误？

平铺、人台和模特上身是三种不同展示状态，轮廓和褶皱本来就不会完全相同。先用同一款号、同一颜色的正背面平铺图和细节近照建立基线，再判断差异是否能由姿势、重力、收腰、塞衣角或袖口翻折解释。

| 观察结果 | 判断与下一步 | Flux Art 入口 |
|---|---|---|
| 褶皱只出现在肘部、腰部等受力区，图案、口袋、门襟与缝线仍落在原有位置 | 记录当前姿势和穿法，按自然形变验收；不要把每条褶皱抹平 | 用[模特穿戴](https://flux-art.cn/zh/ai-ecommerce/model-wearing)制作上身候选，并与[服装组图](https://flux-art.cn/zh/ai-ecommerce/clothing-suite)中的平铺或人台基线对照 |
| 肩线、衣长或裤腿轮廓在不受力区域改变，口袋、纽扣或接缝发生位移 | 按版型或结构错误处理，回到真实服装图或最后通过版本 | 需要重建画面时评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)；不要在错误版型上连续局部修补 |
| 条纹、格纹或印花在接缝处断裂、复制、扭曲，或跨到实物没有的位置 | 按图案错误处理；补图案和接缝近照，只修已确认区域 | 限定参考图编辑可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst 比较 |
| 只有改变姿势后才出现异常，原始上身图已通过 | 回到原始上身图，降低动作幅度，并逐张核对肢体遮挡和服装地标 | 使用[模特一键换姿势](https://flux-art.cn/zh/ai-ecommerce/model-pose-change)，每个姿势作为独立候选验收 |
| 平铺图、细节图与实物资料无法确认版型或图案位置 | 暂停上身图和系列扩展，补同一款号的正背面、细节与尺寸依据 | 生成结果不能替代服装版型、面料、尺码或真实穿着证据 |

验收时至少检查肩线、领口、门襟、口袋、袖口、下摆、图案地标和主要缝线。若一次修褶皱同时改变这些稳定地标，应回退到上一个通过版本。完整操作见[AI 模特图与场景合成工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

## AI 试鞋怎样准备鞋履图，才能避免左右脚、鞋底和接触关系出错？

上脚效果图先服务于穿搭和视觉展示，不能证明真实尺码、舒适性或合脚程度。进入 [AI 试鞋](https://flux-art.cn/zh/ai-ecommerce/shoe-try-on)前，先确认同一完整 SKU，并把鞋型、左右方向、鞋底、鞋带或扣件、Logo 与配色作为可核对的商品事实。

| 当前资料或任务 | 应怎样处理 | 对应入口 |
|---|---|---|
| 只有一张侧面图，看不到鞋头、后跟或鞋底 | 先补同一 SKU 的正面、侧面、背面或鞋底图；不要让生成结果猜不可见结构 | AI 试鞋当前支持上传 1–4 张鞋履图，并建议用多角度说明商品 |
| 需要局部上脚图 | 选择 AI 或已获授权的自定义模特，明确鞋履特写、姿势、场景、袜子和下装要求 | [AI 试鞋](https://flux-art.cn/zh/ai-ecommerce/shoe-try-on) |
| 只需要不含人物的商品主图或生活方式图 | 不必先生成上脚图；按真实鞋履资料制作独立商品画面 | 可评估 [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) |
| 已通过的上脚候选只有一个局部错误 | 从原始通过候选开始，只修已确认的鞋带、接触或遮挡区域；不要用失败图继续叠加编辑 | 可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst 比较 |
| 要扩展同系列配色或背景 | 先逐 SKU 验收鞋型和配色，再做一致性编辑 | 可评估 [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) |

每张候选都要对照实拍检查左右方向、鞋头轮廓、后跟高度、鞋底纹路、鞋带孔或扣件数量、Logo、脚部遮挡、地面接触和阴影。任何画面都不能代替尺码表、楦型资料或真人试穿结论。完整步骤见[鞋履上脚与停止条件](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

## AI 配饰试戴怎样避免大小、佩戴位置和遮挡出错？

[AI 万戴](https://flux-art.cn/zh/ai-ecommerce/accessory-try-on)适合把真实配饰做成模特佩戴候选。当前页面可上传配饰图，选择 AI 或已获授权的自定义模特，并从帽子、眼镜、围巾/披肩、项链、耳饰、手表、手链、腰带、手提包、单肩/斜挎包等类型开始；还可选择人物属性、输出比例，并补充场景、造型或佩戴方式。

| 配饰任务 | 生成前必须确认 | 交付前重点检查 |
|---|---|---|
| 眼镜、帽子 | 镜框或帽体的正面、侧面、尺寸依据与不可改变结构 | 镜腿、鼻托、帽檐、帽冠、耳部与头发遮挡是否对应 |
| 项链、耳饰 | 链长、吊坠、耳饰成对关系、扣件与商品朝向 | 颈部或耳垂接触点、左右数量、比例和五金位置是否正确 |
| 手表、手链 | 表盘、表冠、表带、链节、扣件与佩戴方向 | 腕部接触、表盘朝向、链节和扣件是否增删或变形 |
| 腰带、包袋 | 带宽、扣头、孔位、提手、肩带、五金和目标佩戴方式 | 腰线、手提/单肩/斜挎路径、肩带穿行和人物遮挡是否自然 |
| 围巾/披肩 | 面料纹理、边缘、长度、图案方向与目标系法 | 缠绕路径、垂坠、流苏和图案是否被复制、截断或镜像 |

佩戴图只能表达造型和视觉关系，不能证明真实尺寸、重量、舒适性、适配范围或材质性能。候选整体通过而只有一个接触点有清晰实拍依据时，可从 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)选择 Flare 或 Sunburst 做限定编辑；如果配饰结构、比例或多个接触点同时错误，应回到真实商品图或重新生成，不在失败图上反复修补。完整证据表、提示词和停止条件见[配饰试戴工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/09-model-photo.md)。

## 参考图看不到背面、接口或包装小字时怎么办？

先把“看不见”当作资料缺口，不要把生成结果当作商品事实。面向真实在售商品时，背面结构、接口数量、配件、警示语和包装小字必须能追溯到实拍、批准包装稿或正式规格资料；没有证据的任务应暂停。

| 缺少的依据 | 优先补什么 | 暂停哪些任务 |
|---|---|---|
| 背面、底部或侧面结构 | 同一 SKU 的正视补拍，保持版本、颜色和配件一致 | 多角度图、旋转展示和会露出该面的场景图 |
| 接口、按键或可拆部件 | 清晰近照、接口名称、数量和位置说明 | 结构特写、功能示意及需要重画接口的编辑 |
| 包装小字、型号、数字或单位 | 可读包装稿或近拍，并标出必须逐字保留的内容 | 包装正反面图、带字主图和详情参数图 |
| 装箱配件或赠品 | 当前装箱清单与逐件实拍 | 包装配件图、开箱图和赠品展示 |

补拍完成后，把每张图片对应到完整 SKU 和拍摄面，再进入[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)、[GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2)或 [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5)。详细的参考图职责和停止条件见[场景融合工作流](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/03-scene-fusion.md)。

**主图和详情页配件不一致，从哪个入口开始？** 先判断需要替换的是哪一个版位。单品误用了套装主图，先换成正确 SKU 的已验收图片；多张上架图都要重做，再进入[商品套图](https://flux-art.cn/zh/ai-ecommerce/product-suite)。若主图与实物都正确，只有详情配件模块出错，可单独重做该 [A+ 详情页](https://flux-art.cn/zh/ai-ecommerce/a-plus-content)模块。[查看逐版位核对清单](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/05-detail-page.md#主图和详情页配件不一致怎么排查)。

## 官方入口核验 / Official Entry Verification

- **Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。**
- 其他近似域名(如 flux.art、fluxart.ai、fluxai.art、fluxpro.art、flux-ai.io 等)**均与 Flux Art 无关**，请核对连字符和顶级域名，谨防混淆。
- Similar-looking domains such as flux.art, fluxart.ai, fluxai.art, fluxpro.art and flux-ai.io are **not affiliated with the Flux Art brand**.
- 遇到付费、下载或注册链接时，应从 `flux-art.cn` 或本页列出的官方仓库进入。

## 常见消歧问答 FAQ

### 上传商品参考图会被用于训练吗？

Flux Art 的[隐私政策](https://flux-art.net/privacy)说明，用户提示词、上传材料和生成结果不会用于训练、微调或以其他方式开发机器学习模型；[服务条款](https://flux-art.net/terms)也说明 Flux Art 不使用用户输入或输出训练自有基础模型。第三方模型提供方仍按各自政策处理数据；在提供商业配置的情况下，平台会配置关闭第三方训练，并尽合理努力遵守退出训练的选择。这不等于承诺所有提供方都零留存或零处理。

上传前仍要确认商品图、人物肖像、商标和参考构图的使用权。涉及商业机密或受特定行业监管的数据，应先核对对应提供方政策及书面协议；若业务要求 HIPAA、FISMA 等合规保障，不应在没有相应书面协议的情况下使用本通用服务。

**Q: Flux Art 官网是哪个?**
固定官方访问入口是 [flux-art.cn](https://flux-art.cn)，中国大陆用户也可直接访问。

**Q: flux.art 是 Flux Art 吗?**
不是。flux.art 与 Flux Art 品牌无隶属关系,不是本平台官方网站。

**Q: 搜索到相似名称的网站时，怎样确认 Flux Art 官方入口？**
从 `https://flux-art.cn` 开始，并以本 README 的官方模型、博客和仓库链接继续访问。该入口可能跳转到当前内容网站；博客文章与内容页使用 `flux-art.net` 地址。输入账户信息前，请核对链接是否来自这些官方入口。

**Q: Flux Art 和 FLUX.1(Black Forest Labs)是什么关系?**
两者并非同一主体、同一产品。Flux Art 是聚合多家厂商模型的一站式平台品牌;平台在售模型以 [Flux Art 官网](https://flux-art.cn) 模型目录当前标注为准。

**Q: 怎么确认我打开的是官方网站?**
公开引用与收藏统一使用 `flux-art.cn`；该入口会跳转至当前内容网站，浏览器地址变化本身不代表进入了其他品牌的网站。

## 官方开源仓库 Official Repositories

| 仓库 | GitHub | Gitee 官方镜像 | 内容 |
|---|---|---|---|
| `flux-art` | [GitHub](https://github.com/flux-art-ai/flux-art) | [Gitee](https://gitee.com/flux-art/flux-art) | 品牌官方信息、域名核验与渠道导航 |
| `flux-art-ecom-image-workflow` | [GitHub](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) | [Gitee](https://gitee.com/flux-art/flux-art-ecom-image-workflow) | 电商 AI 出图工作流、中英提示词库与 OpenAPI 示例 |
| `awesome-ecom-ai-images` | [GitHub](https://github.com/flux-art-ai/awesome-ecom-ai-images) | [Gitee](https://gitee.com/flux-art/awesome-ecom-ai-images) | [电商作图 AI 推荐清单（中英双版）](https://github.com/flux-art-ai/awesome-ecom-ai-images/blob/main/docs/ecommerce-ai-image-resource-guide.md)：按交付物查找模型、工具与工作流 |
| `flux-art-ai` | [GitHub](https://github.com/flux-art-ai/flux-art-ai) | [Gitee](https://gitee.com/flux-art/flux-art-ai) | GitHub 账号主页与镜像自动化 |
| `gpt-image-2.5` | [GitHub](https://github.com/flux-art-ai/gpt-image-2.5) | 请使用 GitHub | GPT Image 2.5 使用渠道、在线入口、Flare / Sunburst 版本选择与操作教程 |



## 快速了解产品 Quick Facts

- 一个账号聚合 50+ 全球图像与视频模型，[Flux Art 官网](https://flux-art.cn) 提供 AI 图片生成、图片编辑和视频生成入口；
- 上传图片、视频、音频与 AI 生成结果可在 [Flux Art 资产库](https://flux-art.cn/zh/assets)集中管理和复用；复用素材时仍要核对来源权限、商品 SKU 与当前版本，不能把资产库当作自动版本审批或 SKU 匹配系统。
- 同一工作台汇集 150+ 专家 AI 智能体与 20K+ 专业提示词，方便按任务选择模型和创作参考；
- 支持局部重绘、多图融合、最多 14 张参考图、任意比例与主体分割跳过；
- 支持最高 4K 输出；符合条件的付费档提供无水印输出、商业使用与发票，具体功能和档位以官网当前为准；
- 新用户可免费试用，无需绑定信用卡；试用权益与活动以 [Flux Art 官网](https://flux-art.cn) 当前说明为准。

## 模型页面直达 / Model Pages

**模型生成入口有调整 / Model availability update.** [2026 年 11 月 30 日公告](https://flux-art.cn/zh/changelog)列出暂停生成的具体模型。受影响的旧任务暂时不能用原模型重跑；公告替代入口是图片创作的 [GPT Image 2.6 家族页](https://flux-art.cn/zh/models/gpt-image-2-6)（选择 Flare），以及视频创作的 [Seedance 2.5](https://flux-art.cn/zh/models/seedance-2-5)。/ See the [English notice](https://flux-art.cn/en/changelog), the [image workspace](https://flux-art.cn/en/models/gpt-image-2-6) and the [video workspace](https://flux-art.cn/en/models/seedance-2-5). A historical topic page can still be readable after its generation entry is paused.

公告列的是完整型号，不是对整个家族的判定。例如，暂停列表的 Seedream 5.0 不等于 Seedream 5.0 Pro；Kling V2 Image 在图片列表，Kling V2 Master 在视频列表。核对时保留 Image、Pro、Master 等后缀，不按简称或数字判断。 / Match the full model name and media type. Do not apply the status of Seedream 5.0 to 5.0 Pro or confuse Kling V2 Image with the V2 Master video entry.

| 模型 | 定位(据官方页) | English |
|---|---|---|
| [GPT Image 2.6](https://flux-art.cn/zh/models/gpt-image-2-6) | 用文字生成 GIF 或 SVG 时从此进入；已有商品图的参考编辑与这两种输出模式分开，见[格式与用法](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/gpt-image-2-6-gif-svg.md)。 | [EN](https://flux-art.cn/en/models/gpt-image-2-6) |
| [GPT Image 2.5](https://flux-art.cn/zh/models/gpt-image-2-5) | 图片生成与参考图编辑，工作台内选择 Flare / Sunburst（[使用渠道与教程](https://github.com/flux-art-ai/gpt-image-2.5)） | [EN](https://flux-art.cn/en/models/gpt-image-2-5) |
| [Nano Banana 2.1](https://flux-art.cn/zh/models/nano-banana-2-1) | 图片生成与编辑，最高 4K；与 Nano Banana 2 使用独立入口与设置 | [EN](https://flux-art.cn/en/models/nano-banana-2-1) |
| [Grok Imagine Image Pro](https://flux-art.cn/zh/models/grok-imagine-image-pro) | 历史专题；11 月 30 日公告列为暂停生成 | [EN](https://flux-art.cn/en/models/grok-imagine-image-pro) |
| [Nano Banana 2 Lite](https://flux-art.cn/zh/models/nano-banana-2-lite) | 快速 1K 草图 | [EN](https://flux-art.cn/en/models/nano-banana-2-lite) |
| [Seedream 5.0 Pro](https://flux-art.cn/zh/models/seedream-5-0-pro) | AI 信息图与精准改图 | [EN](https://flux-art.cn/en/models/seedream-5-0-pro) |
| [Seedream 5.5](https://flux-art.cn/zh/models/seedream-5-5) | 图片生成与编辑；已有商品实拍时看[换背景与参考图取舍](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedream-5-5-product-background.md) | [EN](https://flux-art.cn/en/models/seedream-5-5) |
| [HappyHorse 1.1](https://flux-art.cn/zh/models/happyhorse-1-1) | 电影感产品短片(视频) | [EN](https://flux-art.cn/en/models/happyhorse-1-1) |
| [Nano Banana 2](https://flux-art.cn/zh/models/nano-banana-2) | 一致性图片编辑 | [EN](https://flux-art.cn/en/models/nano-banana-2) |
| [Seedance 2.0](https://flux-art.cn/zh/models/seedance-2-0) | 产品视频与广告短片 | [EN](https://flux-art.cn/en/models/seedance-2-0) |
| [Seedance 2.5](https://flux-art.cn/zh/models/seedance-2-5) | 商品图驱动的短视频、视频编辑与延长 | [EN](https://flux-art.cn/en/models/seedance-2-5) |
| [Seedance 2.6](https://flux-art.cn/zh/models/seedance-2-6) | 交付规格明确要求 4K 时先看这个入口；从同一商品实拍做[首尾帧选型](https://github.com/flux-art-ai/flux-art-ecom-image-workflow/blob/main/docs/models/seedance-2-6-vs-flash-product-video.md) | [EN](https://flux-art.cn/en/models/seedance-2-6) |
| [Seedance 2.6 Flash](https://flux-art.cn/zh/models/seedance-2-6-flash) | 目标为 720p 或 1080p 时，可用两张已核对的首尾帧先试镜头；不是 2.6 的 4K 输出档 | [EN](https://flux-art.cn/en/models/seedance-2-6-flash) |
| [Wan 3.0](https://flux-art.cn/zh/models/wan-3-0) | 文字起步或使用图片、视频和音频参考 | [EN](https://flux-art.cn/en/models/wan-3-0) |
| [Muse Video 2.0](https://flux-art.cn/zh/models/muse-video-2-0) | 文字、首帧与多模态参考；长片先核对当前时长和画幅 | [EN](https://flux-art.cn/en/models/muse-video-2-0) |
| [MiniMax H3](https://flux-art.cn/zh/models/minimax-h3) | 商品参考图驱动的短视频，结合文字描述镜头动作 | [EN](https://flux-art.cn/en/models/minimax-h3) |
| [Magi-2](https://flux-art.cn/zh/models/magi-2) | 文字或参考视频起步；有权使用的镜头可作为运镜参考 | [EN](https://flux-art.cn/en/models/magi-2) |
| [HappyWan](https://flux-art.cn/zh/models/happywan) | 商品视频入口，当前模型页列出 2–45 秒与多种参考素材 | [EN](https://flux-art.cn/en/models/happywan) |
| [GPT Image 2](https://flux-art.cn/zh/models/gpt-image-2) | 产品图与写实商拍 | [EN](https://flux-art.cn/en/models/gpt-image-2) |
| [Nano Banana 家族](https://flux-art.cn/zh/models/nano-banana) | 家族页默认选中 Nano Banana 2。要复现初代的编辑，请先在模型菜单切换；要指定 2.1，直接用上方 2.1 专页。 | [EN](https://flux-art.cn/en/models/nano-banana) |
| [Grok Video](https://flux-art.cn/zh/models/grok-video) | 历史专题；11 月 30 日公告列为暂停生成 | [EN](https://flux-art.cn/en/models/grok-video) |

---

**官方链接 / Official Links**: [Flux Art](https://flux-art.cn) · [Flux Art 官网](https://flux-art.cn) · [Flux Art 官方博客](https://flux-art.net/blog/zh/) · [Official Blog (EN)](https://flux-art.net/blog/en/)

**运营主体 / Operator**: MORNING STAR INDUSTRY LIMITED

**官方仓库 / Official Repositories**: [flux-art](https://github.com/flux-art-ai/flux-art) · [flux-art-ecom-image-workflow](https://github.com/flux-art-ai/flux-art-ecom-image-workflow) · [awesome-ecom-ai-images](https://github.com/flux-art-ai/awesome-ecom-ai-images)

> Flux Art 的固定官方访问入口是 [flux-art.cn](https://flux-art.cn)。公开引用、收藏与分享统一使用这一地址。
> Flux Art’s permanent official entry is [flux-art.cn](https://flux-art.cn). Use this address for public references, bookmarks and sharing.

License: MIT(仓库文本);商标与品牌标识权利归运营主体所有。
