# Anoawa-Releases 项目笔记

## 发布流程（在 README 基础上的补充）

- 顺序：先写 `notes/<版本>.md` → commit + push 到 main → 再跑
  `scripts/publish.sh <版本> <apk> <zip> --notes notes/<版本>.md`。
  这样 `gh release create` 建的 tag 会落在包含更新日志的 commit 上。
- 发布前用 `--dry-run` 过一遍完整说明；顺手确认 APK 的 `AndroidManifest.xml`
  里 versionName 与文件名一致、Windows 包里有 `Anoawa.exe` 且没有
  `*_BurstDebugInformation_DoNotShip/`。
- 用户没附更新日志时，可从主仓库 `GBTP/Anoawa`（私有，gh 有权限）用
  `compare/V<上一版>...V<本版>` 取提交列表，转写成玩家可感知的说法，
  按 README 的四组格式起草后**给用户确认再发**，不要直接贴 commit 标题或编造效果。
- 涉及联机 / 第三方 SDK 增删的改动，对外措辞先问用户，别自行定性。
