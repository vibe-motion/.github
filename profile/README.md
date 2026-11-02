# [Motion Face ↗](https://motionface.cc)

**一人复刻，万人共享。** 在 Motion Face 发现、分享动效片段，将社区已复刻的动效代码 remix 成自己的内容。

<a href="https://motionface.cc">
  <img src="https://raw.githubusercontent.com/vibe-motion/.github/main/profile/motionface.webp" alt="Motion Face：从动效代码到你的标题、配色和内容" width="640" />
</a>

**[访问 motionface.cc →](https://motionface.cc)**

---

# 欢迎来到 Vibe Motion 👋

> Prompts → code → motion graphics.

## 快速开始

1. ### 根据 srt 字幕文件全自动生成视频画面

   [`vibe-motion/auto-motion`](https://github.com/vibe-motion/auto-motion) 是一个自动视频生成工作流：提供 `transcription.srt`，然后让 Codex 执行 `PROMPT.md`，自动拆分镜头、调用 Claude Code 制作 MG 动画，并拼接生成 `final.mp4`。

   ```bash
   codex exec \
     --cd . \
     --sandbox danger-full-access \
     --ask-for-approval never \
     - < PROMPT.md
   ```

   目前仅支持hyperframes，后续可能会支持remotion或者我改进的vibe-motion

   [查看auto-motion仓库](https://github.com/vibe-motion/auto-motion)

2. ### 2D 动画 -> 手动 vibe coding 2D 动画

   基于 [Remotion](https://www.remotion.dev/) 的程序化视频与动态图形脚手架。

   ```bash
   npm create vibe-motion@latest my-app
   ```

   [查看create-vibe-motion仓库](https://github.com/vibe-motion/create-vibe-motion)

3. ### 3D 动画 -> 手动 vibe coding 3D 动画

   基于 [Three.js](https://threejs.org/) 和 [Puppeteer](https://pptr.dev/) 的 3D 动画脚手架，用于确定性地渲染和导出帧序列。

   ```bash
   npm create vibe-motion-3d@latest my-app
   ```

   [查看create-vibe-motion-3d仓库](https://github.com/vibe-motion/create-vibe-motion-3d)

4. ### AI Agent Skills

   [`vibe-motion/skills`](https://github.com/vibe-motion/skills) 是给 AI agent 使用的 Vibe Motion skills 集合，适合配合 Claude Code 等智能体快速生成动效。

   ```bash
   npx skills add vibe-motion/skills
   ```

   仓库里已经包含尺子进度动画、Claude Code CLI 打字动画、procedural fish、SVG 组装动效、聚光灯文字 reveal、3D 照片滚动墙、黑胶唱片机、Three.js 地球飞线、微信聊天动效等示例效果。

   进群信息和交流方式见下方[交流群](#交流群)。

   [查看skills仓库](https://github.com/vibe-motion/skills)

## join vibe-motion dev team

- 点击 [提交加入申请](https://github.com/vibe-motion/.github/issues/new?title=%E7%94%B3%E8%AF%B7%E5%8A%A0%E5%85%A5%20Vibe%20Motion&body=%E4%BD%A0%E5%A5%BD%EF%BC%8C%E6%88%91%E6%83%B3%E5%8A%A0%E5%85%A5%20Vibe%20Motion%20%E7%BB%84%E7%BB%87%E3%80%82%0A%0A%E6%88%91%E7%9A%84%20GitHub%20%E8%B4%A6%E5%8F%B7%EF%BC%9A%40%0A%0A%E6%88%91%E6%84%9F%E5%85%B4%E8%B6%A3%E7%9A%84%E6%96%B9%E5%90%91%20/%20%E6%83%B3%E5%81%9A%E7%9A%84%E5%86%85%E5%AE%B9%EF%BC%9A%0A)，填写你的 GitHub 账号、感兴趣的方向或想参与的内容，然后创建 Issue。
- 等待维护者审核并添加 `invite-to-org` 标签(好像github没给我推送邮件，可以加我微信主动催我加tag）。
- GitHub Actions 会自动发送组织邀请、留言并关闭 Issue。
- 在 GitHub 通知或注册邮箱中接受邀请，即可加入 Vibe Motion。

## 交流群

- **TG 交流群**：[t.me/zjucat](https://t.me/zjucat)
- **微信交流群（有偿）**：B 站充电 **6 元**，会拉您进交流群。

  [前往 B 站充电](https://member.bilibili.com/mall/upower-pay?mid=198345535&oid=198345535&otype=up&navhide=1&plat_id=435&share_from=h5&share_medium=iphone&share_plat=ios&share_session_id=F22B4227-2DAF-4EC0-A9C4-5E7DFA2E7462&share_source=WEIXIN&share_tag=s_i&timestamp=1791902276&unique_k=ASTZOLp&type=fullscreen)，选择 **6 元档位**。完成后，扫码添加猫学长微信，并附上充电截图，猫学长会拉您进群。

  <img src="https://raw.githubusercontent.com/vibe-motion/sound/main/assets/wechat-qr.jpg" alt="猫学长微信二维码：充电 6 元后，添加微信并附上截图进交流群" width="240" />

## 更多

- [Claude 不封号家宽](https://d1ck.world)
- [官方网站](https://motionface.cc)
