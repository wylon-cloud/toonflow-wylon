# Toonflow-Wylon 使用指南

[返回 README](../README.zh-CN.md) · [English](USAGE.md)

本指南介绍用于 **Toonflow 2.0.10** 的 `wylon.ts` 内置四个模型。账户刷新列表中出现的其他模型不会自动获得支持。适配器使用宿主注入的 SDK 类型及工具，无本地导入、构建产物或 Bun 运行时依赖。

## 图片生成

输入文本提示词，根据需要选择模型。本适配器的图片生成不接受参考图、蒙版或负向提示词。

| 模型 | 生成方式 | 尺寸（宽 × 高） |
| --- | --- | --- |
| `Qwen/Qwen-Image-2.1` | 默认同步，可选异步 | `server_default`、`1536x2752`、`1696x2528`、`1792x2400`、`2048x2048`、`2400x1792`、`2528x1696`、`2752x1536` |
| `MiniMaxAI/MiniMax-H3-Image-Biren` | 同步 | 仅 `server_default` |

**Qwen 示例：** 选择 `2048x2048`，输入“日出时分的海边小书店，温暖光线，手绘插画，无文字”，即可生成一张带 Wylon 服务端水印的正方形 PNG。同步和异步模式均可设置 `0` 到 `4294967295` 的整数种子。保留 `-1` 则不提交种子。

**MiniMax H3-Image-Biren：** 输入提示词即可生成图片。如果旧画布的 H3 生图模型 ID 缺少 `-Biren` 后缀，请先在图片节点手动选择 **MiniMax H3-Image-Biren**。适配器仅向同步生图接口提交 `model` 和 `prompt`，不提供种子、画质、精确尺寸或高级 JSON 选项。

Toonflow 2.0.10 显示的通用比例 `16:9` 不会提交给 Wylon。选择精确尺寸时以该尺寸为准；选择 `server_default` 时省略尺寸，由 Wylon 决定。切换模型后，Toonflow 可能自动选择第一个数值尺寸，请确认尺寸后再生成。

**旧画布：** Qwen-Image-2512 已下线。已保存的异步任务可在结果有效期内通过原节点的**复查任务**获取结果。如需重新生成，请手动选择当前模型和尺寸。旧 Qwen-Image-2.1 节点如有负向提示词，请先复制需要保留的内容，再进入图片设置清空该字段；清空后字段会自动隐藏。

## 视频生成

| 模式 | 模型及输入 | 提示词示例 |
| --- | --- | --- |
| 文生视频 | H3，无帧输入 | 一只纸船漂过平静池塘，镜头缓慢移动。 |
| 帧动画 | H3，专用首帧/尾帧输入 | 从首帧开始，平滑展现尾帧中的场景。 |
| 混合参考 | Ref2VA，图片/视频参考，可附加音频 | 保持 `<Picture 1>` 的角色，参考 `<Video 1>` 的运动，以 `<Audio 1>` 作为音频参考。 |

`MiniMaxAI/MiniMax-H3` 支持文本、首帧、尾帧或首尾帧生成。混合参考请选择 `MiniMaxAI/MiniMax-H3-Ref2VA`，并至少提供一张图片或一段视频。参考文件**合计最多 12 个**，其中图片最多 9 张、视频最多 3 段、音频最多 3 段。例如，已有 9 张图片和 3 段视频时，不能再添加独立音频文件。

视频均采用异步生成，输出为 **整数 5–15 秒、768p**。API 支持 `21:9`、`16:9`、`4:3`、`1:1`、`3:4`、`9:16`。`server_default` 省略比例；`adaptive` 同样省略比例，仅用于至少有一帧输入的 H3。

Toonflow 2.0.10 的视频比例菜单固定为 `16:9`、`9:16`、`1:1`、`4:3`、`3:4`。适配器接受程序传入的 `21:9` 和符合条件的 `adaptive`，但此图形界面无法选择这两项。

## 参考媒体

完整的 JSON 请求体（含提示词与 Base64 数据）不能超过 **64 MiB**（67,108,864 字节）。Base64 编码后体积约增加三分之一；超限时请减少参考文件或缩小文件体积。下文的文件大小采用十进制 MB（1 MB = 1,000,000 字节）。

