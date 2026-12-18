# Vibe Motion 👋

**vibe motion = vibe coding 做视频**。这是个描述创作方式的术语。

不是什么具体的库，也不是具体的skill，vibe motion只是一个「技术术语」

## 我现在怎么做

1. **先找动效参考。** 我一般先逛 [MotionFace](https://motionface.cc/)，挑一两个风格或节奏接近的案例。如果有源码，就把仓库链接也发给 AI，再告诉它这次想怎么改。
2. **做画面。** 我现在更常让 AI 直接用 HTML 和 Canvas 写画面和动画，给基模多一点发挥空间。Remotion 和 HyperFrames 都可以跳过。
3. **给视频配音效。** [`vibe-motion/sound`](https://github.com/vibe-motion/sound) 是我现在最常用的 Skill。比如「给卡片入场找一个 0.3 秒的掠过声」，它会给我几个候选，我听完再挑。

## Dance · 让代码跟着音乐跳舞

做音乐短片时，我会把 BGM 和 [`vibe-motion/dance`](https://github.com/vibe-motion/dance) 一起发给 AI。这个 Skill 会根据音乐的重拍和停顿，编排 2D 动画、3D 运镜和粒子转场。

比如，镜头第一次绕回来，看见的是发光的 ∞。第二次拉开，两个环变成「3D」，镜头从 D 中间穿过去，落到舞台上。想自己试试，可以[复制这句提示词](https://github.com/vibe-motion/dance#复制这句话试试)，用自己的音乐或仓库里的默认片段做一版。

## 早期项目

这四个仓库现在都可以跳过安装，有需要时翻翻里面的思路。

- [`skills/`](https://github.com/vibe-motion/skills) 里有单个动效的拆解和实现。
- [`auto-motion/`](https://github.com/vibe-motion/auto-motion) 记录了按字幕拆镜头、生成画面的流程。
- [`create-vibe-motion`](https://github.com/vibe-motion/create-vibe-motion) 是早期的 Remotion 2D 视频脚手架。
- [`create-vibe-motion-3d`](https://github.com/vibe-motion/create-vibe-motion-3d) 是早期的 Three.js 3D 动画脚手架。

## 加入 Vibe Motion

[提交加入申请](https://github.com/vibe-motion/.github/issues/new?title=%E7%94%B3%E8%AF%B7%E5%8A%A0%E5%85%A5%20Vibe%20Motion&body=%E4%BD%A0%E5%A5%BD%EF%BC%8C%E6%88%91%E6%83%B3%E5%8A%A0%E5%85%A5%20Vibe%20Motion%20%E7%BB%84%E7%BB%87%E3%80%82%0A%0A%E6%88%91%E7%9A%84%20GitHub%20%E8%B4%A6%E5%8F%B7%EF%BC%9A%40%0A%0A%E6%88%91%E6%84%9F%E5%85%B4%E8%B6%A3%E7%9A%84%E6%96%B9%E5%90%91%20/%20%E6%83%B3%E5%81%9A%E7%9A%84%E5%86%85%E5%AE%B9%EF%BC%9A%0A)，写一下你的 GitHub 账号和想做什么。维护者审核后，留意 GitHub 通知或注册邮箱里的邀请。

## 交流群

- **Telegram** [t.me/zjucat](https://t.me/zjucat)
- **微信** 扫码加入 vibe-motion 6 群，群二维码在 12 月 25 日前有效。

  <img src="https://raw.githubusercontent.com/vibe-motion/.github/main/profile/wechat-group-6-2026-12-18.jpg" alt="vibe-motion 6 群微信入群二维码" width="320" />

  如果扫群码进不去，可以用下方二维码添加猫学妹（多喝冰水），她会拉你进群。

  <img src="https://raw.githubusercontent.com/vibe-motion/.github/main/profile/wechatgroup.jpg" alt="猫学妹（多喝冰水）的微信二维码" width="240" />

- **B 站** 都在问的课：没课程，只有两期 [B 站充电视频](https://www.bilibili.com/video/BV1ukxd6GEPR/)，分别是 34 分钟和 [17 分钟](https://www.bilibili.com/video/BV1Hmkez4Emj/)。建议按顺序看，就是我的 vibe motion 实操。
