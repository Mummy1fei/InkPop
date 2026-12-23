# InkPop

**简体中文** · [English](README.en.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português do Brasil](README.pt-BR.md) · [Русский](README.ru.md)

[更新记录](CHANGELOG.md) · [发行页](https://github.com/Mummy1fei/InkPop/releases/latest) · [源码](https://github.com/Mummy1fei/InkPop-source)

InkPop 是基于 PhotoCraft v0.5.0 开发的 Windows 绘画与图像编辑软件。它支持熟悉的 Photoshop 工作流程，包括 PSD 编辑、选区、图层与蒙版、调整图层、自由变换、智能对象和智能滤镜。

## Windows 便携版

从[发行页](https://github.com/Mummy1fei/InkPop/releases/latest)下载 Windows x64 纯净便携 ZIP，完整解压后运行 `InkPop.exe`。如需压感，可在数位板驱动的应用程序设置中添加这个 `InkPop.exe`，再启动软件测试。

## PSD 编辑与图层合成

在 PSD 中编辑图层、蒙版和智能对象，使用自由变换移动或调整选中内容。有选区时，新建调整图层能将选区转成可编辑蒙版。智能滤镜可以在智能对象之间复制。

[![InkPop 主编辑工作区与图层面板](media/inkpop-editing-workbench.png)](media/inkpop-editing-workbench.png)

*编辑工作区 · 选区、图层和蒙版*

## 绘画与工作区

- **笔刷与混色。** 导入 Photoshop ABR 笔刷和 TPL 绘画工具预设，载入受支持的采样笔尖、纹理、双笔尖、间距和混合参数。混合器画笔支持拾色、带色和回涂混色。
- **自然笔触。** 按 F5 开启水彩或油画，调节湿度、载色、拖色及油画厚度。支持逐笔刷保存设置、采样笔尖沿轨迹铺开、三维刷毛和湿颜料流动。使用 PCraft 可保留湿颜料状态。
- **工作区。** 移动或停靠工具栏与面板，编辑右侧快捷图标，保存命名布局和自定义配色。

[![InkPop 的工具栏、画布与可调整面板](media/inkpop-workspace-docking.png)](media/inkpop-workspace-docking.png)

*工作区 · 工具栏和面板布局*

## Camera Raw 调色与镜头效果

- **胶片模拟。** 内置 47 款可离线使用的 Fotufilm 胶片色彩与色调配置，包括 Velvia 50 和 Provia 100F。可在六类照片缩略图中搜索和收藏，调节胶片强度、明暗、色彩、褪色、冷暖及高光柔化，并保存为预设。
- **镜头模糊。** 在照片上点选焦点，调节焦点范围、模糊量和散景高光增强，选择圆形、六边形或八边形散景。
- **光学与光晕。** 调节固定画面边缘的中心扭曲、晕影和红蓝径向色差。胶片红晕、镜头柔光与横向拉丝可以叠加，并可调节光晕半径及高光阈值。

胶片配置由 Fotufilm 衍生，适用 CC BY-SA 4.0。详见[来源、署名与修改说明](https://github.com/Mummy1fei/InkPop-source/blob/main/crates/algo/assets/fotufilm/NOTICE.txt)。

[![InkPop Camera Raw 的胶片模拟界面](media/inkpop-film-library.png)](media/inkpop-film-library.png)

*胶片模拟 · 片种缩略图、收藏和微调*

[![InkPop Camera Raw 光学面板与效果预览](media/inkpop-camera-raw-optics.png)](media/inkpop-camera-raw-optics.png)

*光学效果 · 胶片红晕、镜头柔光和横向拉丝*

## 源码与许可

基于 [PhotoCraft v0.5.0](https://github.com/storytold/photocraft/releases/tag/v0.5.0)。 [InkPop 发行条款](https://github.com/Mummy1fei/InkPop-source/blob/main/LICENSE-InkPop.md) · [第三方署名](https://github.com/Mummy1fei/InkPop-source/blob/main/ATTRIBUTION.md) · [版权声明](https://github.com/Mummy1fei/InkPop-source/blob/main/NOTICE)。