### 图片

支持 SDK URL、base64 和 binary 图片输入，**每张最大 30 MB**。每边尺寸须为 **300–5760 像素**，宽高比为 **0.4–2.5**。

远程图片在创建任务前通过宿主 fetch 工具限量流式读取，可取消，超时为 120 秒。请求拒绝重定向，不携带 Authorization、Cookie 或 Referrer。宿主图片检查器接收已读取字节进行校验，再向 Wylon 提交原始已验证公网 HTTPS URL；后续内容及可访问性仍由服务端验证。

### 视频 URL

参考视频必须已有**公网 HTTPS URL**。在 Ref2VA 设置中使用 **Reference video URLs / 参考视频 URL（每行一个）**（`reference_video_urls`），每行一条。适配器不会上传文件。

仅使用视频 URL 时，不连接原生参考输入，仍选择 **MiniMax H3 Ref2VA** 模型，并在宿主生成模式中选择**文生视频**。此入口实际仍向 Ref2VA 提交 `reference_video` 内容，不会切换为 H3 纯文生视频模型。连接原生图片/音频时，选择**混合参考**。Ref2VA 始终要求至少一张图片或一段视频，此入口不支持纯音频生成。

不要连接本地视频节点：Toonflow 2.0.10 会读取工作区视频并转成 base64，适配器会拒绝此输入。本地素材需先自行托管。不支持 binary/base64 视频、本地文件、localhost、字面私有 IP、带用户名密码的 URL 或非 HTTPS 协议。

手动 URL 排在程序传入的 SDK URL 视频之后，合计最多三段。按提交顺序使用 `<Video 1>`、`<Video 2>`、`<Video 3>`。手动 URL 不会创建画布参考选择项。签名 URL 必须在 Wylon 读取时仍有效；过期后应从来源获取新地址。

服务端要求为 **MP4/MOV、最大 50 MB、单段 2–15 秒、总时长最多 15 秒**。远程文件大小/时长、参考视频尺寸/帧率及编码适配性由服务端验证；适配器不会下载并完整解码输入视频。

URL 校验拒绝本地名称及字面私有地址，包括末尾带点的绝对 DNS 名称。域名解析及网络访问控制由宿主与服务端负责；此校验不能防止 DNS 重绑定。

### 音频

支持通过公网 HTTPS URL 或内存传入 WAV/MP3，**每个文件最大 15 MB、单段 2–15 秒、总时长最多 15 秒**。适配器检查内存数据大小和可解析的 WAV 时长，并将内联 `audio/wave` 以 `audio/wav` 提交。远程文件和解码后的时长由 Wylon 检查。

每段参考视频中被模型采用的音轨都占用 **3 段参考音频**中的一个名额，视频本身仍只计作一个文件。Wylon 会在读取视频后检查音轨。

**Toonflow 原生音轨提取输出 M4A，连接前须先转换为 API 支持的 WAV/MP3。** Ref2VA 仍需同时提供图片或视频。图片和音频可连接原生输入；视频使用上述 URL 字段。

## 参考标签与画布顺序

原版 Toonflow 2.0.10 使用显式 H3 标签：`<Picture N>`、`<Video N>`、`<Audio N>`。各类素材独立编号，对应实际提交数组；首尾帧标记转换为“首帧/尾帧”。已有显式标签保持原样。

当宿主提供顶层 `referenceOrder` 元数据时，适配器会按画布顺序转换 Toonflow 的 `{{ref N}}`，支持不同媒体交错排列。缺少映射或素材时，在创建任务前失败；适配器不会猜测画布顺序或冒用内置供应商 ID。

原版 2.0.10 只对内置供应商白名单转发 `referenceOrder`，不包含 Wylon。因此请使用显式标签，或应用下方可选补丁，让连接的图片/音频可使用原生 @ 选择器。手动视频 URL 仍需显式 `<Video N>` 标签。

