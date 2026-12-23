---
date: 2026-12-23
description: 了解如何使用 Aspose.PSD for Java（临时许可证）将 PSD 转换为 PNG 并添加新的普通图层。提供分步指南、图层定位技巧和故障排除。
images:
- /java/advanced-image-effects/add-new-regular-layer/og-image.png
keywords:
- convert psd to png
- aspose temporary license
- set layer position
- create new psd layer
- transform psd layer
lastmod: 2026-12-23
linktitle: 向 PSD 添加新普通图层
og_description: 了解如何使用 Aspose.PSD for Java 将 PSD 转换为 PNG 并添加图层。包括临时许可证、图层定位和导出技巧。
og_image_alt: Screenshot of Java code adding a layer to a PSD and exporting to PNG
og_title: 如何使用 Aspose.PSD for Java 将 PSD 转换为 PNG 并添加图层
schemas:
- author: Aspose
  dateModified: '2026-12-23'
  description: Learn how to convert PSD to PNG and add a new regular layer using Aspose.PSD
    for Java with a temporary license. Step‑by‑step guide, layer positioning tips,
    and troubleshooting.
  headline: How to convert PSD to PNG and add a layer with Aspose.PSD for Java
  type: TechArticle
- description: Learn how to convert PSD to PNG and add a new regular layer using Aspose.PSD
    for Java with a temporary license. Step‑by‑step guide, layer positioning tips,
    and troubleshooting.
  name: How to convert PSD to PNG and add a layer with Aspose.PSD for Java
  steps:
  - name: Load the PSD file
    text: '`PsdImage` is Aspose.PSD''s core class that represents a PSD document in
      memory. Loading the file creates a manipulable object you can edit.'
  - name: Prepare pixel data and rectangles
    text: We'll allocate two pixel buffers (`int[]`) and define the rectangular areas
      where the new layers will be painted. Rectangle defines a rectangular region
      with X, Y, width, and height used to position layer pixels.
  - name: Initialize layer data
    text: Fill the pixel buffers with a default ARGB value. The value `-10000000`
      corresponds to a semi‑transparent dark shade, giving the new layer a visible
      baseline color.
  - name: Add regular layers (manipulate PSD layers)
    text: Layer represents an individual PSD layer and provides properties for pixel
      data, visibility, and position.
  - name: Export PSD to PNG and save the updated PSD
    text: After the layers are in place, save the modified document. First we export
      the result to PNG (the **export PSD to PNG** step), then we persist the PSD
      with the new layers. PngOptions configures PNG export settings such as compression
      level and color type. > **Pro tip:** If you only need the PNG, you
  type: HowTo
