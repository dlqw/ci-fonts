# ci-fonts · 词 App 字体分发

「词 · 填词格律检查器」按需下载的字体子集（设置 · 外观 · 字体）。

所有字体以 SIL Open Font License 1.1 发布，许可全文见 [licenses/](licenses/)。
本仓库仅承载字体二进制与许可文本，应用源码在私有仓库。

## fonts-v1

| 文件 | 字体 | 来源 |
|---|---|---|
| ci_display_regular/medium.ttf | 霞鹜文楷 | [lxgw/LxgwWenKai](https://github.com/lxgw/LxgwWenKai) |
| ci_font_wenjin.ttf | 文津宋体 | [takushun-wu/WenJinMincho](https://github.com/takushun-wu/WenJinMincho) |
| ci_font_shansong.ttf | 思源宋体 | [adobe-fonts/source-han-serif](https://github.com/adobe-fonts/source-han-serif) |
| ci_font_xingkai.ttf | 演示夏行楷 | [maoken-fonts/slidefont](https://github.com/maoken-fonts/slidefont) |
| ci_font_youran.ttf | 演示悠然小楷 | 同上 |

子集由 pyftsubset 按「界面 + 词文全集」生成（约 6230 字），OFL 义务（随附许可、不单独售卖）已履行。
