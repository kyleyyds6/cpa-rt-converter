# CPA RT Converter

一个无需安装、直接在浏览器中运行的 Codex Refresh Token（RT）批量转换工具。它会从粘贴内容或本地文件中提取 RT，为每个 RT 生成一份 CPA Codex 凭据 JSON，并将所有文件打包成 ZIP 下载。

## 功能特性

- 单文件应用，无需安装依赖或执行构建命令
- 支持直接粘贴，以及读取本地 TXT、JSON 和单列/逐行 CSV 文件
- 支持逐行 RT、键值对和嵌套 JSON 等常见输入格式
- 自动忽略空行和注释，并对规范化后的候选值去重
- 下载前显示候选、重复及跳过项数量
- 预览生成的文件名和已遮罩 RT，不在预览表中重复显示完整凭据
- 每个 RT 生成一个独立 JSON，最终统一打包为 ZIP
- RT 的解析和 ZIP 生成均在当前浏览器中完成

## 快速开始

1. 克隆或下载本仓库：

   ```bash
   git clone https://github.com/kyleyyds6/cpa-rt-converter.git
   cd cpa-rt-converter
   ```

2. 使用现代浏览器直接打开 `cpa-rt-converter.html`。
3. 在输入框中粘贴 RT，或选择本地 TXT、JSON、CSV 文件。
4. 检查解析统计和遮罩预览。
5. 点击“下载 CPA JSON ZIP”。

项目不需要 Node.js、Python 或后端服务。

## 支持的输入格式

### 每行一个 RT

```text
rt_example_token_00000001
rt_example_token_00000002
```

### 键值对

```text
refresh_token=rt_example_token_00000001
refresh-token: rt_example_token_00000002
refreshToken=rt_example_token_00000003
rt: rt_example_token_00000004
```

### 带标签的行

工具会读取最后一个 `----` 后面的内容：

```text
account@example.com----rt_example_token_00000001
```

### JSON

支持对象、数组和嵌套结构中的 `refresh_token`、`refreshToken` 或 `refresh-token` 字段：

```json
[
  {
    "refresh_token": "rt_example_token_00000001"
  },
  {
    "account": {
      "refreshToken": "rt_example_token_00000002"
    }
  }
]
```

如果一整行是紧凑 JSON，但其中没有任何受支持的 refresh-token 字段，当前实现可能退回逐行模式，并把整行 JSON 误识别为候选值。下载前请检查统计和遮罩预览。

> CSV 文件不会按列解析，而是作为普通文本逐行读取。请确保每行只有一个 RT 或一个受支持的键值对；多列 CSV 可能被错误地当成完整 RT。不要把真实凭据提交到代码仓库。

## 输出格式

下载文件名类似：

```text
cpa-codex-auth-20260717-120000.zip
```

ZIP 中的每个 RT 对应一个稳定命名的文件：

```text
codex-rt-<fingerprint>.json
```

JSON 内容如下：

```json
{
  "type": "codex",
  "refresh_token": "<完整 RT>",
  "expired": "1970-01-01T00:00:00Z"
}
```

文件名中的 fingerprint 由 RT 在本地计算，用于生成稳定文件名；它不是加密或匿名化措施。

## 解析规则与限制

- 空行、以 `#` 或 `//` 开头的注释行会被忽略。
- 输入会先被 trim，并可能移除末尾逗号、分号或成对的外层引号；去重针对规范化后的完整字符串，只保留第一次出现的候选项。
- 工具不会自动添加、删除或修改 `rt_` 前缀。
- 候选值长度必须为 16～8192 个字符，且不能包含空白字符或控制字符。
- 这些规则只做格式筛选，不会联网验证 RT 的真实性、有效期或所属账号；界面中的数量表示“格式候选”，不表示凭据一定可用。
- 单次最多生成 10,000 个凭据文件，超出部分不会生成。为避免 JSON 截断或统计误差，接近上限时请主动分批处理。
- 文本输入最多 2,000,000 个字符；本地文件过大时会提示拆分处理。
- 页面最多预览前 20 个结果，ZIP 仍会包含本次接受的全部候选结果。
- 嵌套 JSON 最多向下扫描 64 层。

## 隐私与安全

- 核心转换代码在浏览器内解析 RT 和生成 ZIP，没有后端服务，也没有主动上传 RT 的 `fetch`、XHR 或 WebSocket 逻辑。
- 当前页面会从 `unpkg.com` 加载 Floating UI 和 Lucide，且未配置 Subresource Integrity（SRI）。这些远程脚本与输入框运行在同一个 iframe 中，技术上能够读取完整 RT；页面的 CSP 也允许向白名单 CDN 请求脚本、图片等资源。因此，当前版本不能严格保证敏感 RT 永不离开设备。
- 处理真实凭据前，请先审查源码并确认你信任相关 CDN。需要更强的隔离或完全离线使用时，应先将外部依赖本地化并移除远程资源权限。
- 生成的 JSON 和 ZIP 包含可用的完整凭据。请勿发送给他人、上传到网盘、提交到 Git，或在不受信任的设备上处理。
- 遮罩预览只用于减少屏幕泄露风险，不会降低下载文件中凭据的敏感性。
- 只处理来源可信且由你有权使用的 RT。

## 开发

项目当前只有一个入口文件：

```text
cpa-rt-converter.html
```

修改后直接刷新浏览器即可验证。提交变更前建议至少检查：

1. 逐行文本、键值对和嵌套 JSON 均能正确提取。
2. 空行、注释、重复项和非法项的统计准确。
3. 预览中没有显示完整 RT。
4. 下载的 ZIP 可以正常解压，且每个 JSON 的字段和值符合预期。
5. 大输入、空输入和文件读取失败时能显示清晰提示。

## 友链与认可社区

本项目认可并推荐以下社区：

- [LINUX DO](https://linux.do) — 开放、友善的技术交流社区

## 免责声明

本工具仅用于整理你有权使用的凭据。使用前请自行审查代码，并自行承担凭据保管和使用风险。
