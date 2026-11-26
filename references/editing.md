# 参考图编辑写法

以下结构与来源绑定规则归纳自官方编辑指南；局部材质、风格串入和多图验收注意项结合 AllBuy 实测。先确认图片确实作为生成输入，按实际上传顺序观察。

目标为漫转真或真人 Coser 摄影时，同时读 [漫转真直接反推](anime-to-photo.md)：逐项写出原图中具体人物、服装、物件与背景的真实结构和材质，不只追加一段通用的“全图写实”要求。

## 一段文字的组织顺序

最终提示词写成一个连续的纯文本段落：**来源定义 → 目标画面概述及各项保留/借用关系 → 改变或新增内容的最终细节**。不在段落内部加“来源”“关系”等小标题。输入顺序及比例可以在提示词外另列。

### 1. 来源定义

- 用 `<Picture 1>`、`<Picture 2>` 对应真实输入顺序，把 `@图1`、`@Picture1` 等称呼归一为这些标记。顺序变化时同步更新词，不能按文件名猜顺序。
- 一个身份由多图共同支持时，逐一明确引用 `<Picture 1>`、`<Picture 2>` 等实际图片，不写笼统的“所有图”或范围。多张供体冲突时明确各图负责的特征，不让模型自行混合身份。
- 用 `<Subject 1>`、`<Subject 2>` 定义需要独立操作的**范围**。范围可以是某个人的脸、衣服、一组道具、瓶盖、瓶身、背景或构图属性；不是一张图片只能对应一个 Subject。
- 只借风格时，把 Subject 定义为纸纹、透明洗色、线条、配色或笔触等属性，而不是把供体人物整体定义为风格。只借颜色时定义颜色属性；不连带导入供体形状、材质或人物。
- 范围内清楚可读的文字与数据在定义中转录一次，包含之后将被修改的文字。模糊、遮挡或不可读部分不猜测、不擅自纠字、翻译或删除。
- 完全新增的内容，或删掉后不再用于任何关系的内容，不必强行为其创建 Subject。完全不保留任何来源内容或属性时可直接从目标概述开始，同时如实说明实际是否使用了图像条件。

用可见位置或形态定位不认识的物体，不猜陌生物种、设备型号或隐藏部件。密集文字先放大读清，重要姓名、缩写、日期、数值保留原拼写，不按熟悉的词自动纠正。未提及内容默认稳定；变化可能波及的重要非目标元素要显式追踪，但无需给每个小零件编号。

### 2. 目标概述与关系

用 `The target image…` 说明成品是什么。然后给每个来源范围建立独立、无冲突的关系：

| 关系 | 写法要点 |
| --- | --- |
| 完全保留 | 单独一句 `<Subject 1> is fully preserved.`，之后只用 Subject 标记引用，不再复述一遍外观 |
| 部分保留 | 写清留下什么、改变什么；例如衣服版型与面料保留，颜色改变 |
| 属性转移 | 点名来源属性和目标载体；例如仅借颜色到瓶盖，不借供体轮廓 |
| 弱参考 | 指出借用的品质和允许变化的部分；不能把弱参考描述成精确保留 |

“完全保留”包括数量、位置、状态、外观和作用。移动、缩放、旋转、重新打光、被新物遮挡或接收新的阴影都属于变化。不能一边声称整个人完全保留，一边改其衣服、姿势或遮挡：缩小保留范围，或改成部分保留。

同一 Subject 在所有目标用途中的状态要合并判断：复制出额外实例就改变了数量或角色，不能因为原来的那一份没动而写整体完全保留。每个已定义 Subject 都要有自己的关系，不能用“其他都不变”跳过已定义的范围。

精确颜色转移直接引用供体的颜色属性，不凭肉眼猜 HEX 或换成近似色名；用户给了明确色值则保留其值。供体属性被用于另一对象，不因此自动称为“部分保留”；精确转移与允许适配的弱参考要区分。借颜色不带入供体纹理、材质与形状，借衣服不自动带入原模特或背景。

