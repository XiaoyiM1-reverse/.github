# 贡献指南（CONTRIBUTING）

感谢关注 **XiaoyiM1-reverse**！所有仓库默认分支均受 Ruleset 保护（仅组织 Owner 可直接推送），请通过 **Fork + Pull Request** 参与协作。

## 1. 提交前必读

- 开发 `yim1-m1-repro` 前请先阅读 [`AGENTS.md`](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/AGENTS.md) 与 [`notes/ext32plus_mta_uvc.md`](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/notes/ext32plus_mta_uvc.md)。
- 保留原作者 **@李叶（小红书 `@奶狗酸奶`）** 及各社区贡献者的署名与原始风险提示，不要擅自删减。

## 2. 安全与内存边界红线

- 日常开发优先改动 SD 卡扩展模块 `M1PLUS.BIN`，不要随意修改主固件 `firmware.bin` 或引导区（`IPL`/`BOOT`）。
- 严格保证 `MTA_RAM` 不越过 `0x416B0000`，`ADRP` 覆盖层 `sum == 0`，扩展入口魔数为 `"3-f3"`。
- 不要回退已验证的 4 条拔线防重启补丁与 `0x14E198` 防触摸锁死补丁。
- 救砖工具严禁发送 cmd `0x66`（写 BOOT）或 cmd `0x64`（写 IPL）。

## 3. 本地验证清单

在提交 PR 前请按需运行：

```powershell
# 1. 构建 3.2+ 增强版（校验 ADRP / magic / RAM 边界）
python tools/build_32plus_mta.py

# 2. 模拟与协议单元测试
python tools/emu_32plus.py
python tests/test_mta_proto.py

# 3. 救砖工具离线自测（不碰 USB 设备）
python rescue/kit/救砖工具.py selftest
```

请在 PR 描述中明确标注验证级别：`【真机】` / `【模拟】` / `【代码】`。
