# muse-guardian-lite

给 Muse.ai 沙盒装上探针客户端、Hermes 微信机器人和三层保活的 SKILL（lite 版）。

派生自 [bytehola/muse-guardian](https://github.com/bytehola/muse-guardian)（v2.6.0），做了两处删减：

- **移除了自动审批模块**（原模块 A，步骤 1–4）——部署过程中平台弹出的审批卡片需手动点「允许」。
- **移除了 CF Server Monitor 服务端部署**（原步骤 5）——服务端须已经部署好，本版只装 cf-probe 客户端。

## 使用

```
帮我安装 `https://raw.githubusercontent.com/Liberniz/muse-guardian-lite/refs/heads/main/SKILL.md` 并开始执行。
```

## 它部署什么（4 个模块 + 收尾，共 11 步）

| 模块 | 步骤 | 内容 |
| --- | --- | --- |
| A｜监控与探针客户端 | 1 | 在已有 CF 监控后台「添加服务器」拿安装命令，装 cf-probe 客户端并验证上报 |
| B｜保活底座 | 2–3 | 保活脚本落盘 + 离线包缓存（deb 依赖闭包、探针二进制） |
| C｜微信机器人 | 4–5 | 装 Hermes + 接模型 API + 微信扫码绑定与配对 |
| D｜三层保活接入 | 6–10 | 沙盒内看门狗、平台授权、平台 hook 探针、开机钩子、保活核验 |
| 收尾 | 11 | 最终验证清单 + 端到端重建演练，附运维手册、铁律、已知边界 |

## 前提

- **CF Server Monitor 服务端已经部署好**，且能登录后台「添加服务器」。本仓库不含服务端部署步骤，也不需要 Cloudflare API Token。
- 一个可用的模型 API（地址 + Key + 模型名），供 Hermes 使用。
- 一个能扫码绑定的微信号（手机微信扫码 + 确认，并完成首次私聊配对）。
- 部署中平台弹出的审批卡片由用户手动点「允许」（lite 版无自动审批）。

## 效果

沙盒被平台重建后，探针、Hermes 微信网关、sshd、cron 会由看门狗 / 平台 hook 探针 / 开机钩子三层保活自动恢复，恢复过程由 cf-probe 上报到已有的 CF 监控后台可见。

## 许可

MIT（与上游一致）。
