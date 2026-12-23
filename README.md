<p align="center">
  <img src="assets/icon.png" width="128" alt="好记信图标">
</p>

<h1 align="center">好记信</h1>

<p align="center">
  <b>微信和 iMessage 里说过的事，自动变成日历、待办和通知。</b><br>
  一个 Mac App：读你自己电脑上的聊天，用你自己的 Codex 整理，写进系统自带的日历、提醒事项和备忘录。
</p>

<p align="center">
  <a href="https://github.com/Genius-Cai-wen-zheng/haojixin-releases/releases/latest/download/Haojixin.dmg"><img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-Haojixin.dmg-2ea043?style=for-the-badge&logo=apple&logoColor=white" alt="下载 Haojixin.dmg"></a>
</p>

<p align="center">
  <a href="https://github.com/Genius-Cai-wen-zheng/haojixin-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Genius-Cai-wen-zheng/haojixin-releases?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=2ea043" alt="最新版本"></a>
  <a href="https://github.com/Genius-Cai-wen-zheng/haojixin-releases/tree/HEAD/plugins/haojixin"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FGenius-Cai-wen-zheng%2Fhaojixin-releases%2FHEAD%2Fplugins%2Fhaojixin%2F.codex-plugin%2Fplugin.json&amp;query=%24.version&amp;prefix=v&amp;label=Codex%20%E6%8F%92%E4%BB%B6&amp;color=412991" alt="Codex 插件版本"></a>
  <img src="https://img.shields.io/badge/macOS-27%2B-black?logo=apple" alt="macOS 27 或更新">
  <img src="https://img.shields.io/badge/%E6%95%B4%E7%90%86%E7%94%A8-%E4%BD%A0%E8%87%AA%E5%B7%B1%E7%9A%84%20Codex-412991" alt="整理用你自己的 Codex">
</p>

<p align="center">
  <img src="assets/main.png" width="860" alt="好记信主窗口：待你决定">
</p>

> 截图里的群、人和消息都是虚构的示例。这里只放安装包，不含源码。

---

## 它能做什么

| 功能 | 说明 |
|---|---|
| 🗓️ **日程** | 群里说「周五下午两点 A301 考高数」，好记信记进日历，地点、时间都填好；时间改了，改的是原来那一条。 |
| ✅ **待办** | 「周日晚上前交第三章作业」变成提醒事项里的一条待办，到时提醒你；问卷、报名表会带上链接。 |
| 📣 **通知** | 宿舍检查、考试须知这类要知道、不用做的事，写进备忘录的「好记信通知」，过期自动收起。 |
| ✋ **拿不准就问你** | 不确定的事放进「待你决定」，点一下「写进去」或「不用记」；你也可以直接写一句告诉它该怎么改。 |
| ↩️ **随时撤销** | 写错了点「撤销」，日历和提醒事项里的那一条也跟着删掉；删错了还能写回来。 |
| 🔎 **每件事都有出处** | 详情里能看到它是从哪个聊天、哪几句话里看出来的。 |
| 💬 **微信 + iMessage** | 同一个人、同一群人在微信和 iMessage 里说的，会归到一起。iMessage 和短信默认不读，需要再打开。 |
| 📚 **先读一遍上周** | 第一次用时可以把上周的聊天读一遍，看看你错过了什么。 |

<p align="center">
  <img src="assets/last-week.png" width="720" alt="读上周的聊天：一个聊天一个聊天往前读">
</p>

## 你的数据在哪里

- 聊天记录只在你的 Mac 上读取，**不会上传到开发者那里**，开发者也看不到。
- 要整理的消息会交给 **你自己 ChatGPT 账号里的 Codex** 处理（和你平时用 Codex 一样），用的是你自己的额度。好记信调用 Codex 时只允许它用好记信自己的工具，不能操控电脑、上网或运行命令。
- 写进去的东西都在系统自带的日历、提醒事项和备忘录里，不想用了直接删掉 App 就行。
- 没点「同意，用 Codex 整理」之前，好记信不会调用 Codex。

## 需要什么

