# NOTICE

## Fonts / 字体

The game ships these fonts. Each keeps its own license; full texts are in `game/assets/fonts/LICENSES/`.
小游戏里用了下面这些字体，各按原来的许可，全文在 `game/assets/fonts/LICENSES/`。

| Font | Files | License |
|---|---|---|
| Fusion Pixel Font 12px (zh_hans), © 2022 TakWolf | `fusion-pixel-12px-*.woff2` | SIL Open Font License 1.1 (`LICENSES/fusion-pixel/OFL.txt`) |
| Fusion Pixel includes glyphs from Ark Pixel Font (© 2021 TakWolf) and Galmuri (© 2019–2025 Lee Minseo) | (inside the files above) | SIL Open Font License 1.1 (`LICENSES/ark-pixel/OFL.txt`, `LICENSES/galmuri/LICENSE.txt`) |
| Fusion Pixel also includes glyphs from Cubic 11, which is based on JF Dot M+H 12 (© 2005 M+ FONTS PROJECT) and M+ Bitmap Fonts (© 2002–2004 COZ) | (inside the files above) | `LICENSES/cubic-11/OFL.txt`. Despite the file name, this file starts with the fonts' own permissive notices ("Unlimited permission is granted to use, copy, and distribute them, with or without modification, either commercially or noncommercially"), then states that the font software is licensed under the SIL Open Font License 1.1 and gives its full text. Both are kept as they are |
| IBM Plex Mono Regular, © 2017 IBM Corp. | `IBMPlexMono-Regular.otf` | SIL Open Font License 1.1 (`LICENSES/IBMPlexMono-Regular.LICENSE.txt`) |

## AI-generated images / AI 生成的画面

The gongbi portraits (`outfits/*/gongbi.jpg`), the pixel layers and icons in `game/`, the covers and the film were generated with image models from OpenAI and Google (Nano Banana), from prompts written from the research. Images were chosen and checked against the research. Where something needed fixing, the model was asked to redraw that part; a few details were generated separately and put in with code (for example the painting *Dou han tu* on the wall in the Lin Daiyu chapter 89 portrait), and some close-ups are crops. No image was painted over by hand. The film's music was generated in code.

工笔定妆图、小游戏里的像素图层和图标、封面和短片，是照考据写提示词，用 OpenAI 和 Google（Nano Banana）的图像模型生成的。生成的图挑出来对照考据核对；要改的地方让模型重画那一处，个别细节单独生成后用程序拼进去（如黛玉第 89 回墙上的《斗寒图》），有些特写是裁出来的。没有用手在图上画改。短片的音乐用程序生成。

### What the models were shown / 生成时参考了什么

Besides the text prompts, the models were given these images as references: our own earlier images, and only two third-party images.

- **Our own earlier images.** The first portrait (Lin Daiyu, chapter 49) set the style, and was given as a style reference for all eight. Each face was settled first in a separate close-up and then given as the face reference for that outfit.
- **Gai Qi 改琦, *Honglou meng tuyong* 红楼梦图咏, woodblock edition of 1879, the portrait of Lin Daiyu.** Given when drawing the first Daiyu portrait and her face, with the instruction to take only her posture and the feeling of the bamboo, not to copy the composition. Since that first portrait is the style reference for all eight, all eight descend from it. Scan: <https://commons.wikimedia.org/wiki/File:Lin_Daiyu_Hongloumeng_Tuyong.jpg> (copy held by Tokyo University of the Arts; the file page notes that re-use of such reproductions may be restricted in some jurisdictions)
- **A Ming woodblock edition of *Xinjuan Nüzhenguan chonghui yuzan ji* 新镌女贞观重会玉簪记, a crop of one illustration (Chen Miaochang at tea, page 34 of the PDF below).** Given when drawing Miaoyu's face, only for the shape of the small cap and its two ribbons. Scan: <https://commons.wikimedia.org/wiki/File:NLC892-411999027132-156478_新鐫女貞觀重會玉簪記_第1冊.pdf> (copy held by the National Library of China)

Neither scan is included in this repository. No modern painting, film or TV still, stage photo or Palace Museum image was given to the models.

除了文字提示词，给模型看过的图只有下面这些：我们自己先画的图，和两张第三方的图。

