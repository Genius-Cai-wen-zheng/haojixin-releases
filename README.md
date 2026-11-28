# 好记信（Mac）

好记信读你 Mac 上的微信和信息（iMessage）聊天，用你自己的 ChatGPT 账号里的 Codex 整理出日程、待办和通知，写进日历、提醒事项和备忘录。

这里只放安装包，不含源码。

## 需要

- macOS 27 或更新
- 装好 ChatGPT 桌面版，并用自己的 ChatGPT 账号登录（整理用的是你自己的 Codex 额度）

## 安装

1. 下载最新版：[Haojixin.dmg](https://github.com/Genius-Cai-wen-zheng/haojixin-releases/releases/latest/download/Haojixin.dmg)（也可以在 [Releases](../../releases/latest) 里找）。
2. 打开 dmg，把「好记信」拖到「应用程序」。
3. 第一次打开会被系统拦下（这个 App 没有经过苹果公证）：打开「系统设置 › 隐私与安全性」，往下找到好记信那一行，点「仍要打开」，再输入电脑密码。只需要这一次。

## 第一次连接微信

好记信要拿到读取微信聊天记录的钥匙：它会临时退出微信，打开一个重新签过名的微信副本让你登录一次，拿到后恢复原来的微信。这一步有被微信登出的风险，介意的话请不要使用。

## 更新

以后有新版本，好记信会自己提醒，点「安装更新」就行。也可以从菜单「好记信 › 检查更新…」手动检查。

## 在 Codex 里用好记信（可选）

装好 App 以后，还可以在 Codex 里直接问：“整理一下微信里的新消息”“这周有哪些作业、考试和要交的东西？”“还有哪些事在等我决定？”。在「终端」里运行这两行，装上 Codex 插件「好记信」：

```bash
/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex plugin marketplace add Genius-Cai-wen-zheng/haojixin-releases
/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex plugin add haojixin@haojixin-plugins
```

装好后重新打开 Codex，在插件列表里能看到「好记信」。

**更新插件**：好记信 1.0.93 起可以在「设置 › 通用 › Codex 插件」里一键更新。也可以在「终端」里运行：

```bash
/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex plugin marketplace upgrade haojixin-plugins
/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex plugin add haojixin@haojixin-plugins
```

然后重新打开 Codex。

## 遇到问题

菜单「帮助 › 报告问题…」写下发生了什么，好记信会在「下载」文件夹里生成一个问题报告（不含聊天内容），用微信发给开发者就行。
