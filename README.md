# Rentaltry 交付说明

这是一个纯静态网站项目（`HTML + CSS + JavaScript`），用于展示大阪民宿代运营服务。

## 目录结构

```text
Rentaltry/
├─ index.html      # 页面结构与 SEO 信息
├─ styles.css      # 全站样式
├─ script.js       # 多语言文案、交互逻辑、表单逻辑
├─ data.js         # 案例与运营数据
├─ image/          # 本地图片资源
├─ README.md       # 本文件
└─ 使用说明.md      # 客户可操作手册
```

## 安全状态（当前版本）

- 未包含 `.env`、密钥、令牌、私钥、证书。
- 表单已启用基础防滥用策略：蜜罐字段、最短填写时长、提交冷却时间。
- 页面关键图片与语言图标已改为本地/内置资源，减少第三方外链依赖。

## 关于 `https://example.com/`（重要）

`index.html` 里的 `https://example.com/` 是“占位域名”，不是实际发布域名。

出现位置：
- `<link rel="canonical" href="https://example.com/" />`
- `<meta property="og:url" content="https://example.com/" />`

用途：
- `canonical`：告诉搜索引擎标准页面地址。
- `og:url`：社交平台分享卡片识别页面地址。

发布前处理：
- 如果你已有正式域名，请替换成真实域名。
- 如果暂时没有域名，可先保留，不影响本地预览。

## 客户交付前需要确认

1. 表单收件邮箱是否正确（`script.js` 的 `FORM_RECEIVER_EMAIL`）。
2. 联系方式是否与客户一致（`index.html` 联系区块 + `script.js` 页脚文案）。
3. 若已有正式域名，替换 `index.html` 中的 `https://example.com/`。

## 本地预览

执行路径：`D:\Business\WebProjects\客户可交付\Rentaltry`

```powershell
python -m http.server 8080
```

打开：`http://localhost:8080`

## 客户常改入口

- 改文案：`script.js` 里的 `i18n`（`zh/hk/ja/en`）。
- 改案例与图片：`data.js`。
- 改页面结构：`index.html`。
- 改样式：`styles.css`。
