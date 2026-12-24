# 新城大都会 · 云端更新源

安卓客户端会按顺序读本仓库的 `version.json`，拿到新版本号后从其中的 `file` 地址下载新的游戏页面，校验 `sha256` 通过后保存为待更新文件，进游戏时弹窗询问。

## version.json 字段

| 字段 | 说明 |
| --- | --- |
| version | 新版本号，例如 `1.0.5`；比客户端当前版本大才会提示更新 |
| notes | 更新说明，弹窗里直接显示这段文字 |
| file | 新页面地址，可以是本仓库相对路径（如 `index.html`），也可以是绝对 URL |
| sha256 | 新页面的 SHA-256，不匹配则放弃本次更新 |

## 发新版本

1. 把安卓离线版的 `index.html`（媒体路径必须是 `assets/media/`）传到下载地址，拿到 URL。
2. 算 `sha256`。
3. 提交新的 `version.json`，版本号递增、`file` 指向新地址、`sha256` 填对。
4. 客户端下次开游戏或手动点“检查更新”就会拉到。

## 客户端读取的镜像

- `https://cdn.jsdelivr.net/gh/lliu-lang/metropolis-update@main`
- `https://fastly.jsdelivr.net/gh/lliu-lang/metropolis-update@main`
- `https://raw.githubusercontent.com/lliu-lang/metropolis-update/main`
- `https://gh-proxy.com/https://raw.githubusercontent.com/lliu-lang/metropolis-update/main`
- `https://ghfast.top/https://raw.githubusercontent.com/lliu-lang/metropolis-update/main`
