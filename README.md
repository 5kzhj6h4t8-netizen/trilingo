# 三语屋 TRI LINGO ·


## 里面有什么

| 文件 | 作用 |
| --- | --- |
| `index.html` | 整站（英日法词库 + 例句 + 音标 + 语法 + 翻译全部内联，约 19.98 MB） |
| `manifest.json` | 告诉浏览器这是 App：名称、图标、全屏运行 |
| `sw.js` | Service Worker，负责把整站缓存下来，断网也能打开（`index.html` 里已自动注册） |
| `icon-192.png` / `icon-512.png` | 桌面图标 |
| `apple-touch-icon.png` | iPhone 桌面图标 |

## 怎么上线（推荐 Cloudflare Pages，免费、不用 **iPhone**：用 Safari 打开上面的地址 → 底部「分享」→「添加到主屏幕」。
- **安卓**：用 Chrome 打开 → 右上「⋮」→「安装应用 / 添加到主屏幕」。
- 装完是全屏的，没有地址栏，图标就是那三条横杠。

## 想换成自己的域名

Cloudflare Pages 里 **Custom domains** → 填你买的域名 → 按提示改一条 CNAME。域名要提前买好（几十块一年），国内访问建议顺带做个解析优化。

## 以后更新

改完代码我重新给你一份 zip，你在 Cloudflare Pages 里 **Create new deployment → Upload** 覆盖即可，地址不变，主屏幕的图标不会掉。

> 注意：`sw.js` 里缓存名是 `trilingo-v1`。如果以后改版发现手机上还是旧页面，把 `trilingo-v1` 改成 `trilingo-v2` 再上传，用户下次打开就会换新。
