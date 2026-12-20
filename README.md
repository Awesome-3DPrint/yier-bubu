# 一二与布布 · 绒球圣诞树

## 原图配色版 · 200 mm

松绿款的脸为焦糖棕，眼睛和嘴巴为深巧克力棕，双颊为蜂蜜黄，树顶星星为明黄。两款都保留了各自的彩色绒球、缎带和三色格纹。

![原图配色版渲染](photo-colors/docs/Photo-Colors.png)

**使用四槽 AMS，推荐 Kit14 搭配 Bow3。** 打开 Kit14 逐盘换料。若要还原图中的格纹，跳过第 6 盘，单独打印同款 Bow3 替换它。这样每次最多用三色。若只用单色打印，保留第 6 盘的纯色蝴蝶结即可。

使用格纹替换件后，松绿款合计约 333 g、21 小时 12 分，奶白款约 324 g、20 小时 16 分。

| 款式 | 拼装 · 14 盘单色 | 可选格纹 · 3 色 | 一体 · 需 16 色供料 |
| --- | --- | --- | --- |
| 松绿款 | [Kit14](photo-colors/print/Green-Kit14.3mf) · 310 g · 19 小时 25 分 | [Bow3](photo-colors/print/Green-Bow3.3mf) · 26 g · 2 小时 02 分 | [Full16](photo-colors/print/Green-Full16.3mf) · 1076 g · 73 小时 09 分 |
| 奶白款 | [Kit14](photo-colors/print/Cream-Kit14.3mf) · 303 g · 18 小时 30 分 | [Bow3](photo-colors/print/Cream-Bow3.3mf) · 24 g · 2 小时 01 分 | [Full16](photo-colors/print/Cream-Full16.3mf) · 970 g · 69 小时 16 分 |

[下载分色与装配手册](photo-colors/docs/Photo-Guide.pdf) · [查看色号与分色用量](photo-colors/docs/Colors.csv) · [定位试片](photo-colors/print/Test-Fit.3mf) · [35 个 STL 零件](photo-colors/print/Kit14-Parts.zip)

在 Bambu Studio 中选择「文件 → 打开项目」，保留 3MF 的配置。选择对应打印盘并按实际耗材和打印板重新切片。单组四槽 AMS 无法直接自动打印 Full16。松绿款 17 件，奶白款 18 件，定位后需少量点胶。

工程采用拓竹 X2D、双 0.4 mm 标准喷嘴和通用 PLA。上表为软件切片估算，包含默认支撑和换色用料。拼装版已含纯色胸前蝴蝶结，选择 Bow3 时需扣除第 6 盘。未经过实机试打。色值按参考照片近似匹配，实际外观会受光线和耗材影响，背面由正面视图推定。

[松绿 GLB](photo-colors/models/Green-Full16.glb) · [奶白 GLB](photo-colors/models/Cream-Full16.glb) · [Blender 源文件](photo-colors/models/Photo-Colors.blend) · [离线 3D 查看器](photo-colors/models/Photo-Colors.html)

点击文件后选 **Download raw file** 下载。离线查看器下载后请用浏览器打开。

---

## 旧版 · 四色简化配色

奶白款和松绿款均高 200 mm，含顶部星星。工程适用于拓竹 X2D 和 Bambu Studio。

![四色一体版模型渲染](docs/X2D-Preview.png)

### 四色版打印方式

点击文件名后选择 **Download raw file** 下载。也可通过页面顶部 **Code → Download ZIP** 获取全套文件。

| 款式 | 四色一体 · 1 盘 | 单色拼装 · 4 盘 |
| --- | --- | --- |
| 奶白 | [下载 3MF](print/four-color/Cream-4C.3mf) · 714 g · 46 小时 12 分 | [下载 3MF](print/assembly/Cream-Kit.3mf) · 18 件 · 303 g · 17 小时 04 分 |
| 松绿 | [下载 3MF](print/four-color/Green-4C.3mf) · 896 g · 58 小时 49 分 | [下载 3MF](print/assembly/Green-Kit.3mf) · 17 件 · 310 g · 17 小时 52 分 |

**[查看中文打印和拼装图解](docs/X2D-Guide.pdf)** · [试配件 3MF](print/assembly/Test-Fit.3mf) · [35 个独立 STL 零件](print/assembly/Kit-Parts-STL.zip)

### 四色版设置

1. 在 Bambu Studio 中选择 **文件 → 打开项目**，打开 3MF 并保留配置。STL 仅用于单件补打，不含颜色和排盘。
2. 确认 X2D、双 0.4 mm 标准喷嘴、PLA 和纹理 PEI 板与实机一致。默认层高 0.16 mm，3 层墙，12% 螺旋体填充。
3. **四色一体**保留整个对象和擦料塔，按下表映射 AMS。**分盘拼装**每盘只用一种颜色，可逐盘手动换料。先打约 3 g 的试配件检查松紧，再按图试装并点胶。拼装版胸前蝴蝶结为纯色。
4. 按实际耗材配置重新切片，在预览中选择「耗材」检查颜色，核对首层和支撑后再打印。

| 款式 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| 奶白 | 奶白 | 樱粉 | 柠檬黄 | 深棕 |
| 松绿 | 松绿 | 莓红 | 杏黄 | 深棕 |

四个工程均已通过 Bambu Studio 切片检查，尚未实机试打。表中用料和时间为切片估算，拼装版合计四盘，不含试配和装配时间。模型按单张正面图重建，侧面与背面为推定造型。

### 早期展示与编辑文件

[多角度效果图](models/Views.png) · [Blender 源文件](models/Starry-Fir.blend) · [奶白 GLB](models/cream.glb) · [松绿 GLB](models/green.glb) · [离线查看器](models/Starry-Fir.html)

展示模型保留原始配色和绒毛效果。离线查看器下载后用浏览器打开。打印请选用上方的 3MF 工程。
