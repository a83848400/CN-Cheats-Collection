<img width="739" height="436" alt="PS4与PS5金手指自动翻译项目" src="https://github.com/user-attachments/assets/0c97d107-c3e9-44f2-afa6-41817eb0f392" />


Welcome to follow Bilibili content creator 谢锡榆 on Bilibili.com

https://space.bilibili.com/3109248

The most complete cheats collection for the PS4 and PS5 with interactive cheats index in Chinese

everyday will git github master to branches chinese-build with cheats in in Chinese

thank you 
TeeKay87、kylinCore、mygocatter

fork from 

https://github.com/TeeKay87/HEN-Cheats-Collection

The translated "cheats" files, located in the "chinese-build" branch, can be found in the upper-left corner. If you share this translation, please indicate the original source.The translated "cheats" files, located in the "chinese-build" branch, can be found in the upper-left corner. If you share this translation, please indicate the original source. thank you ！

CNB mirror site has also been created: https://cnb.cool/PS5-xiexiyu/CN-Cheats-Collection

It has been officially integrated into the onionHEN toolbox. You can directly download Chinese cheat codes within the toolbox.


谢锡榆-PS4与PS5金手指自动翻译功能简单解析说明

感谢TeeKay87 、 kylinCore 、mygocatter 等朋友们的贡献，我本人谢锡榆也想为金手指出一份力

现在已经可以做到每天凌晨在github会获取上游金手指的内容进行翻译，如果有更新金手指就会自动同步翻译输出到chinese-build分支中，并打包发布。
如果暂时没有翻译成功，就会记录到日志里，产生翻译词典，在下一次以后有相同的翻译就会自动调用词典补充翻译。凑合用用吧
现在已经极大地扩展了词典，翻译效果可能会更好一些，未来或许会加入其他工具作为下载源。

已翻译的金手指在chinese-build分支的cheats文件夹中，可在左上角切换分支查看，如果转发本项目翻译的金手指请注明出处，谢谢。

同步更新制作了CNB镜像站 https://cnb.cool/PS5-xiexiyu/CN-Cheats-Collection
并且已经正式接入onionHEN洋葱工具箱，可以在工具箱中直接下载中文金手指。

# CN‑Cheats‑Collection

> 
> 中文 HEN 游戏金手指自动翻译同步项目 | Automatic Chinese HEN Cheat Collection Sync Project

---

## 📖 中文说明

### 项目简介

本项目自动同步上游 HEN 金手指仓库，通过 DeepL API 将游戏金手指注释翻译成中文；自动扩充本地词典，持续优化翻译质量；自动推送翻译结果至 `chinese‑build` 分支，每月生成 Release 压缩包，同时把新增翻译词条回写至主分支词典文件。

### 主要功能

1. 自动拉取上游最新金手指源码
2. 调用 DeepL API 批量翻译游戏注释
3. 自动收集新词汇，扩充 `custom_dict.json` 用户词典
4. 输出翻译完成金手指到 `chinese‑build` 分支
5. 定时 / 手动打包生成 Release 下载包
6. 将新增翻译词条自动提交回 master 主分支

Github Action 配置说明

- 两种运行模式：
  - **手动触发**：点击 `Run workflow`，执行完整流程并生成 Release
  - **定时自动**：每日自动执行，**仅每月 1 号生成 Release**；其余日期只做翻译、更新词典、推送分支

### 使用方式

下载使用

前往 [Releases](../../releases) 页面，下载最新 `cheats‑*.zip`，解压后将金手指文件放到对应金手指目录直接使用。

用户可根据使用的不同金手指工具放置金手指文件到相应目录

使用麒麟核心kylin core金手指主机目录：/data/Kylin/cheats

使用洋葱工具箱onion hen金手指主机目录：/data/OnionHEN/cheats

使用yoncore金手指主机目录：/data/Yncore/cheats

放好文件之后，安装金手指工具pkg与加载金手指插件，在打开游戏时启动媒体栏的金手指工具即可使用金手指。


### 文件说明

- `auto_translate_cheat.py`：翻译主脚本
- `custom_dict.json`：自定义翻译词典，AI 翻译新增词汇会自动写入此文件
- `.github/workflows/auto_sync_translate.yml`：自动化工作流配置

逻辑说明

原始文本
    ↓
1. 【最高优先级】整句忽略大小写完全匹配 → 命中直接返回译文，不走子串、不走API
    ↓（整句未命中）
2. 缩写归一化：inf → Infinite 等金手指常用缩写替换
    ↓
3. 子串短语替换：长key优先，忽略大小写做短语替换（只做局部替换，不写词典）
    ↓
4. 判断：文本还含有英文，则送入DeepL批量翻译；全部中文就直接输出
    ↓
5. DeepL返回有效完整句子才写入词典；子串替换得到的内容**不新增词典条目**
    ↓
输出译文


### 注意事项

1. DeepL API 需要自行申请，注意配额消耗
2. 词典会自动更新，请勿随意手动删除 `custom_dict.json`
3. `chinese‑build` 为翻译输出分支，**不要直接在此分支修改文件，会被流水线覆盖**

---

## 📖 English Introduction

### Project Overview

This repository automatically syncs upstream HEN cheat sources, translates game cheat comments to Chinese via DeepL API, and continuously expands custom dictionary for better translation quality.
Translated cheats are pushed to branch `chinese‑build`. Release archive will be generated monthly, and newly‑learned translation entries will be committed back to `master` branch.

### Features

1. Auto‑fetch latest upstream cheat files
2. Batch‑translate game comments with DeepL API
3. Collect new vocabulary and auto‑update `custom_dict.json` dictionary
4. Output fully translated cheats to `chinese‑build` branch
5. Generate downloadable Release archive by manual trigger or schedule
6. Commit new dictionary entries back to master branch automatically

GitHub Actions setup 

- Two workflow modes:
  - **Manual run**: Click `Run workflow` to run full pipeline and create Release.
  - **Scheduled run**: Run daily automatically. Release will **only be created on the 1st day of each month**. Other days perform translation, dictionary update and branch push only.

### How To Use

Download cheats zip

Go to [Releases](../../releases), download latest `cheats‑*.zip`. Extract and place files to your cheat folder.

Users can place cheat files into the corresponding directory according to the cheat tool they are using.

Cheat directory for Kylin Core: `/data/Kylin/cheats`
Cheat directory for OnionHEN: `/data/OnionHEN/cheats`
Cheat directory for Yoncore: `/data/Yncore/cheats`

Once the files are in place, install the cheat tool PKG and load the cheat plugin. Launch the cheat tool from the media bar when starting a game to enable the cheats.

### File List

- `auto_translate_cheat.py`: Main translation script
- `custom_dict.json`: Custom translation dictionary, auto‑updated by workflow
- `.github/workflows/auto_sync_translate.yml`: CI/CD workflow definition

### Notes

1. You need to apply your own DeepL API key and watch your API usage quota.
2. Do NOT delete `custom_dict.json`, it stores accumulated translation entries.
3. `chinese‑build` is output branch. **Do NOT edit files directly on this branch, changes will be overwritten by CI workflow.**

---

## License | 许可

> 
> Original cheat files belong to respective upstream authors.
> Translated scripts in this project are for personal offline use only.

> 
> 原始金手指版权归上游原作者所有。本项目翻译文件仅供个人离线学习使用。
>
> 
