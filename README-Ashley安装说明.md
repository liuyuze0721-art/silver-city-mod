# Ashley（新任助手）过场警服 mod — 安卓打包版

基于 GameBanana mod `761932`（`Ashley新助手警服mod_761932_v11.zip`，作者 appulen）整理打包。

## 重要检查结论（无需转贴图）

经 `retoc` 解包分析，原 mod `zzz_AshleyAssistantGuard_P_110_P.utoc` **不包含任何 PC 贴图或 `.ubulk`**（`PixelFormats: NONE`）：

- 仅包含 **3 个骨骼网格** `.uasset`：
  - `SK_AshleyAssistant_C_Body01.uasset`（1,596,065 B）
  - `SK_AshleyAssistant_C_Hair01.uasset`（1,257,233 B）
  - `SK_AshleyAssistant_C_Hat01.uasset`（224,620 B）
- 它们全部直接引用**游戏本体已有的材质实例**（`MI_AshleyGuard_Body01_A`、`MI_AshleyGuard_Skin01_A`、`MI_AshleyGuard_Hat01_A`、`MI_AshleyAssistant_C_Body01_B`、`MI_AshleyAssistant_C_Socks01_A`、`MI_AshleyNPC_Hair01_A01`、`MI_AshleyNPC_Hair01_A02`）。在安卓端，这些材质会自动使用游戏自带的原生 ASTC 贴图，因此**不需要也不存在 DXT→ASTC 转换**。
- 原包附带的 `global.utoc` / `global.ucas` 仅为 PC 端 `ScriptObjects` 容器（`000000000000000000000005`），**不要**放进手机 `Saved/Paks/`，本包已剔除。

## 包含文件

- `AshleyAssistantGuard_Android_1000_P.pak`（347 B，V11 IoStore 伴生空壳）
- `AshleyAssistantGuard_Android_1000_P.ucas`（2.94 MB，3 个网格 + ContainerHeader）
- `AshleyAssistantGuard_Android_1000_P.utoc`（1.2 KB，IoStore v7 `RemovedOnDemandMetaData`，已修正 `ContainerHeader` ID 为 `0xff82c19ab142002c`）

## 校验结果

- `retoc verify`：`verified`
- 回环 `retoc unpack-raw`：4 个 chunk 与 `manifest.json` 全部通过 SHA-256 逐字节校验

## 手机端安装方法（需要 root）

1. 将本包三件套复制到：
   ```
   /sdcard/Android/data/com.happyelements.silverpalace/files/UnrealGame/SilverPalace/SilverPalace/Saved/Paks/
   ```
2. （若此前放过原 PC mod）移走或删除 `zzz_AshleyAssistantGuard_P_110_P.*` 以及 `global.utoc` / `global.ucas`。
3. 设置属主和权限：
   ```bash
   chown 10433:1078 AshleyAssistantGuard_Android_1000_P.*
   chmod 660 AshleyAssistantGuard_Android_1000_P.*
   ```
4. 完全关闭并重启游戏，给 Ashley 选择「新任助手」皮肤查看效果。

## 回滚

删除 `Saved/Paks/AshleyAssistantGuard_Android_1000_P.*` 即可（不会改动游戏本体任何原始文件）。
