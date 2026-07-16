# Ecom Visuals

`ecom-visuals` 是一个用于生成、批改和迭代电商产品图提示词的 Codex Skill，面向 Amazon A+ / Premium Listing 风格页面，以及更高端、更克制的产品视觉表达。

它特别适合以下类型的商品图需求：

- 主图 / Hero 图
- 卖点图 / Feature Benefit 图
- 局部细节图 / Detail Zoom 图
- 材质工艺图
- 尺寸容量图
- 规格说明图
- 场景图 / Lifestyle 图
- 对比图
- 包装清单图

相比廉价信息图风格，这个 Skill 更偏向 Apple、Stanley、YETI、Hydro Flask 一类品牌详情页的高级质感与商业摄影语言。

## 这个 Skill 能做什么

当你需要下面这些能力时，`ecom-visuals` 会比较合适：

- 为商品详情页编写可直接用于出图的提示词
- 基于参考图锁定产品外形与结构一致性
- 把模糊需求整理成结构化、可复用的提示词
- 批改已有商品图并给出下一版优化方向
- 为不同图片类型建立模板化提示词
- 降低 AI 感、塑料感、背景乱、文字假字等问题
- 在用户需要多张卖点图、场景图、结构图时，规划成一套统一但不重复的图组

## 核心方法

这个 Skill 使用一套可重复的八模块结构来写提示词：

1. 任务目标
2. 产品一致性锁定
3. 构图
4. 卖点表达
5. 卖点文案与规格内容
6. 视觉层级
7. 标注与辅助元素
8. 摄影、材质与负面约束

对于开放式需求，它还会先做图组规划。也就是说，“卖点图”“场景图”“结构图”不会硬塞进一张图里，而是先拆成多张各自主题明确的图片，再统一产品锁定、配色、光线和视觉语言。

这样做的好处是：

- 更容易迭代
- 更容易定位问题
- 更适合批量复用到不同产品
- 更适合生成完整商品详情页图片组

## 最适用的场景

`ecom-visuals` 特别适合：

- 保温杯、随行杯、饮水杯等饮具类商品
- Amazon 详情页整套图片设计
- 需要品牌感、页面质感和高级商业摄影风格的商品图
- 需要控制文字、尺寸线、放大窗口、对比道具的页面
- 已有图接近可用，但还需要做“批改 + 重写提示词”的场景

如果商品必须严格参考提供的产品图，保持结构、比例、材质、颜色和配件一致，这个 Skill 的优势会更明显。

## 示例案例

下面这套保温杯图片是基于本 Skill 的思路产出的示例，已一并放入仓库，方便直接查看效果。

### 1. 主图与基础视图

`Hero 主图`

![Hero 主图](examples/tumbler/hero.png)

`六视图`

![六视图](examples/tumbler/views-6.png)

### 2. 卖点图

`卖点图 1：吸管盖 / 防漏结构`

![卖点图 1](examples/tumbler/feature-lid.png)

`卖点图 2：双层真空保温 / 18/8 不锈钢`

![卖点图 2](examples/tumbler/feature-insulation.png)

### 3. 场景图

`办公场景`

![办公场景](examples/tumbler/scene-office.png)

`通勤场景`

![通勤场景](examples/tumbler/scene-commute.png)

`健身场景`

![健身场景](examples/tumbler/scene-gym.png)

### 4. 规格与细节图

`尺寸规格图`

![尺寸规格图](examples/tumbler/spec-size.png)

`细节材质图`

![细节材质图](examples/tumbler/detail-material.png)

### 5. 这套案例体现了什么

这组图比较完整地展示了 `ecom-visuals` 的典型能力：

- 同一产品在多张图中保持外观、颜色、结构一致
- 卖点图把“功能表达”和“高级感”尽量平衡，而不是做成廉价大字报
- 场景图围绕真实使用时刻展开，避免喧宾夺主
- 规格图控制了尺寸线、容量信息和留白关系
- 细节图强调材质、盖体结构和局部做工

## 内置参考文件

仓库中包含以下参考文档：

- `references/input-contract.md`  
  定义输入模式，例如参考图模式、纯概念模式、批改模式、模板构建模式。
- `references/image-types.md`  
  说明主图、卖点图、细节图、材质图、尺寸容量图、规格图、场景图、对比图、包装清单图等类型的写法。
- `references/amazon-a-plus.md`  
  Amazon A+ / Premium Listing 的页面逻辑和常见模块建议。
- `references/prompt-patterns.md`  
  常用提示词模块与表达模式。
- `references/critique-checklist.md`  
  用于批改已有商品图时的检查清单。
- `references/anti-ai-artifacts.md`  
  用于降低 AI 感、假文字、错误背景和构图异常的问题。
- `references/output-format.md`  
  规范提示词包、批改结果和模板化输出的格式。

## 典型工作流

1. 从产品参考图或产品简报开始。
2. 确定图片类型。
3. 锁定产品不可变的结构特征。
4. 判断是单张图还是整套图。
5. 如果是整套图，先给每张图分配一个主信息点。
6. 按八模块结构编写每张图的提示词。
7. 生成图片。
8. 批改结果。
9. 继续收紧构图、层级、道具、背景和约束条件，进入下一轮迭代。

在更接近商用落地的流程里，这个 Skill 也建议把工作拆开：

- 用 AI 负责画面布局、产品渲染、场景氛围和视觉方向
- 对于精确文字、尺寸线、箭头、连接线等内容，必要时再用 Canva、Figma、Photoshop 做手工收尾

## 示例指令

可以这样调用这个 Skill：

- `Use ecom-visuals to write a premium Amazon A+ 卖点图提示词，用于这款保温杯。`
- `Use ecom-visuals to 批改这张商品图，并改写成更强的健身恢复场景。`
- `Use ecom-visuals to 生成一个尺寸容量图提示词，尺寸线要克制、干净。`
- `Use ecom-visuals to 把这个粗略想法整理成可复用的模块化提示词模板。`
- `Use ecom-visuals to 为这款耳机规划完整商品图组，包含卖点图、场景图和结构图。`
- `Use ecom-visuals to 分别生成办公、通勤、健身、旅行四种独立场景图提示词。`

## 仓库结构

```text
ecom-visuals/
  README.md
  SKILL.md
  agents/
    openai.yaml
  examples/
    tumbler/
      hero.png
      views-6.png
      feature-lid.png
      feature-insulation.png
      scene-office.png
      scene-commute.png
      scene-gym.png
      spec-size.png
      detail-material.png
  references/
    amazon-a-plus.md
    anti-ai-artifacts.md
    critique-checklist.md
    image-types.md
    input-contract.md
    output-format.md
    prompt-patterns.md
```

## 备注

- 这个仓库是一个 Codex Skill，不是独立应用。
- 仓库本身很轻，核心能力主要来自 `SKILL.md` 的工作流设计和 `references/` 下的参考文档。
- 对于需要绝对准确的文字排版、尺寸标注、连接线和参数表述，仍然建议后期人工微调。
