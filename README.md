# Proteus 9.2 简体中文语言包

适用于 Proteus 9.2（9.2.45801 实测）的简体中文界面语言包，基于安装目录自带的 `source_en.ts` 全量翻译（12,408 条）。

## 安装

1. 下载 `proteus8lang_zh_CN.zip`（不要解压）。
2. 打开 Proteus，在主页选择 **Repair language pack**，选中该 zip 导入。
3. 按提示重启 Proteus，界面即为中文。

注意：Proteus 按 Windows **区域格式**（QLocale）加载语言文件，区域格式需为中文（中国）/ zh_CN，界面才会显示中文。

## 说明

- 语言包为官方格式：根目录 `version` 文件 + `Translations/proteus_zh_CN.qm`、`Translations/qt_zh_CN.qm`。
- `source_en.ts` 中的翻译上下文带有模块前缀（如 `CORE::CoreCmds::CmdFileMenu`），而程序运行时使用的上下文不带前缀（如 `CoreCmds::CmdFileMenu`）。本语言包的 .qm 文件同时包含带前缀和去前缀两种上下文，因此可以正确加载。
- 如发现译文不准确或文字截断，欢迎提 issue。

## 恢复英文

导入 `proteus8lang_en.zip`（主页 Repair language pack）并重启即可恢复英文界面。该包会恢复原版 `proteus_en.qm`，并覆盖中文 Qt 翻译文件；中文的 `proteus_zh_CN.qm` 会被语言包安装器自动删除。
