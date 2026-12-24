# Windhawk 界面翻译

一个 Windhawk 模组：在 Windhawk 2.0 窗口里就地翻译**其他模组写的内容**——模组名称、
一句话简介、说明文档（README）、更新日志，以及模组设置页里的全部文字。

Windhawk 2.0 自身的界面已本地化，但模组作者写的内容不在其中：名称和简介只有
`@name:zh-CN` / `$description:zh-CN` / `$options:zh-CN` 这一条很窄的元数据通道，
README 和更新日志完全没有本地化机制。现有社区工具都是改 Windhawk 1.x
（VSCodium/Electron 版）磁盘上的 webview 文件，够不到 Tauri 版 2.0 界面
（`windhawk-ui.exe` + WebView2），所以本模组改为在界面进程内部工作。

![已翻译的详情页说明文档](docs/images/details.png)

## 翻译范围

| 位置 | 内容 | 开关 |
| --- | --- | --- |
| 详情页 | 说明文档、更新日志 | `scopeReadme`、`scopeChangelog` |
| 详情页、探索磁贴、已安装列表 | 模组名称与一句话简介 | `scopeModName`、`scopeModSummary` |
| 设置页 | 标题、说明、提示气泡、下拉值/选项、重置标签 | `scopeSettings` |
| 更新弹窗 | 模组名称，以及每个待更新模组的更新日志 | `scopeModName`、`scopeChangelog` |

![设置页，宽松密度](docs/images/settings-comfortable.png)

![设置页，紧凑密度](docs/images/settings-compact.png)

![探索页磁贴](docs/images/explore.png)

两处不翻：源码页（CodeMirror 虚拟化视图），以及 Windhawk 自身的界面文字
（已由 Windhawk 本地化）。

## 交互方式

* 译文就地替换原文，不加任何界面元素。
* 鼠标停在译文上显示原文，移开恢复；触屏点一下显示原文，再点恢复译文。
* `Alt+Q` 开关翻译，触屏双指连点两次效果相同，两者都可配置。
* 译文由模组缓存（不用页面存储），有效期 30 天，上限 8 MB，超出先淘汰最旧
  条目。缓存键包含翻译服务与模型，换服务不会读到旧译文。
* 默认目标语言跟随 Windhawk 界面语言（模组读取其注册表设置），其次页面
  `lang`，最后 Windows 显示语言。当前 2.0 alpha 的页面 `lang` 是静态英文，第二
  步基本不起作用；便携版没有可靠的注册表值，未必跟随本实例语言。修改 Windhawk
  界面语言后，下一次页面加载或设置变更时生效。

## 翻译服务与密钥

* **兼容 OpenAI 的大模型**——任意 `/chat/completions` 接口。批量 JSON 请求，
  支持术语表与占位符保护，推荐使用。
* **微软 Edge**——免费接口，无需密钥，也是大模型不可用时的兜底。
* **Google**——设置中不提供，也**未实现**；旧配置仍是 `provider: google` 时回落
  到 Edge。
* `auto` 只在配置了密钥时优先用大模型；重试一次仍失败后，本次会话回落到 Edge。

页面 CSP 不允许连翻译接口，所以页面把每个请求通过纯文本 web message 协议交给模
组，由模组用 WinHTTP 发出。这同时保护了密钥：模组从 Windows 凭据管理器读取密钥
（明文设置项作为备用），只对 `llmBaseUrl` 主机、只在 HTTPS 下注入
`Authorization`，免费接口永远不带。密钥不进页面、不写日志。

```powershell
# 把密钥写入 Windows 凭据管理器
cmdkey /generic:windhawk-ui-translator /user:translator /pass:<你的密钥>
```

## 安装

需要 Windhawk 2.0（Tauri 界面）。在 Windhawk 2.0.0-beta.1 及更新版本中，模组使用
Windhawk 官方的 UI 扩展通道，界面已运行时启用、热重载或页面刷新后都能直接生效。
在更早的 Windhawk 2.0 版本中会回退到挂钩 WebView2 环境创建：请在界面关闭时启用
模组，或启用后重启界面进程（`windhawk-ui.exe`，只重启托盘图标不算）。

```powershell
# 从仓库源码编译安装
& "C:\Program Files\Windhawk\windhawk-cli.exe" mod install --file "mods\windhawk-ui-translator.wh.cpp"
```

启用后界面若起不来：

```powershell
windhawk.exe -safe-mode
# 或
& "C:\Program Files\Windhawk\windhawk-cli.exe" mod disable windhawk-ui-translator
```

## 开发

```powershell
bun tools/build.ts          # 把 src/js/engine.js 内联进模组源码
bun tools/test.mjs          # jsdom 测试（须全部通过）
scripts\dev.ps1 install     # 编译并安装（需管理员，不重启）
scripts\dev.ps1 restart     # 重启 windhawk-ui.exe
scripts\dev.ps1 log -Seconds 60
```

`docs/PLAN.md` 记录设计依赖的、已实测的 WebView2 事实与注入链路，`docs/PROTOCOL.md`
是页面↔模组消息协议，`docs/FINDINGS-p0.md` 是运行时观察，`docs/PUBLISHING.md` 是发布
清单。

## 隐私

译文文本会发送给你配置的翻译服务。没有遥测，除该服务外不访问网络。密钥从
Windows 凭据管理器读取；可选的明文设置是兜底，保存在 Windhawk 自己的设置里。

## 许可证

GPL-3.0。页内引擎部分派生自 [kiss-translator](https://github.com/fishjar/kiss-translator)
（GPL-3.0），见 [NOTICE](NOTICE)。