- macOS 27 或更新
- Mac 版微信（要读 iMessage 的话，还需要登录「信息」）
- [ChatGPT 桌面版](https://openai.com/chatgpt/desktop/)，并用自己的 ChatGPT 账号登录

## 安装

1. 下载最新版：**[Haojixin.dmg](https://github.com/Genius-Cai-wen-zheng/haojixin-releases/releases/latest/download/Haojixin.dmg)**（也可以在 [Releases](../../releases/latest) 里找）。
2. 打开 dmg，把「好记信」拖到「应用程序」。
3. 打开「应用程序」里的好记信。

> [!NOTE]
> 这个 App 没有经过苹果公证，第一次打开会被系统拦下：打开「系统设置 › 隐私与安全性」，往下找到好记信那一行，点「仍要打开」，再输入电脑密码。只需要这一次。
>
> 如果你没拖进「应用程序」就直接打开了，好记信会先请你把它移过去，点一下按钮就行。

## 第一次使用

开始设置会一步步带你走完：

1. **权限**：完全磁盘访问（读聊天记录，只读）、日历、提醒事项、备忘录是必须的；通讯录、照片、语音识别、通知可以以后再开。
2. **连接微信**：拿到读取微信聊天记录的钥匙。
3. **放到哪里**：选择写进哪些日历，可以顺手建几本分类日历（课表、学习、工作、生活、活动）。
4. **同意用 Codex 整理**，然后可以先读一遍上周的聊天。

<p align="center">
  <img src="assets/setup.png" width="640" alt="开始设置：放到哪里">
</p>

> [!WARNING]
> **关于连接微信**：好记信要临时退出微信，打开一个重新签过名的微信副本让你登录一次，拿到钥匙后恢复原来的微信。这一步有被微信登出的风险，介意的话请不要使用。好记信平时只读聊天记录，从不操作微信的界面，也不会替你发消息。

## 更新

有新版本时好记信会自己提醒，点「安装更新」就行；也可以从菜单「好记信 › 检查更新…」手动检查。每次更新后会告诉你这一版改了什么。

## 在 Codex 里用好记信（可选）

装好 App 以后，还可以在 Codex 里直接问：「整理一下微信里的新消息」「这周有哪些作业、考试和要交的东西？」「还有哪些事在等我决定？」。

最简单的是在好记信的「设置 › 通用 › Codex 插件」里一键安装。也可以在「终端」里运行：

```bash
/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex plugin marketplace add Genius-Cai-wen-zheng/haojixin-releases
/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex plugin add haojixin@haojixin-plugins
```

装好后重新打开 Codex，在插件列表里能看到「好记信」。

<details>
<summary>更新 Codex 插件</summary>

在「设置 › 通用 › Codex 插件」里一键更新，或者在「终端」里运行：

```bash
/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex plugin marketplace upgrade haojixin-plugins
/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex plugin add haojixin@haojixin-plugins
```

然后重新打开 Codex。
</details>

## 常见问题

<details>
<summary>会花很多 Codex 额度吗？</summary>

平时只整理新来的消息，用量不大；「设置 › 通用」里可以选「省额度」，消息很少时自动用更轻的推理。第一次读上周的聊天用得多一些，开始前会告诉你大概会用多少，额度用完会停下，恢复后自己接着读。
</details>

<details>
<summary>它会把所有群都读一遍吗？</summary>

设成免打扰或折叠的群，好记信跟着微信的设置少看或不看；每个聊天看多少，都可以在「设置 › 聊天」里改。
</details>

<details>
<summary>记错了怎么办？</summary>

点「撤销」就会从日历或提醒事项里删掉；点「不对」告诉它哪里错了，它会记住你的习惯，以后少犯同样的错。
</details>

<details>
<summary>好记信会替我回消息吗？</summary>

不会。好记信只读，不发消息，也不操作微信。
</details>

## 遇到问题

菜单「帮助 › 报告问题…」里写下发生了什么，好记信会在「下载」文件夹里生成问题报告。诊断摘要不附聊天内容。你写的说明和主动勾选附上的事项会保留原文，请检查后再发给开发者。