瓶盖金属化可能影响邻接反射；换背景可能影响轮廓光和接触阴影。提示词应准确说明这些变化，不用互相矛盾的“全都不变”换取表面上的强约束。模型理解保留意图不等于像素级锁定。

### 3. 最终变化细节

描述结果状态，让成品完整可见。例如写空出的桌面或新的持物状态；移动不是复制，不要同时留下原物。补足用户要求的新场景、服装、布局或文案，而不是只写“请替换”。

对部分保留范围，只补变化所需细节，避免再次长篇复述已保留外观；对属性转移或弱参考，描述这些性质在目标载体上的表现。概述和关系已足够时及时结束；新增环境或全局风格才需要相应更多描述。

简化旁边的文案不授权重画保留的图表；移动或缩放一张图，也不等于可以改变其内部标签、数值和拓扑。目标画面尚不存在，来源观察不能写成对成品已经实现的事实。

修改文字时，来源定义保留旧字，目标细节给出完整的新句子、整行或字段；翻译任务写出实际译文。只将应出现在画面上的文字放入文字内容，避免把解释性批注印进图里。

只输出发生变化的完整目标行或字段，无需再抄各条未变行。压缩文案时保留事实限定、期限、数量与适用范围；用户另要的图外配文也完成并标明用途。文字本身可以是祈使句，不能因“描述最终状态”而擅改应印出的原句。

需要新写文案时，按用户指定语言，否则按用户语言；视觉描述仍按默认英文组织。字面内容用引号标明，保留原文自身的撇号，必要时用外层双引号，避免把解释或省略提示当成要印出的文字。

文字中的空格按来源和目标文案原样保留，不自动替换成全角空格。除任务明确新增或替换的内容外，说明不增加其他文字，并保留未被指定修改的来源文字。不能对含有应保留标签或文字的编辑笼统写整幅 `no text`。

## 局部编辑中的颜色与渐变保留：AllBuy 实测补充

先把变化范围和非目标颜色范围分开。只改一个零件时，来源定义应覆盖容易被连带重画的颜色属性；不能把含有渐变、涂层或有色边缘的物体一概描述成无色透明材质。保留关系以实际来源的色相、明度、饱和度、渐变位置、过渡高度和表面质感为基准，按任务选用，不猜色号。

- **缺失与过量采用不同改法。** 颜色丢失时补回来源属性与保留范围；颜色恢复却过深或过艳时，先检查并撤去 `saturated`、`vivid`、`deep` 等非必要强化及重复强调。直接引用原图的颜色程度，再作受控复测；不叠加一串相反色名或擅自全图降饱和。
- **改动目标与保留目标独立判断。** 零件换成正确材质，不能抵消瓶身、衣服、肤色或包装改色。邻接反光可允许局部适配，但不因此授权整个物体的涂层、玻璃颜色或渐变改写。
- **同时看原图和上一版。** 保留项须对照原图；只比旧失败图容易把“重新有了蓝色”误判为“准确保色”。看完整对象与同一局部，分别记录色相、明度、饱和度、分布和材质；缩略图用于浏览，不能支持精确色差或像素锁定结论。文字中写了 `exact`、百分比或“完全保留”都不构成执行证明。

这些是诊断与改词方向。实际测试仍可能从颜色缺失转为过度强化，也可能撤词后又丢失颜色；按所有样本记录改善与回退，在用户指定的最后一轮后停止，不靠继续抽样掩盖未解决的保真限制。

## 画幅与扩图

用户明确的目标尺寸或比例优先；没有要求时通常保留基底画布。脸、颜色或衣服供体不决定目标构图。

明确选定的画布尺寸优先于冲突的笼统“横版/竖版”措辞；尺寸计算依据原始显示宽高，不使用缩略图、补边预览或截图外框尺寸。画幅变化不代表每个 Subject 都改变，但实际已重新取景的构图不能声明完全保留。嵌入屏幕大小、面板个数与整张画布分开判断。

