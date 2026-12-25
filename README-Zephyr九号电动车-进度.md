# Zephyr 坐骑换九号 Q70C — 进度（2026-12-25）

交接说明见 `README-Zephyr坐骑换九号电动车-交接说明.md`。本文件记录已完成部分和剩余步骤。

## 已完成：模型准备

- 选定模型 Ninebot Q70C（柠檬黄）已下载并处理：
  - 原模型：1,114,488 面 / 360 个网格 / 23 个材质 / 无贴图（纯材质色），尺寸约 1.545 × 1.212 × 0.731 m
  - 处理后：**63,144 面 / 23 个材质网格**（按材质合并），无贴图，保留真实比例
- 产物：`Ninebot_Q70C_game.gltf`（单文件，buffer 已内嵌 base64；Blender / UE 5.4 均可直接导入）
  - 注：GitHub 连接器只能推 UTF-8 文本，所以用 .gltf 文本形态；与 .glb 是同一模型，需要 .glb 时在 Blender 里另存即可

## 剩余步骤（需要游戏文件 + UE 5.4）

1. **定位 Zephyr 资源**：用 SilverPalaceExtractor `find Zephyr` 或 FModel 找到坐骑的 SkeletalMesh、Skeleton、骑乘插槽，导出带骨架的 glb，并记下网格资产路径。
2. **绑定**：Blender 里把 `Ninebot_Q70C_game.gltf` 导入，按 Zephyr 骨架刚性蒙皮（整车权重 1 绑 root/hips），调整缩放/朝向/离地高度，导出 FBX。
3. **UE 5.4 cook**：同骨架导入为 SkeletalMesh，资产路径与原 Zephyr 网格一致，cook 安卓 ASTC 版。
4. **打包**：retoc 打 IoStore 三件套 `Zephyr_Ninebot_1000_P.{pak,ucas,utoc}`（空壳 .pak + .ucas + .utoc，结构参照 `Munin_LaoTan_Android_1000_P`），放手机 `Saved/Paks/`，属主 `10433:1078`，权限 660。
5. **验收**：骑上 Zephyr 看模型与动画；电动车会随马奔跑动画上下颠簸，属预期，必要时调权重/缩放/骑乘插槽。

## 备选方案

只改贴图：把 Zephyr 马身贴图刷成九号柠檬黄配色，走已有 ASTC 转换流程（参照 Munin 老坛酸菜包），不需要 UE。
