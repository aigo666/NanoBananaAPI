# Google Nano Banana 3 × OmniAll

> **Google Nano Banana 3**（模型 ID：`gemini-nano-banana-3`）已在 [OmniAll](https://omniall.ai) 上线。  
> 面向设计、素材与自动化出图：**最高 8K、透明背景、超分、多图层，以及 PDF / 视频多模态参考**。  
> OmniAll 提供 **OpenAI Images / Gemini 原生 / Chat** 三套兼容入口，一套 Key 即可接入。

| 项目 | 说明 |
|------|------|
| 模型 | `gemini-nano-banana-3` |
| 定价（以[模型广场](https://omniall.ai/pricing)为准） | **约 $0.0148 / 张（约 ¥0.1）**，**8K 同价** |
| API Base | `https://api.omniall.ai` |
| 控制台 / 文档 | [omniall.ai](https://omniall.ai) · [docs.omniall.ai](https://docs.omniall.ai) |
| 异步队列 | **不支持**（同步返回图像结果） |

---

![OmniAll · Google Nano Banana 3](https://image.xgapiproxy.win/images/openai/2026/12/10/5f5b4962-e29d-459a-96b7-6f16239a80ff.jpg)

## 为什么选 Banana 3

相对常见文生图模型，Banana 3 把「出图质量」和「生产向能力」绑在一起：

1. **超清文生图（最高 8K）** — `image_size` / `imageSize` 可选 `1K` / `2K` / `4K` / `8K`
2. **原生透明背景** — `background: TRANSPARENT`，适合贴纸、抠图、合成
3. **超分放大** — 直超分（`task: UPSCALE`）或「图 + 提示词」修复增强
4. **多图层 / SVG 路由** — 提示词拆层（推荐）；`SVG_LAYERING` 需注意当前限制
5. **多模态参考** — 参考图、PDF、短视频均可参与生图

OmniAll 侧重点：

- **协议齐全**：同一模型可走 Generations、Gemini 原生、`/v1/chat/completions`
- **字段对齐**：OpenAI 风格字段会映射到 Gemini `imageConfig` / `responseFormat`
- **计费直观**：按张计费场景下 **8K 与低档同价**（以广场标价为准）

---

## OmniAll 对接方式（三选一）

鉴权统一：

```http
Authorization: Bearer <YOUR_OMNIALL_API_KEY>
```

模型名统一：

```text
gemini-nano-banana-3
```

### 1）OpenAI Images · Generations（最常用）

```http
POST https://api.omniall.ai/v1/images/generations
Content-Type: application/json
```

顶层字段：`prompt`、`image`、`image_size`、`aspect_ratio`、`background`、`task`、`output_format` 等。

```json
{
  "model": "gemini-nano-banana-3",
  "prompt": "晨光下的海边灯塔，电影感宽画幅，超清细节",
  "image_size": "8K",
  "aspect_ratio": "16:9",
  "n": 1
}
```

适合：已有 OpenAI SDK / 兼容客户端，希望改 `model` + Base URL 就能用。

### 2）Gemini 原生 · generateContent

```http
POST https://api.omniall.ai/v1beta/models/gemini-nano-banana-3:generateContent
Content-Type: application/json
```

关键结构：

- `contents[].parts[]`：文本 / `inlineData`（图、PDF、视频）
- `generationConfig.imageConfig`：`imageSize`、`aspectRatio`、`background`、`task`
- `generationConfig.responseModalities`：需包含 `IMAGE`
- `generationConfig.responseFormat.image.mimeType`：如 `image/png`

适合：深度使用 Gemini 生态、需要 `imageMetadata.referenceType`（如 `BASE_IMAGE` / `MASK`）等原生能力。

### 3）Chat 生图 · chat/completions

```http
POST https://api.omniall.ai/v1/chat/completions
Content-Type: application/json
```

图像参数放在 `extra_body.google`：

```json
{
  "model": "gemini-nano-banana-3",
  "stream": false,
  "messages": [
    { "role": "user", "content": "一只橙色柴犬贴纸，干净边缘，适合合成" }
  ],
  "extra_body": {
    "google": {
      "image_config": {
        "aspect_ratio": "1:1",
        "image_size": "2K",
        "background": "TRANSPARENT"
      },
      "response_format": {
        "image": { "mimeType": "image/png" }
      }
    }
  }
}
```

多模态时，在 `messages[].content` 中使用：

| 类型 | Chat 字段 |
|------|-----------|
| 参考图 | `type: "image_url"` |
| PDF | `type: "file"` + `filename` + `file_data`（可为 URL） |
| 视频 | `type: "video_url"`，**值为字符串 URL**（不要包成 `{ "url": "..." }`） |

适合：Agent / 对话式工作流，一次对话里混排文本与素材。

### 字段对照速查

| OpenAI Images / Chat | Gemini 原生 |
|----------------------|-------------|
| `image_size` | `generationConfig.imageConfig.imageSize` |
| `aspect_ratio` | `imageConfig.aspectRatio`（**UPSCALE 时禁止**） |
| `background` | `imageConfig.background` |
| `task` | `imageConfig.task`（`UPSCALE` / `SVG_LAYERING`） |
| `output_format`（如 `png`） | `responseFormat.image.mimeType` |
| `image` / `image_url` | `parts[].inlineData`（可加 `imageMetadata.referenceType`） |

---

## 五大场景怎么调

### ① 8K 文生图

- Generations：`prompt` + `image_size: "8K"` + 可选 `aspect_ratio`
- Chat：`extra_body.google.image_config.image_size: "8K"`
- 原生：`imageConfig.imageSize: "8K"`，且 `responseModalities` 含 `IMAGE`

### ② 透明背景

- 设 `background: "TRANSPARENT"`（大小写不敏感）
- 建议同时指定 PNG：`output_format: "png"` 或 `mimeType: "image/png"`
- 典型用途：贴纸、图标、电商主图抠底

### ③ 超分

**Mode A · 直超分（`task: UPSCALE`）**

- 只传输入图，**不要**再带文案提示
- **不要**传 `aspect_ratio` / `aspectRatio`
- 用 `image_size` 指定目标分辨率；冲 8K 时建议输入图本身 ≥ 2K

```json
{
  "model": "gemini-nano-banana-3",
  "task": "UPSCALE",
  "image": "https://example.com/input-2k.png",
  "image_size": "8K"
}
```

**Mode B · 提示词超分 / 修复**

- 传「图 + 文案」，**不要**设 `UPSCALE`
- 适合旧照修复、细节增强、保持构图下提清晰度

### ④ 多图层

- **推荐**：参考图 + 明确拆层提示词（前/中/背景、主体与装饰），**不必**设 `task`；成功时可能返回多张图
- `task: "SVG_LAYERING"`：矢量分层路由；**当前 `generateContent` 路径可能返回 400**（见注意事项），日常拆层请优先用提示词多图层

### ⑤ PDF / 视频参考

- 纯参考图：三端均可
- **PDF / 视频优先原生或 Chat**（Generations 侧重图片字段）
- 原生 PDF：`inlineData.mimeType: "application/pdf"`，`data` 为**无前缀** Base64
- Chat 视频：

```json
{
  "type": "video_url",
  "video_url": "https://example.com/clip.mp4"
}
```

---

## 注意事项（必读）

1. **没有异步任务队列**  
   Banana 3 在 OmniAll 上是同步生图接口，请按同步超时配置客户端（长耗时请求建议提高 timeout）。

2. **UPSCALE 约束不要混用**  
   `task: UPSCALE` 时：无文案、无画幅、必须有输入图。提示词超分则不要带 `UPSCALE`。

3. **`SVG_LAYERING` 可能失败**  
   实测可能报：`Multi-turn requests are not supported when image_config.task is SVG_LAYERING.`  
   生产环境请优先用「提示词多图层（4a）」。

4. **透明背景请用 PNG**  
   只设 `TRANSPARENT` 而不指定 PNG，可能得不到预期透明通道。

5. **Chat 视频字段形态**  
   `video_url` 必须是**字符串**，不要写成对象 `{ "url": "..." }`。

6. **原生 inlineData**  
   Base64 **不要**带 `data:` 前缀；`mimeType` 需与真实类型一致（图 / PDF / `video/mp4`）。

7. **计费与 token 参考（实测量级）**  

   | 档位 | IMAGE 输出 token（参考） |
   |------|--------------------------|
   | 1K | 1120 |
   | 2K | 1680 |
   | 4K | 3780 |
   | 8K | 11340 |

   多图层按张累加。OpenAI / Chat 看 `usage.completion_tokens`；原生看 `usageMetadata` 中 IMAGE 明细。  
   **广场标价「按张 / 8K 同价」以 [定价页](https://omniall.ai/pricing) 为准。**

8. **MASK 等高级参考类型**  
   原生路径可通过 `imageMetadata.referenceType` 声明；OpenAI Generations 侧重通用 `image` 字段。复杂蒙版工作流优先原生协议。

9. **不要暴露上游厂商域名 / 渠道名**  
   对客集成请只使用 OmniAll 文档与 `api.omniall.ai`，模型名用 `gemini-nano-banana-3`。

---

## 最小可跑通示例（curl）

```bash
curl https://api.omniall.ai/v1/images/generations \
  -H "Authorization: Bearer $OMNIALL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemini-nano-banana-3",
    "prompt": "Clean product poster, soft studio light, premium SaaS style",
    "image_size": "2K",
    "aspect_ratio": "2:3",
    "n": 1
  }'
```

---

## 延伸阅读

- 中文概述：[Nano Banana 3](https://docs.omniall.ai/zh-CN/api-reference/image-gemini-banana3)
- Generations / 原生 / Chat 完整请求与返回：见文档侧栏对应 endpoints
- 模型与价格：[omniall.ai/pricing](https://omniall.ai/pricing)

---

## 一句话总结

**Google Nano Banana 3** 把 8K、透明底、超分、拆层和 PDF/视频参考收敛到一个模型；**OmniAll** 用三套兼容协议把它接到你现有的 OpenAI / Gemini / Agent 工作流里——改 Base URL 与模型名即可开始，注意 UPSCALE 约束、`SVG_LAYERING` 限制与同步超时即可稳定上线。
