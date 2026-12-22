# 莲池潮汐

![金色水波里，两尾锦鲤绕着逐层盛开的莲花游过。](preview.gif)

[十秒有声短片](demo.mp4) · [竖版画稿](example.png) · [English](README.md)

镜头靠近时，留意红白锦鲤的尾巴。鱼身从鳃后开始弯曲，波动一路传到尾鳍。两尾鱼游到对方原来的位置，池心的粉莲随之开放。

## 自己导演第二遍

下载仓库 ZIP 并解压，用 Chrome 打开本地 [index.html](index.html)。整座池塘都在这一个文件里，可断网运行。如果设备启用了减少动态效果，请按 **Play** 开始。

1. 把滑杆拖到 **4.00** 秒，先选 **Hold bud** 保持花苞，再选 **Open now** 让花立即绽放。两条鱼留在原位，方便对照花瓣和水面的变化。
2. 选 **Auto bloom** 回到原片节奏。点水面继续播放并激起涟漪，拖动滑杆可清除手动添加的涟漪。
3. 在 **7.50** 秒暂停，点 **9:16 print** 保存带边框的 1080 × 1920 竖图。点 **PNG** 保存 1080 × 1080 方图。焦点在池塘上时，空格控制播放，回车激起水波，左右键每次移动 1/24 秒。

可以直接对照[首帧](before.png)与[末帧](after.png)。互动页静音，短片用同一套绘图代码逐帧输出，另配原创合成乐曲和水声。

## 用 HappyOyster 1.5 Adventure 试同一个场景

[百炼 12 月 22 日的上架记录](https://docs.bailian.console.aliyun.com/zh/model-studio/newly-released-models#region-0-2026-12-22-happyoyster-1-5-adventure)列出了探索中实时改变场景和角色行为的能力。按[中英文提示词](prompts.md)依次改变水面和花朵，观察鱼的斑纹能否保持一致。上游服务有独立的[使用与计费规则](https://www.alibabacloud.com/help/en/model-studio/model-pricing)。

本仓库的画面、动画和声音均由 Teruns 本地制作。网页使用预设动作，未接入模型或自然语言解析。提示词尚未在云端模型实测。

## 制作片名海报

保存[竖版画稿](example.png)，打开 [Teruns Travel Reel](https://teruns.com/travel-reel?utm_source=github&utm_medium=lotus_tide&utm_campaign=cover_motion&utm_content=travel-reel)，选择刚才的图片和竖版布局。主标题填 **Lotus Tide**，副标题填 **After the rain**，导出 PNG 海报。下方留白可放标题，双鱼都保留在画框里。站内工具只负责海报排版，池塘动画在本仓库运行。

仓库内原创文件按 [MIT 许可](LICENSE)提供。