标签语法依据 [H3 上游文档](https://huggingface.co/docs/diffusers/main/en/api/pipelines/minimax_h3)。Wylon 未说明参考视频内嵌音频是否影响独立音频编号。具体参考效果及编号组合行为仍由模型决定。

## 高级请求参数

Qwen-Image-2.1 和两个视频模型均可将**种子**设为 `0` 到 `4294967295` 的整数；保留 `-1` 表示省略。只有视频模型可设置负向提示词。**高级 JSON**（`extra_parameters`）仅允许以下字段：

| 模型 | 允许的高级字段 |
| --- | --- |
| Qwen-Image-2.1 | `user`；兼容字段：`output_compression`（0–100）、`background`（`auto` 或 `opaque`）、`quality`、`style`、`user_id`、`moderation`（`auto` 或 `low`）、`stream`（仅 `false`）、`partial_images`（仅 `0`） |
| 仅同步 Qwen-Image-2.1 | `response_format`：`url` 或 `b64_json` |
| 视频 | `safety_identifier`、`execution_expires_after`（正整数） |

Wylon V1 接受兼容字段，但这些字段不会影响生图结果。安全标识不要包含直接身份信息。内联 base64 图片结果直接解码为二进制资源，无须再次下载，**解码后上限 50 MiB**。仅同步图片接口允许最大 **96 MiB** 的 JSON 响应。

## 恢复与故障排除

创建 POST **只发送一次**，不会自动重试 POST。异步生成接单后先保存任务 ID、模型及媒体类型，再开始轮询。恢复数据不含密钥、提示词、媒体或签名 URL。恢复仅查询原任务；每次轮询都检查响应任务 ID 和媒体类型。

| 情况 | 处理方法 |
| --- | --- |
| 导入失败 | 确认 Toonflow 2.0.10，并导入源码 `wylon.ts`，不要选择 ZIP 或编译后的 JavaScript。 |
| 鉴权失败 | 在宿主凭据界面检查 Wylon 密钥及账户权限，切勿把密钥贴到 Issue。 |
| 参考素材校验失败 | 检查媒体限制；将连接的本地视频改为 URL 字段；原版宿主使用显式标签。 |
| 错误提示包含 `content[n]` | 提示词为 `content[0]`，其余素材从 1 开始，依次按图片、视频、音频排列。请逐项检查提示中的位置。 |
| HTTP 429 | 请求频率超限时拉开请求间隔；并发超限时等待运行中的任务完成。 |
| 同步图片已生成但下载失败 | 同步生成没有可复查的任务 ID。请先核对用量，避免重复生成产生额外费用。 |
| 已接单的异步任务停止等待或下载 | 在结果有效期内点击原节点的**复查任务**，恢复已有任务，不要新建生成来恢复结果。 |
| 视频超过下载上限 | 适配器执行受支持宿主的 100 MiB 持久化上限。恢复可重试原任务，但无法绕过此限制。 |

轮询间隔从 **1 秒逐步增至 10 秒**，总预算为 **15 分钟**，包括查询超时、重试及等待。同步图片创建请求最长 **180 秒**；其他 HTTP 请求最长 **120 秒**，剩余轮询预算更短时，以剩余时间为限。结果下载使用独立的请求超时。

查询任务和下载结果最多重试两次。遇到 HTTP 429 时，适配器优先按 `Retry-After`（秒数或 HTTP 日期）等待；响应头缺失或无效时，两次重试前分别等待约 2 秒和 4 秒。若指定等待时间超过 60 秒或将耗尽轮询预算，适配器直接提示错误，不会提前重试。

失败、取消或过期任务会停止等待；成功任务仍需等待结果文件可用。下载上限为**图片 50 MiB / 视频 100 MiB**，与 Toonflow 2.0.10 的 100 MiB 持久化上限一致。声明长度超限时读取前拒绝；没有长度信息的流式响应同样限量。MP4 音轨保留。

取消只中断本地等待，不取消云端任务或退款。创建响应不明确时，不应自动再次发送 POST；先检查宿主已有任务信息，再决定是否创建新生成。

## 凭据与网络传输

通过供应商凭据界面配置密钥，由宿主管理存储。API 鉴权只发往固定的 `https://api.wylon.cn/v1`。结果下载拒绝重定向，不携带 Authorization、Cookie 或 Referrer；二进制资源由 Toonflow 保存。密钥不要写入提示词、导出工作流或供应商源码。敏感报告参阅 [SECURITY.zh-CN.md](../SECURITY.zh-CN.md)。

## 可选原生引用选择器补丁

附带的 [`toonflow-v2.0.10-reference-order.patch`](../compat/toonflow-v2.0.10-reference-order.patch) 仅在 `apps/server/src/utils/media/generation.ts` 的 `prepareRequest` 白名单中添加 `wylon`，保留宿主校验。这是独立于供应商导入的可选**宿主源码修改**。显式原生标签无需补丁即可使用；打包二进制安装需要兼容的上游版本或源码构建。

仅对明确选定的 **v2.0.10 Git 源码目录**，安装 Python 3 与 Git 后，在本供应商仓库中执行：

```sh
python3 compat/apply-reference-order-patch.py --host-root "/absolute/path/to/Toonflow-app"
```

Windows PowerShell 使用 `python compat/apply-reference-order-patch.py --host-root 'C:\Projects\Toonflow-app'`。脚本支持含空格路径，以 UTF-8 输出路径和诊断，并保留 CRLF/LF 换行和已有 BOM。该步骤需要带标签的源码检出与 Git；普通桌面安装导入供应商不需要 Python 或此补丁。

脚本要求 HEAD 上有 `v2.0.10` 标签，且源码行与预期完全一致；源码有歧义/变化或备份冲突时拒绝修改，重复执行安全。它保留源码权限，写入 `generation.ts.wylon-reference-order.bak`，只打印路径。应用后重启宿主后端。撤销时使用备份覆盖 `generation.ts` 并重启。

源码依据：[GUI 引用路径](https://github.com/HBAI-Ltd/Toonflow-app/blob/v2.0.10/packages/nodes/videoGenerationNode/src/index.vue#L242) · [后端引用转换与白名单](https://github.com/HBAI-Ltd/Toonflow-app/blob/v2.0.10/apps/server/src/utils/media/generation.ts#L84)。

## 更新与卸载

更新前保留旧版供应商文件，并按 Toonflow 正常流程备份工作区。进入**设置 → 媒体模型**，打开已有 Wylon 供应商的**编辑供应商代码**，以新版 `wylon.ts` 的完整内容替换原代码并保存，再核对模型及设置，保留已保存任务和媒体。新增供应商的文件导入会拒绝已安装的同名供应商并返回 HTTP 409。生成进行中避免更新供应商或修改宿主源码。

通过宿主删除供应商。凭据使用宿主管理功能单独处理，保留仍需使用的工作区及媒体文件。删除兼容工具前，先用备份撤销可选宿主补丁。

## 开发与打包

开发需要 **Node 22.23.x**、npm、**Python 3.9+** 与 Git。在仓库根目录执行：

```sh
npm ci --ignore-scripts
npm run typecheck
npm run package
```

启动器在 macOS 使用 `python3`、Windows 使用 `python`，可用 `PYTHON` 指定 Python 3 可执行文件路径。普通安装仅导入 `wylon.ts`，无须单独安装 Python 或 Node。

`types/provider.d.ts` 是用于本地开发的手写 **v2.0.10 契约子集**，实际导入单文件供应商时由 Toonflow 注入真实 SDK。宿主字段及 `MEDIA_TASK_FAILED` 保持上游拼写。新 Wylon 恢复记录使用 version 2 与 `task_id`，旧版 version 1 的 `taskId` 继续兼容。

`npm run package` 生成 `dist/Toonflow-Wylon-0.3.0.zip` 及 `.sha256` 校验文件。解压后仅需导入 `wylon.ts`，源码包可独立开发，无须相邻项目。打包使用明确白名单，拒绝符号链接/Windows reparse point，并扫描常见凭据和签名链接；启发式检查无法识别全部秘密，分享前仍需审阅归档。

自有字段、上游协议及恢复格式规则见 [API 与命名规范](API_CONVENTIONS.zh-CN.md)。

贡献及打包说明见[贡献指南](../CONTRIBUTING.zh-CN.md)，版本变更见[更新记录](../CHANGELOG.zh-CN.md)。