先由原图宽高判断扩展方向：横图变方图通常向上下扩展；竖图变方图通常向左右扩展。对象缩小不是画布变方。要求宽度变成原来的 1.5 倍而高度不变时，新比例是原比例乘 1.5。不要边裁掉原主体边宣称完整扩图；像素级保留需匹配实际工具能力。

## 多图和资产多视图：AllBuy 实测补充

- 多图分别承担身份、衣服、物体、姿态或风格来源时，每项都要有明确去向，避免所有参考都被当成整张内容照搬。风格供体中的强人物仍可能串入，即使文字明确禁止也不能保证隔离。
- 服装只有局部参考时，不声称已经复刻不可见的背面、完整裁片和长度。换装需核对脸、领口、袖口、刺绣、衣摆及体型，而非只看整体像不像。
- 三/四视图先确定同一资产的共享轮廓、比例、颜色、材质和配件，再逐格指定正面、侧面、背面和另一侧。检查是否只是重复正脸、左右镜像或生成了不同资产；未提供的背面设计属于补全，需与观察事实区分。
- 接入可用的图片数与每张图片有效对应是两回事。即使流程接收全部输入，仍需逐图查漏项、重复、错序、主体融合和背景串入。
- 连续编辑先确认输入确为用户要继续修改的版本，将已经接受的颜色、服装和环境作为本轮约束继承；不重新上传最早原图却声称保留了上一步。旋转、移动或复制主体时检查与之对应的倒影、投影及遮挡，删除时补出合理的承载面。
- 多景别分镜逐格指定必须露出的商品、脸、标签或动作，并区分保持身份、保持造型、保持构图与像素不变。整体风格相近不代表每个保留维度都已兑现。

## 完整例子：只让瓶盖金属化

示例输入假设：图 1 是浅黄色透明玻璃香水瓶，瓶身印有清楚的 `LUMA`，原盖为哑光白色。实际使用时按真实图片重新定义，不能把本例当成对未见图片的观察。

```text
The matte white cap on the perfume bottle in <Picture 1> is <Subject 1>. The transparent pale-yellow glass bottle body, including its printed 'LUMA' label, is <Subject 2>. The target image is the same perfume product composition with a polished gold-metal cap. <Subject 1> is partially preserved; its shape, size, position and fit on the neck remain while its surface material changes to polished gold metal. <Subject 2> is partially preserved; its transparent glass construction, pale-yellow liquid, printed label and position remain, with only localized reflections near the cap adapting to the new metal surface. The gold material ends exactly at the cap-to-neck seam. The lower neck and bottle body remain visibly transparent, with the liquid level readable through the glass. Soft gold highlights follow the curved cap surface. The framing, tabletop and background retain their source composition, allowing only the small reflection changes caused by the new cap.
```

输入：`<Picture 1>` 为产品原图。比例：保留原图。以局部范围、邻接材质和接缝界定变化；材质边界正确后仍需核对比例、标签与场景。

## 完整例子：只借第二图的水彩属性

示例输入假设：图 1 为蓝盖香水瓶与一枝兰花的白底静物，图 2 为含人物的水彩插画。例子中的物件清单须按实际图 1 修改。

```text
The blue-capped perfume bottle and the single orchid stem arranged against the white background in <Picture 1> are <Subject 1>. The transparent pigment washes, softly broken ink outlines and fine watercolor-paper texture visible in <Picture 2> are <Subject 2>. The target image is a watercolor still life of the perfume bottle and orchid alone. <Subject 1> is partially preserved; the object inventory, bottle silhouette, cap color, orchid placement and white background composition remain while the rendering medium changes. The pigment transparency, line quality and paper texture of <Subject 2> are transferred to the still-life surfaces and their soft shadows. The bottle and orchid are the only subjects, with open white paper around them. Blue washes describe the cap, pale translucent washes define the glass, and restrained ink contours separate the orchid petals. No person or figure appears in the target image.
```

输入：图 1 为内容源，图 2 只提供所定义的媒介属性。比例：保留图 1。此类隔离在实测中仍有失败；若用户允许另开方案，可改用弱主体风格参考或单图加文字描述，并明确记录参考条件发生了变化。
