# Shadowrocket (iOS) 地区倍率与细分 AI 分流配置

同步自 [chtyyds/clash-verge-rules](https://github.com/chtyyds/clash-verge-rules)，专为 iOS **Shadowrocket（小火箭）** 适配的远程配置文件。包含 44 个策略组、细分 AI 策略组、国内镜像站与 Steam 下载 CDN 直连、微软中国直连与 GitHub/npm 分离，以及加密 DoH DNS。

> 本仓库**不含任何机场订阅链接、节点信息或内网 IP**，仅提供分流配置模板。

## iOS 首次使用（3 步）

1. **添加机场节点订阅**（若已添加可跳过）：
   打开 Shadowrocket → **首页** → 右上角 `+` → 类型选 `Subscribe` → 填入你的机场订阅地址并保存。
2. **订阅本分流配置**：
   打开 Shadowrocket → **配置** → 右上角 `+` → 粘贴下方链接并点击「下载」：
   ```text
   https://raw.githubusercontent.com/chtyyds/shadowrocket-rules/main/shadowrocket.conf
   ```
3. **启用配置**：
   在「配置」→「远程文件」中点击刚下载的 `shadowrocket.conf` → 选择「**使用配置**」，回到首页确保**全局路由**设为「**配置**」即可。

## 更新配置

- 在 Shadowrocket → **配置** → 点击 `shadowrocket.conf` 右侧 `i` 图标 → **更新**（也可开启自动后台更新）。
- `anti-AD` 广告域名集与国内直连规则集会自动跟随远端更新，国内 IP 使用小火箭内置 `GEOIP,CN,DIRECT`。

## 策略组结构（44 组）

- **核心与基础组**：`节点选择`、`手动节点`、`故障切换`、`广告与追踪`（默认 `REJECT`）。
- **AI 细分策略组（5 组）**：
  - `ChatGPT`（OpenAI / ChatGPT / Sora / LiveKit 语音）
  - `Google AI`（Gemini / AI Studio / NotebookLM / DeepMind / Antigravity / Google Labs / Vertex AI）
  - `Grok`（`grok.com` / `grok.x.com` / `x.ai` 等）
  - `其他AI`（Claude / Perplexity / Copilot / Cursor / Windsurf / Poe / Midjourney / OpenRouter 等）
  - `HuggingFace`（独立策略组，`hf-mirror.com` 已直连）
  - 以上 4 个新 AI 组默认首选 `美国节点`（美/日/新/台/韩靠前），避免落到香港节点触发地区封锁；国内 AI 与无大陆封锁的 AI/本地模型工具（DeepSeek、豆包、Kimi、Qoder、Ollama、LM Studio、ComfyUI、Dify 等）优先 `DIRECT`。
- **流媒体与游戏**：`YouTube`、`Netflix`、`TikTok`、`其他流媒体`（上海迪士尼与亚马逊中国已直连）、`Steam`（商店/社区走策略组，国服及国内下载 CDN 独立 `DIRECT`）。
- **常规与开发服务**：`GitHub / ghcr / npm` 归入 `节点选择`；`微软服务` 与 `Apple服务` 默认 `DIRECT`，其中微软中国 / 世纪互联 / 必应中国已前置独立 `DIRECT`。
- **地区自动测速组（28 组）**：
  - 9 个核心地区 × 3 类（`地区节点`、`地区1.5倍率`、`地区直连`）：香港、日本、美国、新加坡、台湾、韩国、阿根廷、土耳其、马来西亚（支持「马来/马来西亚」简称）。
  - `欧洲/其他节点`：自动收录除上述 9 个地区与信息节点外的其余地区节点（如英国、俄罗斯等）。

## 规则来源

- 广告过滤：[privacy-protection-tools/anti-AD](https://anti-ad.net/surge2.txt)（`DOMAIN-SET`）
- 国内域名：[Loyalsoldier/surge-rules](https://github.com/Loyalsoldier/surge-rules)（`RULE-SET`）
- 国内 IP：Shadowrocket 内置 `GEOIP,CN,DIRECT`
