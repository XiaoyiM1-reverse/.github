# XiaoyiM1-reverse（小蚁 M1 逆向与固件增强组织）

围绕 **小蚁 M1（型号代码 `C59Y1`）** 微单相机的固件逆向工程、功能增强、真机 NAND 备份与 **BOOT USB 救砖** 的开源协作组织。

## 核心仓库

| 仓库 | 协议 | 说明 |
|---|---|---|
| [`yim1-m1-repro`](https://github.com/XiaoyiM1-reverse/yim1-m1-repro) | MIT | 完整复现与 **`3.2+ 增强版（ext32plus）`**（安卓互传 MTA、4 模式非阻塞 USB、UVC `YI-M1` 720p/480p、拔线不重启、常驻 Wi-Fi、安全 OTA）、内置官方 `3.2-cn.zip`、真机 16 分区 NAND Dump `dump/DUMP.zip` 及社区实测 BOOT USB 救砖套件 `rescue/` |
| [`yi-mirrorless-firmware-tools`](https://github.com/XiaoyiM1-reverse/yi-mirrorless-firmware-tools) | GPL-3.0 | Fork 自 `protyposis/yi-mirrorless-firmware-tools`，早期小蚁 M1 固件解包工具参考存档 |

## 快速导航

- [`3.2+ 增强版（ext32plus）` 技术说明](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/notes/ext32plus_mta_uvc.md)
- [2026-12 对话研发与逆向全记录](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/notes/session_log_2026_12.md)
- [BOOT USB（`296b:0001`）救砖指南](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/rescue/README.md)
- [研究笔记完整目录（42 份）](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/tree/main/notes)
- [AI Coding Agent 开发指南（`AGENTS.md`）](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/AGENTS.md)

## 致谢与贡献者

- **原作者**：小蚁 M1 固件修改资料（教程、工具链、模拟器、`3.2-f1`、`3.2-f2` 与 `3.2+ / 3.2-f3` 基础）原作者为 **@李叶（小红书 `@奶狗酸奶`）**。
- **救砖实测与逆向贡献**：**饿的薛定猫**（BOOT USB 独立逆向成果与跨平台安全救砖套件）、**ر番茄君ر**（Windows + Zadig 救砖完整文档与参考脚本）。
- **上游参考项目**：`protyposis/yi-mirrorless-firmware-tools`、`zeroa234/XIAOYI_M1`、`bullbin/xiaoyi_m1_re_liveview`、`andreavolpato/spektrafilm`、`sherotree/gif-to-livephoto-py`。

## 协作方式

所有仓库默认分支均已启用 **Ruleset 保护（仅组织 Owner 可直接推送）**。欢迎通过 **Fork + Pull Request** 提交修复、文档改进或新功能，提交前请先阅读 [`CONTRIBUTING.md`](https://github.com/XiaoyiM1-reverse/.github/blob/main/CONTRIBUTING.md)。
