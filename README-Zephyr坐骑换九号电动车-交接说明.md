# 任务：把《白银之城》坐骑 Zephyr（马）的模型换成「九号电动车」

> 给云电脑上的 AI。目标：先出 PC 可用的替换包，再考虑安卓版。保留骑乘功能。

## 已知事实

- 游戏 UE 5.4；坐骑名 **Zephyr**（免费登录奖励），是 **骨骼网格（SkeletalMesh）**，有骨架、奔跑/转向动画和骑乘插槽。
- 已有换皮 mod：761445 `zephyr_mount_skins_mod_98625.zip`、761715 `Zephyr Mount - Royal Damask`（只改贴图/材质）。
- 安卓版：IoStore 资源（`.pak/.ucas/.utoc`），贴图 ASTC。已验证安卓版能加载 PC mod 的网格和材质（Ashley 警服 mod 成功）。
- 安卓装 mod：三件套放 `/sdcard/Android/data/com.happyelements.silverpalace/files/UnrealGame/SilverPalace/SilverPalace/Saved/Paks/`，属主 `10433:1078`，权限 660。文件名 `_<数字>_P` 数字越大优先级越高。
- 国服模型提取工具（已验证导出 16 个角色为 glb，含 `keys.json` AES 密钥）：
  https://github.com/Wrhyija1379/SilverPalaceExtractor （Windows + .NET 10 + Python 3.13，CUE4Parse，支持 `find`/`list`/`export`）
- 已成功打包过两个安卓 mod，可参考打包结构：
  https://github.com/liuyuze0721-art/silver-city-mod

## 要做的

把 Zephyr 的马来换成九号风格的电动踏板车（Ninebot 风格）。建议先做 PC 版验证，再考虑安卓。

### 推荐流程（真正换模型）

1. **定位资源**：用 FModel（或 SilverPalaceExtractor 的 `find Zephyr` / `list --search`）找到 Zephyr 坐骑的：
   - SkeletalMesh（马网格）、Skeleton、PhysicsAsset
   - 动画序列（奔跑/走/待机/上下马）
   - 骑乘插槽（rider attach socket）与缩放、朝向
   导出 glb（带骨架、蒙皮、材质）。
2. **建模**：Blender 里做九号风格电动车：踏板 + 座椅 + 车把 + 前后轮 + 车灯 + 挡泥板，几千三角面，1–2 张贴图。不要贴真实品牌 logo，做成「九号风格」即可。
3. **绑定**：拿第 1 步的骨架，把整车所有顶点权重 1 绑到 root/hips 骨（刚性蒙皮）；可选加 wheel 骨，但原动画里没有对应通道，需要自己加动画或脚本。
4. **导入 UE 5.4**：
   - 同骨架导入 FBX 为 SkeletalMesh（保持骨骼命名一致）
   - 材质用简单 PBR/自发光，打包时 cook 成 android ASTC 版本
   - 确认资产路径与原 Zephyr 网格一致，或做一个覆盖包
5. **打包**：
   - PC：放 `AuroraMods` / Silverium
   - 安卓：IoStore 三件套，命名如 `Zephyr_Ninebot_1000_P.{pak,ucas,utoc}`，空壳 .pak + .ucas + .utoc，容器/优先级参照 `Munin_LaoTan_Android_1000_P`
6. **验收**：骑上 Zephyr，模型是电动车；观察动画是否异常。

## 已知风险

- 电动车刚性绑在马骨架上，会跟着马奔跑动画**上下颠、倾斜**，可能像被拖着走；属预期，需要调权重/缩放/坐姿插槽。
- 骑乘位置、摄像机、碰撞体可能错位，要调 attach socket 和 bounds。
- 需要 UE 5.4 编辑器来 cook；纯 UAssetAPI 硬改网格基本做不了。
- 只改贴图（把马刷成九号配色）是 1 小时级的简单方案，安卓也能做（ASTC 转换流程已有先例）。

## 参考链接

- SilverPalaceExtractor（模型导出）：https://github.com/Wrhyija1379/SilverPalaceExtractor
- FModel：https://github.com/4sval/FModel
- retoc（IoStore 打包工具）：https://github.com/trumank/retoc
- 上次成功产物：https://github.com/liuyuze0721-art/silver-city-mod
- 坐骑换皮 mod：https://gamebanana.com/mods/761445 , https://gamebanana.com/mods/761715


## 选定模型（用户指定）

- **九号 Q70C（Ninebot Q70C，柠檬黄）**，静态模型
- 来源仓库：https://github.com/jaden20030518-lgtm/scooter-models-nxt2025-q70c
- GLB（22.5MB）：https://github.com/jaden20030518-lgtm/scooter-models-nxt2025-q70c/blob/main/Ninebot_Q70C/Ninebot_Q70C_Refined.glb
- Blender 工程（2.8MB）：https://github.com/jaden20030518-lgtm/scooter-models-nxt2025-q70c/blob/main/Ninebot_Q70C/Ninebot_Q70C_Refined.blend
- 完整成果包：https://github.com/jaden20030518-lgtm/scooter-models-nxt2025-q70c/releases/download/v0.1.1/scooter-models-v0.1.1.zip
- 备注：模型没有写许可证，本地自用即可；想改成黑色，在 Blender 里把车壳材质改黑/换贴图即可
- 参考预览图：仓库里 `q70c_hero.png`、`q70c_side.png`
