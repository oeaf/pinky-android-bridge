# pinky-android-bridge

让云端 AI 操作安卓手机的搭建方案：Pinky 装在自己的 Mac 上、手机插 Mac，云端 AI 经 Tailscale Funnel 从公网连进来操控手机。

## 为什么这样搭

云端 AI 的电脑（Ubuntu 24.04）没有桌面，进来的连接被封，没法装 Pinky（首次连接要在窗口里点批准）。

所以反过来：Pinky 装在自己 Mac，手机插 Mac，AI 从外面连进来。

## 1. 安装 Pinky（Mac）

打开 GitHub 上 Pinky 的 Releases（录制时 0.1.300），Assets 里选 Apple Silicon 的 DMG（约 26MB），可用旁边的 SHA256 校验。

拖进「应用程序」，首次打开点「打开」（开发者 NaturalSelectionLabs，已过 Apple 公证）。

## 2. 准备手机

手机开启开发者选项里的 USB 调试，数据线接 Mac，Pinky 会自动识别并投屏。

解锁手机，在 Pinky 窗口点「Install Pinky on Phone」。超时就点 Retry。

手机上选「继续安装未验证应用」→ 勾选我了解风险 → 仍要安装，输锁屏密码。推荐的游戏和应用一个都别装。

## 3. 打开远程 Agent

Pinky 设置 → Agent → Remote Agent → 开启「Allow agent connections via HTTP」。

地址 127.0.0.1，端口 7465（只有本机能连）。

下面的 Agent Token 就是手机钥匙，录屏截图一定要遮住。

## 4. 用 Tailscale Funnel 临时开公网地址

作者先试过把云端机器加入 Tailscale 内网，但云端的 HTTPS 检查代理拦了注册（SignMachineKey 报错），放弃。

Pinky 地址保持 127.0.0.1，Mac 终端运行 `tailscale funnel 7465`，得到一个 https….ts.net 地址。

首次用 Funnel 要在 Tailscale 后台开启。设备名会写进公开证书日志且删不掉，介意就先改成通用名。

Pinky 会出现一行 tailnet URL。从此开始在公网上，只靠 Token 和你的批准挡人。

## 5. 交给云端 AI

把 URL 和 Token 给 AI，要求 Token 只存在环境变量，先列出工具、不要动手机。

网站权限弹窗对 ts.net 选「始终允许」。首次可能 90 秒超时，重试即可。连上后有 27 个工具。

## 6. 批准并让它干活

先把 Pinky 窗口放到最前。批准卡片只有 60 秒，按钮叫 Approve。

只看内容就选只读（默认）。付款默认都会先问你。

手机锁屏时 AI 会请你解锁，解完点完成，再在对话里发消息叫它继续（不会自动恢复）。

## 7. 用完关门（最重要）

关 Funnel（视频里用 `tailscale funnel … off`），再查状态显示 no active config。

Pinky 里关掉「Allow agent connections via HTTP」。

换 Token：退出 Pinky，删掉 agenttoken 文件，重开自动生成新的（界面没有重新生成按钮）。

Agent 列表里删不掉的 AI，权限降到仅查看。

撤销 AI 端对 ts.net 的始终允许，删掉保存的 URL，恢复 Tailscale 访问规则。