- **我们自己先画的图。** 第一张定妆图（黛玉第 49 回）定了画风，八身都拿它当画风参考；每个人的脸先单独画特写定下来，再拿来当那一身的脸参考。
- **改琦《红楼梦图咏》1879 年刻本里的林黛玉。** 画黛玉第一张和定她的脸时给模型看过，写明只参考体态和竹子的气息，不照抄构图。第一张是八身共用的画风参考，所以八身都从它来。扫描：<https://commons.wikimedia.org/wiki/File:Lin_Daiyu_Hongloumeng_Tuyong.jpg>（东京艺术大学藏本；文件页提示这类翻拍在有些地区再用可能受限）
- **明刻本《新镌女贞观重会玉簪记》里一幅插图的局部（陈妙常吃茶，下面 PDF 的第 34 页）。** 画妙玉的脸时给模型看过，只看头上那顶小巾和两根带子的形。扫描：<https://commons.wikimedia.org/wiki/File:NLC892-411999027132-156478_新鐫女貞觀重會玉簪記_第1冊.pdf>（国家图书馆藏）

这两份扫描都没有放进本仓。没有给模型看过近现代画家的画、影视剧照、舞台照或故宫的图。

## Third-party images / 第三方图片

These two images in `research/images/` are not covered by this repository's CC BY-NC 4.0 license. Each keeps its original status as given by the holding museum.

本仓 `research/images/` 里的这两张图不适用本仓的 CC BY-NC 4.0，各按馆方给的原状态。

### `research/images/mia_28070_hongloumeng_embroidery.jpg`

- Title: *Dream of the Red Chamber*（《红楼梦》丝绣挂幅）
- Artist: China, unknown（作者不详）
- Date: 19th century, Qing dynasty
- Medium: silk, embroidery; 159.4 × 49.5 cm
- Collection: Minneapolis Institute of Art, accession number 92.89, Gift of Sandra K. and Peter M. Butler
- Source: <https://collections.artsmia.org/art/28070>
- License, as stated on the museum page (Rights field): "Public Domain". Mia's Copyright and Image Access policy (<https://new.artsmia.org/copyright-and-image-access>): "Images of works of art identified as in the Public Domain (CC PDM) have been identified as being free of known restrictions under copyright law, including all related and neighboring rights. … You can copy, modify, distribute and perform the works, even for commercial purposes, all without asking permission." The JPEG keeps the museum's embedded metadata, which carries Mia's general copyright notice; for this image the status above, given on the object page, is the one that applies
- Downloaded from the museum page's download link on 2026-12-21; long side reduced to 1600 px, saved as JPEG. No other changes

### `research/images/walters_35101L_qian_huian_four_beauties_fishing.jpg`

- Title: Scene from the Novel "The Red Chamber Dream"（钱慧安《四美钓鱼》）
- Artist: Qian Hui'an 钱慧安 (Chinese, 1833–1911)
- Date: 1860–1880
- Medium: ink and color on paper mounted on cloth; 38.9 × 38.4 cm
- Collection: The Walters Art Museum, Baltimore, accession number 35.101L, Acquired by Henry Walters, 1915
- Source: <https://art.thewalters.org/object/35.101L/>
- License, as shown on the museum page: a "Creative Commons License" mark that links to CC0 1.0 (<https://creativecommons.org/publicdomain/zero/1.0/>). The museum's Rights & Reproductions policy (<https://thewalters.org/about/policies/rights-reproductions/>): "it has adopted the Creative Commons Zero: No Rights Reserved or CC0 license to waive copyright and allow for unrestricted use of digital images and metadata by any person, for any purpose."
- Downloaded from the museum page's download link on 2026-12-21; long side reduced to 1600 px, saved as JPEG. No other changes

## Sources in the research / 考据里的出处

The research notes cite and link many books, articles, museum pages and images. Links point to the original pages; third-party images are not copied into this repository unless listed above. Text from the novel and from works long in the public domain is quoted in full where needed; modern books and articles are quoted only briefly, with the source. This is not legal advice.

考据里引用和链接了很多书、文章、博物馆页面和图。链接指向原页面；除上面列出的以外，别人的图都没有放进本仓。《红楼梦》原文和早已过保护期的古籍按需要引用；近现代的书和文章只引一两句，并写明出处。以上不是法律意见。
