# RallyVox UI mockups

RallyVox 界面方案：截图、可点的样品、能直接用在官方 v0.9.4 上的补丁。截图均为演示数据。

| 内容 | 位置 |
|---|---|
| 现在在用的版本（补丁） | [`patch/rallyvox-ui-v0.9.4.patch`](patch/rallyvox-ui-v0.9.4.patch) |
| 方案 B、C 可点样品 | [`samples/`](samples)，下载后用浏览器打开 |
| 截图 | 根目录 `now-*`、`a-*`、`b-*`、`c-*` |

## 怎么用补丁

```sh
git checkout v0.9.4
git apply --whitespace=nowarn rallyvox-ui-v0.9.4.patch
```

然后按原来的方式构建、启动。**默认仍是官方外观**，在「个人设置 → 外观 → 界面风格」选「新版」，或打开 `/?skin=fleet`；选「旧版」或 `/?skin=default` 随时换回。

不改数据库，不加接口，不加依赖。

## 改了什么

| 文件 | 改动 |
|---|---|
| `public/fleet.css`（新增） | 新版的全部样式，只在 `:root[data-skin="fleet"]` 下生效；深浅两套颜色都是变量，在文件开头 |
| `public/index.html` | 首屏外观脚本；右栏「聊天 / 成员 / 日志」标签；频道搜索框、「只看有人」「大字」按钮；手机底部「队友」标签；设置里的「界面风格」 |
| `public/app.js` | 见下方「对应函数」 |
| `public/app/dialogs.js` | 资料卡里的单人音量加一键静音 / 恢复；设置里切换外观 |
| `public/voice.js` | 闭麦时把本机的音量判定交给界面，用来提醒「你闭麦了」，不发送声音 |
| `public/overlay*.js`、`overlay.css` | 悬浮窗 / OBS 叠加页跟随外观 |
| `public/i18n/app.js` | 中英文案，键名 `app.fleet.*` |
| `server.mjs` | 提供 `/fleet.css`；`index.html` 内联脚本变了，CSP 哈希跟着更新 |
| `test/*` | 4 个测试的沙箱补上新函数 / 变量的桩，断言没有改 |

`app.js` 里的对应函数，想只拿其中一项可以照着找：

- 队友卡片：`fleetTile`、`fleetNote`；人多自动变紧凑：`fleetTight`
- 底栏按钮文字：`renderVoice` 里的 `cap()`
- 换频道后的「回 某频道」：`fleetMoved`
- 闭麦还在说话的提醒：`voice.onMutedMeter`
- 不进频道、同时听：频道行上的 `data-listen` 按钮（只对本来就有旁听权限的人显示）
- 右栏开合、拖宽窄、标签页：`setFleetChat`、`setChatWidth`、`setFleetTab`、`dockFleetLogs`
- 频道树搜索 / 只看有人：`filterTree`、`setTreeBusy`

## 测试

- 官方测试套件 308 项全过
- 真浏览器：默认外观不受影响、切换与换回、双人通话、说话高亮、搜索、回频道、11 种窗口宽度无溢出重叠、无 CSP 报错

## 各方案的布局与配色

**现在在用的 / 方案 C**：左频道、中队友、右聊天，底栏像打电话。

| | 亮色 | 暗色 |
|---|---|---|
| 主区 | `#ffffff` | `#2a2d33` |
| 侧栏 | `#ecedf0` | `#212429` |
| 顶栏 / 底栏 | `#dfe1e6` | `#191b1f` |
| 强调 | `#1d5fc9` | `#8ab6ff` |
| 正在说话 | `#137a3f` / 底 `#d9f3e3` | `#5fd38d` / 底 `#234635` |
| 闭麦、离开 | `#bf2c20` | `#ff9488` |

**方案 B**：没有头像，说话的人名字由细变粗（可变字重的 Noto Sans SC，联网从 Google Fonts 加载）；自己开麦时底栏整条变珊瑚色 `#ff7452`，全员喊话用黄色 `#ffd45e`。亮色底 `#ffffff` / 侧栏 `#d5ebe5` / 底栏 `#12333b`，暗色底 `#15323a` / 侧栏 `#0f272e`。

**方案 A**：控制台式，左边频道树，右上聊天 / 日志 / 成员标签，右下固定语音控制区，顶上一条「正在发言」。只有截图和布局说明，代码基于更早的版本，没有适配 v0.9.4。

## 许可证

补丁是对 RallyVox 的修改，沿用 AGPL-3.0-only。`samples/` 里的样品页可随意参考、改用。
