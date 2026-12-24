# 老坛酸菜牛肉面 Munin 帽子皮肤 — 安卓 ASTC 版

已将 GameBanana mod `762466`（`Munin_LaoTan_999_P`）中的 5 张 PC 贴图（`PF_DXT1` / `PF_BC5`）解码，并基于《白银之城》安卓国服本体 `pakchunk1-BaseMunin-Android_ASTCClient.utoc` 中同路径的真实安卓 ASTC 资源为模板重新编码打包。

## 包含文件

- `Munin_LaoTan_Android_1000_P.pak`（339 B，V11 IoStore 伴生空壳）
- `Munin_LaoTan_Android_1000_P.ucas`（577 KB，含泡面杯网格 + 5 张 ASTC 贴图）
- `Munin_LaoTan_Android_1000_P.utoc`（1.9 KB，IoStore 目录索引，已修正 ContainerHeader ID）

## 贴图转换明细

| 贴图名 | 原 PC 格式 | 安卓目标格式 | 存储分辨率 / Mip | 通道说明 |
|---|---|---|---|---|
| `T_MuninDefault_Hat01_A_D` | `PF_DXT1` 2048×2048 | `PF_ASTC_8x8` | 512×512（FirstMip=1, NumMips=10） | sRGB（`-cs`） |
| `T_MuninDefault_Hat01_A_N` | `PF_BC5` 1024×1024 | `PF_ASTC_6x6` | 512×512（FirstMip=1, NumMips=10） | 线性，按安卓本体 `rrrg`（R=G=B=Nx, A=Ny）通道编码 |
| `T_MuninDefault_Hat01_A_MRA` | `PF_DXT1` 1024×1024 | `PF_ASTC_8x8` | 256×256（FirstMip=2, NumMips=9） | 线性（`-cl`） |
| `T_MuninDefault_Hat01_A_OSMaskSP` | `PF_DXT1` 512×512 | `PF_ASTC_8x8` | 256×256（FirstMip=2, NumMips=9） | 线性（`-cl`） |
| `T_MuninDefault_Hat01_A_LBMaskSP` | `PF_DXT1` 256×256 | `PF_ASTC_8x8` | 128×128（FirstMip=3, NumMips=8） | 线性（`-cl`） |

> 本包已同时包含原 mod 的泡面杯网格 `SK_MuninDefault_C_Hat01.uasset`，且优先级后缀为 `_1000_P`（> 原包 `_999_P`）。

## 手机端安装方法（需要 root）

目标目录：

```
/sdcard/Android/data/com.happyelements.silverpalace/files/UnrealGame/SilverPalace/SilverPalace/Saved/Paks/
```

推荐方式（直接覆盖原 PC mod）：
1. 把本包三个文件放进上述 `Saved/Paks/` 目录。
2. （可选但推荐）移走或删除原 `Munin_LaoTan_999_P.{pak,ucas,utoc}`，只留本包三件套。
3. 设置属主和权限：
   ```bash
   chown 10433:1078 Munin_LaoTan_Android_1000_P.*
   chmod 660 Munin_LaoTan_Android_1000_P.*
   ```
4. 重启游戏，查看 Munin 的帽子是否已显示老坛酸菜牛肉面贴图。

## 回滚

删掉 `Saved/Paks/Munin_LaoTan_Android_1000_P.*` 即可（不会修改游戏本体任何文件）。
