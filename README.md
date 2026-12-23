# 可灵 Kling 视频 API 调用教程：用 TryAllAPI 做异步文生/图生视频

> **Kling（可灵）** 在聚合站上的主视频卡模型 ID 多为 **`kling-video`**（另有极速档 `kling-3.0-turbo`、延长档 `kling-video-extend` 等）。本文记录如何通过 **[TryAllAPI](https://tryallapi.com/)**，从模型广场选型、读价格字段，到文生视频 / 图生视频异步任务的接入骨架。价格与分组倍率**以页面实时为准**；示例仅为请求形态说明，未跑通真实出片。

> 📊 **实测汇总**：本文模型 `kling-video` 的实时价格、分组倍率与模型广场实操截图核验见 [tryallapi-hub 专页](https://xianyu110.github.io/tryallapi-hub/models/kling-video.html)；全部 278 个在架模型目录见 [全模型实测汇总](https://xianyu110.github.io/tryallapi-hub/)。

**Keywords:** Kling · 可灵视频 API · TryAllAPI · 异步视频生成 · `kling-video` · `/kling/v1/videos/text2video`

---

## 目录

- [为什么用聚合站调视频模型](#一为什么用聚合站调视频模型)
- [在模型广场找到 Kling](#二在模型广场找到-kling)
- [模型怎么选：kling-video vs turbo vs extend](#三模型怎么选kling-video-vs-turbo-vs-extend)
- [价格怎么读](#四价格怎么读)
- [调用流程：Key → 创建 → 轮询](#五调用流程key--创建--轮询)
- [curl 最小示例](#六curl-最小示例)
- [常见注意](#七常见注意)
- [FAQ](#faq)
- [小结与试用入口](#八小结与试用入口)

---

## 一、为什么用聚合站调视频模型

视频生成几乎都是 **异步任务**：先创建拿 `task_id`，再轮询到成功后取成片。业务若还要同时接 Claude / GPT / 其他厂商视频，为每家维护 Key 与签名成本很高。

[TryAllAPI](https://tryallapi.com/) 这类聚合站的常见价值：

1. **统一鉴权**：Bearer Key + 切换 `model`；
2. **广场可对照**：文生 / 图生 / 多图参考 / 延长等 endpoint 类型写在详情卡；
3. **分组计价可读**：Kling-1 / Kling-2 等倍率与按次字段同屏。

注册试用：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)。

---

## 二、在模型广场找到 Kling

打开 [价格页](https://tryallapi.com/pricing) / 模型广场，供应商选 **Kling**，标签筛 **异步 / 视频 / 参考生视频**。详情卡截图如下：

![可灵 Kling-video 模型广场详情卡：三端点与 Kling-2 分组价格表](docs/model-square.png)

截图里详情卡要点（与广场文案一致）：

| 字段 | 内容 |
| --- | --- |
| **模型 ID** | `kling-video` |
| **供应商** | Kling |
| **描述 gist** | 文生视频、图生视频、视频续写；多版本（含 Video-O1、V1.0–V2.6）；std / pro；时长常见 5 / 10 / 15 秒；部分版本支持音频与音色 |
| **标签** | 异步、视频、参考生视频 |
| **API** | `POST /kling/v1/videos/text2video`；`POST /kling/v1/videos/image2video`；`POST /kling/v1/videos/multi-image2video` |
| **计费** | 按次；分组 **Kling-2**（详见下表） |

同屏可见：`kling-3.0-turbo`、`kling-video-extend` 等。UI 品牌可能为 momoAPIPro；产品以 tryallapi.com 为准。

---

## 三、模型怎么选：kling-video vs turbo vs extend

只根据广场可见信息对照：

| 模型 ID（可见） | 怎么理解（接入视角） |
| --- | --- |
| **`kling-video`** | 主视频卡；endpoint 类型含文生 / 图生 / 多图参考 |
| **`kling-3.0-turbo`** | 轻量极速档；endpoint 类型为 `3.0turbo-文生视频` / `3.0turbo-图生视频`（path 形态不同） |
| **`kling-video-extend`** | 视频延长；endpoint 类型 Video extend |

默认先锁 `kling-video`；要吞吐再试 turbo；要加长再走 extend。**path 随 endpoint 类型变化**，换档时对照详情卡，不要假设与 Seedance 同 path。

---

## 四、价格怎么读

截图「分组价格」挂在 **Kling-2**，按 **模型版本 / 模式 / 时长 / 音频 / 音色** 分档（**以页面实时为准**）。复现如下：

### kling-v2-5-turbo

| 模式 | 时长 | 音频 | 音色 | 价格 |
| --- | --- | --- | --- | --- |
| std | 5s | — | — | **$0.3750** |
| std | 10s | — | — | **$0.7500** |
| pro | 5s | — | — | **$0.6250** |
| pro | 10s | — | — | **$1.250** |

### kling-v2-6

| 模式 | 时长 | 音频 | 音色 | 价格 |
| --- | --- | --- | --- | --- |
| std | 5s | — | — | **$0.3750** |
| std | 10s | — | — | **$0.7500** |
| pro | 5s | — | — | **$0.6250** |
| pro | 10s | — | — | **$1.250** |
| pro | 5s | 是 | — | **$1.250** |
| pro | 10s | 是 | 否 | **$2.500** |
| pro | 5s | 是 | 是 | **$1.500** |
| pro | 10s | 是 | 是 | **$3.000** |

### kling-v3（按时长区间 3–15s，按秒计价）

| 模式 | 时长 | 音频 | 音色 | 价格 |
| --- | --- | --- | --- | --- |
| std | 3–15s | — | — | **每秒 $0.1500** |
| std | 3–15s | 是 | — | **每秒 $0.2250** |
| pro | 3–15s | 否 | — | **每秒 $0.2000** |
| pro | 3–15s | 是 | — | **每秒 $0.3000** |

说明：请求体里的 `"model"` 仍填广场卡 ID **`kling-video`**；上表「模型版本」是详情卡内的计费分档（如 `kling-v2-6`），具体如何映射到请求字段**对照控制台详情卡**。相邻卡 `kling-3.0-turbo` / `kling-video-extend` 请打开各自详情读价。

---

## 五、调用流程：Key → 创建 → 轮询

公开 `supported_endpoint` 中，与 `kling-video` 相关的创建 path 为：

| 广场 endpoint 类型 | method | path |
| --- | --- | --- |
| Text to video | POST | `/kling/v1/videos/text2video` |
| Image to video | POST | `/kling/v1/videos/image2video` |
| Multi-image reference to video | POST | `/kling/v1/videos/multi-image2video` |
| Video extend（extend 卡） | POST | `/kling/v1/videos/video-extend` |
| 3.0turbo 文生（turbo 卡） | POST | `/kling/text-to-video/{model}` |
| 3.0turbo 图生（turbo 卡） | POST | `/kling/image-to-video/{model}` |

流水线概念：

```text
控制台创建 API Key（分组覆盖 Kling-2 等）
  → POST 上表对应 path（Bearer）
  → 拿 task_id / id
  → 轮询查询（具体 GET path 对照控制台 / 模型广场详情卡，勿臆造）
  → 成功后取视频 URL
```

轮询查询 path 若详情卡未写清，优先打开控制台文档或 Apifox，**不要**假设与豆包 Seedance 的 `/api/v3/contents/generations/tasks` 相同。

---

## 六、curl 最小示例

占位 Key `sk-xxx`。请求体字段以控制台示例为准；下列仅保证 path / model 与广场一致。

### 1）文生视频（kling-video）

```bash
curl -sS -X POST 'https://tryallapi.com/kling/v1/videos/text2video' \
  -H 'Authorization: Bearer sk-xxx' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "kling-video",
    "prompt": "A cyclist riding through neon city rain at night, cinematic, 5s."
  }'
```

### 2）图生视频（骨架）

```bash
curl -sS -X POST 'https://tryallapi.com/kling/v1/videos/image2video' \
  -H 'Authorization: Bearer sk-xxx' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "kling-video",
    "prompt": "Camera slowly pushes in, keep subject identity."
  }'
```

图生通常还需要图片 URL / base64 等字段——**名称与嵌套结构请对照控制台详情卡**，本文不编造。

### 3）轮询（占位）

```bash
# 查询 path / 字段名以控制台为准；以下仅为「异步任务要轮询」的提醒骨架
TASK_ID='替换为创建返回的 id'
# curl -sS -X GET "https://tryallapi.com/<对照控制台的查询path>/${TASK_ID}" \
#   -H 'Authorization: Bearer sk-xxx'
```

---

## 七、常见注意

1. **异步**：创建 ≠ 出片；务必轮询或接 Webhook（若提供）。
2. **path 随卡变化**：`kling-video` 走 `/kling/v1/videos/...`；turbo 走 `/kling/text-to-video/{model}` 形态。
3. **时长与版本**：描述提到 5/10/15 秒与多版本；写死常量前先读详情卡。
4. **分组**：快照 Kling-2 x1.7；令牌分组不对会 403。
5. **合规**：素材授权、AI 生成标识、当地法规。

---

## FAQ

### Kling 主模型 ID 是什么？

广场主视频卡为 **`kling-video`**。另有 **`kling-3.0-turbo`**、**`kling-video-extend`** 等可见 ID。

### 文生视频 endpoint 是什么？

公开映射：`POST /kling/v1/videos/text2video`（endpoint 类型 Text to video）。Base：`https://tryallapi.com`。图生为 `/kling/v1/videos/image2video`。

### 轮询 path 为什么不写死？

公开 `supported_endpoint` 快照主要给出了 **创建** path；查询 path 请 **对照控制台 / 模型广场详情卡**，避免与其他厂商视频协议混淆。

### 如何试用 TryAllAPI？

首页：[https://tryallapi.com/](https://tryallapi.com/)；注册：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)。

---

## 八、小结与试用入口

把可灵接到业务里，核心是：**确认 `kling-video`（或 turbo/extend）与对应 endpoint path → 读懂按次字段与 Kling 分组 → 异步创建并对照控制台轮询出片**。

| 资源 | 链接 |
| --- | --- |
| TryAllAPI 首页 | [https://tryallapi.com/](https://tryallapi.com/) |
| 注册试用（aff） | [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A) |
| 实测汇总（本文模型） | [tryallapi-hub · kling-video](https://xianyu110.github.io/tryallapi-hub/models/kling-video.html) |
| 价格页 | [https://tryallapi.com/pricing](https://tryallapi.com/pricing) |

详情卡截图见 `docs/model-square.png`。控制台与文档更新后以线上为准。

---

## License

本文档以个人接入笔记形式发布，示例代码可自由复用。截图与模型广场文案归原平台；价格以实时页面为准。TryAllAPI 为第三方聚合，非快手 / Kling 官方产品。
