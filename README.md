# Rill · 手冲咖啡壶

BB-0322　|　Blender 4.5.3 LTS　|　Cycles · AgX　|　1920 × 1080　|　24 fps · 30 秒

[全片小样 · 4.4 MB](https://raw.githubusercontent.com/sansi112/rill-studio-5476/main/Review_v0.9.mp4)　[第二镜试片](https://raw.githubusercontent.com/sansi112/rill-studio-5476/main/Trial_v0.1.mp4)　[工程包 · 7.8 MB](https://raw.githubusercontent.com/sansi112/rill-studio-5476/main/Rill_Project.zip)

![三镜首中尾与成片时间码](Contact.jpg)

[完整分卷](https://github.com/sansi112/rill-studio-5476/releases/tag/v1.1) · [成片原件 ZIP](https://github.com/sansi112/rill-studio-5476/releases/download/v1.1/Rill_Film.zip) · [核验记录](checks.txt)

## 看动作

**SH01**　沿鹅颈壶嘴根部上移，整壶亮相。温度表先离开盖座，壶身抬升，把手退出。

**SH02**　转到高位看表盘和壶盖，再从侧面看壶嘴、密封圈和底盘分离。

**SH03**　底盘归位，密封圈、壶盖和侧件依次回收，最后锁回表头。

## 打开镜头

只需解压 Rill_Project.zip，打开 Rill/01_project/SH02.blend，查看姿态骨骼和相机曲线，按 F12 重渲。三镜各有 240 帧，刚体缓存内嵌。单独的工程包带剪辑和声轨，使用剪辑前需恢复完整图序。

## 恢复全部图序

全包约 2.69 GB。图序采用 JPEG XL 无损压缩，下载量减少 44.5%。恢复工具按清单下载分卷，校验 SHA-256，解码为 720 张 RGB16 PNG。用 Python 3.12 在仓库目录执行。建议预留 12 GB。下载中断可重跑，已下载全套 ZIP 可在第二条命令后加 `--offline 分卷目录`。

```text
python -m pip install -r requirements.txt
python restore.py ./delivery --jobs 4
python verify.py ./delivery/Rill
blender -b --factory-startup --disable-autoexec --python-exit-code 1 -P reopen.py -- ./delivery/Rill
```

第三条使用 FFmpeg，第四条使用 Blender 4.5.3 LTS。打开 Rill/05_edit/Master.blend 检查图序与 WAV。测试在 Windows 同机不同目录运行，未在第二台实体电脑测试。

[工程清单](manifest.json) · [分镜表](shotlist.csv) · [权属及许可范围](rights.md) · [素材来源](third_party.csv) · [逐项附件](contract_files.csv)

按每秒 25 元，30 秒计人民币 750 元。以客户确认的有效秒数为准。授权附件待双方核对，未签章。