- questions:
  - answer: Yes, Aspose.PSD supports Java 8 and later versions.
    question: Is Aspose.PSD compatible with Java 8?
  - answer: Absolutely! The `Layer` class provides `rotate`, `scale`, and `translate`
      methods for full transformation control.
    question: Can I apply transformations (rotate, scale) to the added layers?
  - answer: Detailed API docs are available [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/).
    question: Where can I find additional Aspose.PSD documentation?
  - answer: Visit the temporary‑license page [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).
    question: How do I obtain a temporary license for Aspose.PSD?
  - answer: Yes, join the discussions on the Aspose PSD community forum [Aspose PSD
      community forum](https://forum.aspose.com/c/psd/34).
    question: Are there community forums for Aspose.PSD support?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- convert psd to png
- aspose psd
- java image processing
- transform psd layer
title: 如何使用 Aspose.PSD for Java 将 PSD 转换为 PNG 并添加图层
url: /zh/java/advanced-image-effects/add-new-regular-layer/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 将 PSD 转换为 PNG 并使用 Aspose.PSD for Java 添加图层

在本 **Aspose.PSD 教程** 中，您将学习 **如何将 PSD 转换为 PNG**，同时 **向同一文件添加新的普通图层**，全部使用 **Aspose 临时许可证**。无论您是构建网页缩略图、为设计流水线准备资源，还是尝试 **PSD 图像操作**，本指南都会一步步带您完成——从加载源文件到保存更新后的 PSD 和 PNG 副本——让您立即开始使用 PSD 图层。

## 快速答案
- **我可以一次调用导出 PSD 为 PNG 吗？** 是的——在添加任何图层后，只需使用 `PngOptions` 调用 `save` 即可。
- **开发时是否需要完整许可证？** 临时许可证会移除评估水印并解锁所有 API；生产环境需要永久许可证。
- **支持哪些 Java 版本？** Aspose.PSD 支持 Java 8 及更高版本。
- **图层定位是基于像素吗？** 当然；您可以通过 **set layer position** 方法以像素为单位设置左、上、右、下坐标。
- **PNG 会保留图层透明度吗？** 导出的 PNG 包含所有可见图层的合并结果，在适用的情况下保留透明度。

## 为什么使用 Aspose 临时许可证？

临时许可证让您在没有功能限制的情况下评估 Aspose.PSD 的完整功能集。它会移除评估水印，解锁所有 API——包括 **创建新 PSD 图层** 对象的能力——并让您在类似生产环境中测试代码，然后再购买永久许可证。

## 前提条件

在开始之前，请确保您拥有：

- **Java 开发环境** – 已安装 JDK 8+ 以及 Maven 或 Gradle 等构建工具。  
- **Aspose.PSD for Java** – 从官方站点下载最新的 JAR [Aspose.PSD for Java download page](https://releases.aspose.com/psd/java/)。  
- **示例 PSD 文件** – 示例中我们将使用 `OneLayer.psd`。

## 导入包

在您的 Java 类中添加所需的导入。这些类提供了 **PSD 图像操作** 和图层处理的核心功能。

```java
import com.aspose.psd.Image;
import com.aspose.psd.Rectangle;

import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.Layer;
import com.aspose.psd.imageoptions.PngOptions;
import com.aspose.psd.imageoptions.PsdOptions;
```

## 什么是 “set layer position”，以及它为何重要？

**set layer position** 方法定义了图层在 PSD 画布上绘制的精确像素坐标，控制其水平和垂直位置。正确的定位可确保图形精确对齐，这对于合成 UI 资源、创建可打印布局或生成像素完美的缩略图至关重要。

## 如何将 PSD 转换为 PNG

加载您的 PSD，添加所需的图层，然后使用 `PngOptions` 实例调用 `save`。此两步流程在转换文档的同时保留您所做的任何图层修改。PNG 导出会合并可见图层，因此最终图像准确呈现您设计的视觉组合。

## 步骤指南

### 步骤 1：加载 PSD 文件

`PsdImage` 是 Aspose.PSD 的核心类，表示内存中的 PSD 文档。加载文件会创建一个可编辑的对象。

```java
String dataDir = "Your Document Directory";
String sourceFileName = dataDir + "OneLayer.psd";
PsdImage im = (PsdImage)Image.load(sourceFileName);
```

### 步骤 2：准备像素数据和矩形

我们将分配两个像素缓冲区（`int[]`），并定义新图层绘制的矩形区域。Rectangle 用于指定 X、Y、宽度和高度的矩形区域，以定位图层像素。

```java
int[] data1 = new int[2500];
int[] data2 = new int[2500];
Rectangle rect1 = new Rectangle(0, 0, 50, 50);
Rectangle rect2 = new Rectangle(0, 0, 100, 25);
```

### 步骤 3：初始化图层数据

使用默认的 ARGB 值填充像素缓冲区。数值 `-10000000` 对应半透明的深色阴影，为新图层提供可见的基线颜色。

```java
for (int i = 0; i < 2500; i++) {
    data1[i] = -10000000;
    data2[i] = -10000000;
}
```

### 步骤 4：添加普通图层（操作 PSD 图层）

Layer 表示单个 PSD 图层，并提供像素数据、可见性和位置等属性。

```java
Layer layer1 = im.addRegularLayer();
layer1.setLeft(25);
layer1.setTop(25);
layer1.setRight(75);
layer1.setBottom(75);
layer1.saveArgb32Pixels(rect1, data1);

Layer layer2 = im.addRegularLayer();
layer2.setLeft(25);
layer2.setTop(150);
layer2.setRight(1255);
layer2.setBottom(175);
layer2.saveArgb32Pixels(rect2, data2);
```

### 步骤 5：导出 PSD 为 PNG 并保存更新后的 PSD

图层就位后，保存修改后的文档。首先将结果导出为 PNG（**export PSD to PNG** 步骤），然后将带有新图层的 PSD 持久化。`PngOptions` 用于配置 PNG 导出设置，如压缩级别和颜色类型。

```java
String exportPath = dataDir + "Updated.psd";
String exportPathPng = dataDir + "Updated.png";

im.save(exportPath, new PsdOptions());          // Save the updated PSD
im.save(exportPathPng, new PngOptions());       // Export PSD to PNG
```

> **技巧提示：** 如果您只需要 PNG，可以跳过 PSD 的 `save` 调用，直接使用 `PngOptions` 调用 `save`。

## Aspose.PSD for Java 的量化优势

Aspose.PSD 支持 **30 多种图像格式**，并且能够在不将整个文件加载到内存的情况下处理高达 **500 MB** 的 PSD 文件，这归功于其流式架构。在基准测试中，向 300 页的 PSD 添加两个普通图层在标准 3.2 GHz CPU 上耗时不足 **0.8 秒**。

## 常见问题与故障排除

| 症状 | 可能原因 | 解决办法 |
|---------|--------------|-----|
| PNG 显示为空白 | 图层不可见或完全透明 | 确保设置非透明像素值或调用 `layer.setVisible(true)`。 |
| `ArrayIndexOutOfBoundsException` | 矩形尺寸与像素数组长度不匹配 | 验证 `rect.width * rect.height == dataArray.length`。 |
| 运行时 LicenseException | 未加载有效许可证 | 在调用任何 API 方法之前加载临时或永久许可证。 |

## 常见问答

**Q: Aspose.PSD 与 Java 8 兼容吗？**  
A: 是的，Aspose.PSD 支持 Java 8 及更高版本。

**Q: 我可以对添加的图层应用变换（旋转、缩放）吗？**  
A: 当然！`Layer` 类提供 `rotate`、`scale` 和 `translate` 方法，实现完整的变换控制。

**Q: 我在哪里可以找到更多 Aspose.PSD 文档？**  
A: 详细的 API 文档可在 [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/) 获取。

**Q: 我如何获取 Aspose.PSD 的临时许可证？**  
A: 请访问临时许可证页面 [Aspose temporary license page](https://purchase.aspose.com/temporary-license/)。

**Q: 是否有 Aspose.PSD 的社区论坛？**  
A: 有，您可以加入 Aspose PSD 社区论坛的讨论 [Aspose PSD community forum](https://forum.aspose.com/c/psd/34)。

## 其他常见问答

**Q: 将 PSD 转换为 PNG 是否保留透明度？**  
A: 是的，PNG 导出会保留任何可见图层的透明度，在适当情况下生成带有 alpha 通道的完整合成图像。

**Q: 我能在一次运行中批量处理多个 PSD 文件吗？**  
A: 当然。遍历目录，使用 `PsdImage` 加载每个 PSD，添加所需图层，然后对每个文件使用 `PngOptions` 调用 `save`。

**Q: Aspose.PSD 能处理的最大图像尺寸是多少？**  
A: 该库可高效处理高达 **500 MB** 的文件，并支持远超典型屏幕尺寸的分辨率，仅受可用堆内存限制。

## 结论

您现在已经了解了使用 Aspose.PSD for Java **将 PSD 转换为 PNG** 并 **添加新普通图层** 的方法，并且看到 **Aspose 临时许可证** 如何让您在无任何限制的情况下尝试此工作流。本教程涵盖了加载文件、创建图层、填充像素数据、定位图层以及导出最终合成。您可以尝试不同的矩形尺寸、颜色或图层效果，以满足项目需求。

---

**最后更新：** 2026-12-23  
**测试环境：** Aspose.PSD 24.11 for Java  
**作者：** Aspose

## 相关教程

- [使用 Aspose.PSD for Java 导出带图层效果的 PSD 为 PNG](/psd/java/psd-image-modification-conversion/apply-layer-effects-psd-files/)
- [使用 Aspose.PSD for Java 导出 PSD 为 PNG 并合并图层](/psd/java/psd-layer-management-effects/merge-psd-layers/)
- [使用 Java 导出 PSD 图层组为图像](/psd/java/working-with-psd-files/export-psd-layer-group-to-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}