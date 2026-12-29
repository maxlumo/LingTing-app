# LingTing Privacy Policy

Last updated: 2026-12-29

LingTing is a macOS app that records a meeting, transcribes it and keeps
your notes next to the transcript. It has no account and no server of its
own. This page says what stays on your Mac and what leaves it.

## What stays on your Mac

- **Recordings, transcripts, notes and minutes.** They are files in the
  folder you choose. LingTing does not upload them anywhere.
- **Audio.** Audio is transcribed on your Mac, by Apple's speech
  recognition in macOS or by LingTing's built-in engine. LingTing never
  sends audio to anyone.
- **Your API keys.** If you add a key for an AI provider, it is stored
  encrypted in a file on your Mac.

## What leaves your Mac, and when

- **Text you ask an AI provider to work on.** Polishing a transcript,
  writing minutes and the chat about a meeting send the transcript's text
  with its speaker labels, your vocabulary list and the recording's
  title to the AI provider you set up yourself, with your own key or
  cloud credentials (for example OpenAI, Anthropic, Google or Amazon
  Bedrock, or a server address you enter). The chat also sends the
  questions you type and its earlier answers. Your notes are not sent.
  LingTing asks
  before the first time it sends to each provider. What that provider does
  with the text is governed by its own terms, which you accepted with it.
  If you set up no provider, nothing is sent.
- **Downloads.** The built-in transcription engine downloads its model
  file from GitHub when you choose to. When you use Apple's speech
  recognition, macOS downloads its speech model from Apple when needed.
  Like any download, these requests show your IP address to that server;
  they carry none of your recordings or text.
- **The list of models.** LingTing asks a provider you set up for its
  list of models. That request carries your key, as every request to
  that provider does, and none of your recordings or text.
- **Feedback.** Help > Send Feedback… opens a new-issue page on GitHub
  in your browser, filled in with your macOS version, LingTing's version
  and your Mac's chip, which you can delete. Nothing is sent until you
  submit it there; what you submit is public.
- **AI agents you run yourself.** Your recordings folder holds ordinary
  files, so an AI agent you run on your Mac (for example with the
  `lingting` skill from this repository) can read them. What it reads
  may be sent to the AI service that agent uses, under that service's
  terms. LingTing does not start an agent and sends nothing to one.

## What LingTing does not do

No analytics, no advertising, no tracking, and no data collected by the
developer. If you got LingTing from the Mac App Store and agreed to share
usage data with developers, Apple gives the developer aggregate figures
such as download counts, and crash reports from users who agreed to
share them; that sharing is between you and Apple.

## Permissions

- **Microphone**: to record your side of a meeting.
- **Screen & System Audio Recording**: to record the meeting's audio from
  your Mac. LingTing never saves the screen.
- **Notifications** (optional): to tell you when a recording starts or
  stops by itself.

## Changes and contact

Changes to this page are made in this repository, where its history is
public. Questions: https://github.com/maxlumo/LingTing-app/issues

---

# LingTing 隐私政策

最后更新：2026-12-29

LingTing 是一个 macOS 应用：录下一场会议，转写成文字，并把你的笔记放在转写旁边。它没有账号，也没有自己的服务器。下面说明哪些留在你的 Mac 上，哪些会离开。

## 留在你的 Mac 上的

- **录音、转写、笔记和纪要**：都是你所选文件夹里的文件，LingTing 不会上传。
- **音频**：转写在你的 Mac 上完成，用 macOS 自带的语音识别或 LingTing 内置的引擎。LingTing 不会把音频发给任何人。
- **你的 API 密钥**：如果你添加了某个 AI 服务的密钥，它加密保存在你 Mac 上的一个文件里。

## 会离开你的 Mac 的，以及在什么时候

- **你让 AI 服务处理的文字**：润色转写、生成纪要、就一场会议提问时，转写的文字（带说话方的标签）、你的词表和录音的标题会发给你自己配置、使用你自己的密钥或云凭证的 AI 服务（例如 OpenAI、Anthropic、Google、Amazon Bedrock，或你填写的服务器地址）。提问时还会发送你输入的问题和此前的回答。你的笔记不会发送。第一次向某个服务发送之前，LingTing 会先问你。该服务如何处理这些文字，以你和它之间的条款为准。没有配置任何服务时，什么都不会发送。
- **下载**：内置转写引擎的模型文件在你选择下载时从 GitHub 获取。使用 macOS 自带的语音识别时，macOS 会在需要时从 Apple 下载它的语音模型。和任何下载一样，这些请求会让对方看到你的 IP 地址；其中不含你的录音或文字。
- **模型列表**：LingTing 会向你配置的服务请求它的模型列表。这个请求和发给该服务的每个请求一样带着你的密钥，不含你的录音或文字。
- **反馈**：“帮助 > 发送反馈…”会在浏览器里打开 GitHub 的新建 issue 页面，并预先填好你的 macOS 版本、LingTing 的版本和 Mac 的芯片型号，你可以删掉。在你提交之前什么都不会发送；提交的内容是公开的。
- **你自己运行的 AI agent**：录音文件夹里是普通文件，你在这台 Mac 上运行的 AI agent（例如装了本仓库的 `lingting` skill）可以读取它们。它读到的内容可能会发给那个 agent 所用的 AI 服务，适用那个服务的条款。LingTing 不会启动 agent，也不向 agent 发送任何东西。

## LingTing 不做的事

没有统计分析，没有广告，没有跟踪，开发者不收集任何数据。如果你从 Mac App Store 获取 LingTing 并同意与开发者共享使用数据，Apple 会向开发者提供下载量之类的汇总数字，以及同意共享的用户的崩溃报告；那是你和 Apple 之间的共享。

## 权限

- **麦克风**：录下你这一边的声音。
- **录屏与系统录音**：录下 Mac 上会议的声音。LingTing 不保存屏幕画面。
- **通知**（可选）：在录音自动开始或停止时告诉你。

## 变更与联系

本页的修改在这个仓库里进行，历史公开可查。有问题请到：https://github.com/maxlumo/LingTing-app/issues
