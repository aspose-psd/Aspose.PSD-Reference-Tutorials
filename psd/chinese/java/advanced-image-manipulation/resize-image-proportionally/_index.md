---
date: 2026-12-12
description: 了解如何使用 Aspose.PSD for Java 调整图像大小并将 PSD 转换为 PNG，涵盖缓存、比例缩放和 PNG 导出。
keywords:
- convert psd to png
- save psd as png
- how to cache image
- resize image without distortion
- proportional image scaling
lastmod: 2026-12-12
linktitle: 将 PSD 转换为 PNG 并按比例调整大小
og_description: 了解如何使用 Aspose.PSD for Java 调整图像大小并将 PSD 转换为 PNG，这是一款具有比例缩放功能的快速 Java
  图像转换解决方案。
og_image_alt: Developer guide showing PSD to PNG conversion and proportional resizing
  using Aspose.PSD in Java
og_title: 如何使用 Aspose.PSD 调整图像大小并将 PSD 转换为 PNG
schemas:
- author: Aspose
  dateModified: '2026-12-12'
  description: Learn how to resize image and convert PSD to PNG with Aspose.PSD for
    Java, covering caching, resizing, and PNG export.
  headline: How to resize image and convert PSD to PNG with Aspose.PSD
  type: TechArticle
- description: Learn how to resize image and convert PSD to PNG with Aspose.PSD for
    Java, covering caching, resizing, and PNG export.
  name: How to resize image and convert PSD to PNG with Aspose.PSD for Java
  steps:
  - name: '**Java Development Kit (JDK)** – Java 8 or later installed.'
    text: '**Java Development Kit (JDK)** – Java 8 or later installed.'
  - name: '**Aspose.PSD for Java** – download the latest JAR from the official site [Aspose.PSD
      for Java download page](https://releases.aspose.com/psd/java/).'
    text: '**Aspose.PSD for Java** – download the latest JAR from the official site [Aspose.PSD
      for Java download page](https://releases.aspose.com/psd/java/).'
  - name: A sample PSD file (`sample.psd`) placed in a directory you can reference
      from your project.
    text: A sample PSD file (`sample.psd`) placed in a directory you can reference
      from your project.
  type: HowTo
- questions:
  - answer: Aspose.PSD supports PSD, PNG, JPEG, BMP, GIF, and many more. See the full
      list in the [documentation](https://reference.aspose.com/psd/java/). For the
      full API reference, see the guide **here**.
    question: Is Aspose.PSD compatible with all image formats?
  - answer: Yes. Purchase a commercial license on the [Aspose store](https://purchase.aspose.com/buy).
    question: Can I use Aspose.PSD for commercial projects?
  - answer: Absolutely – request a [temporary license request page](https://purchase.aspose.com/temporary-license/)
      for evaluation purposes.
    question: Are temporary licenses available for testing?
  - answer: The [Aspose.PSD forum](https://forum.aspose.com/c/psd/34) is a great place
      to ask questions and share solutions.
    question: Where can I find community support?
  - answer: Detailed API docs are available [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/).
    question: How do I access the full API reference?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- convert PSD
- Aspose.PSD
- Java image processing
- image resizing
- PSD to PNG
title: 如何使用 Aspose.PSD 调整图像大小并将 PSD 转换为 PNG
url: /zh/java/advanced-image-manipulation/resize-image-proportionally/
weight: 17
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.PSD 调整图像大小并将 PSD 转换为 PNG

## 介绍

如果您需要在保持原始宽高比的同时 **convert PSD to PNG**，并且还想了解 **how to resize image** 而不失去质量，那么您来对地方了。在本 **Aspose.PSD Java** 教程中，我们将完整演示一个 **java image processing tutorial**，展示如何按比例 **how to resize image** 文件，缓存图像以获得最佳性能，最后将结果保存为 PNG。完成后，您就可以将此工作流集成到任何基于 Java 的图像处理流水线中。

## 快速答案
- **Can Aspose.PSD convert PSD to PNG?** 是的——只需加载 PSD 并使用 `PngOptions` 保存即可。  
- **Does the library support proportional resizing?** 当然；使用 `resizeWidthProportionally` 和 `resizeHeightProportionally`。  
- **Do I need to cache the image first?** 缓存（`image.cacheData()`）可提升大 PSD 文件的性能。  
- **What Java version is required?** 完全支持 Java 8 或更高版本。  
- **Is a license required for production?** 是的，商业许可证可去除评估水印。

## 什么是 “convert PSD to PNG”，以及它为何重要？

**Convert PSD to PNG** 是指将分层的 Photoshop 文档转换为单层、无损的 PNG 文件，保留透明度和视觉保真度。此转换使您无需 Photoshop 即可共享设计，生成适用于网页的资源和缩略图，并在保持 UI 组件和品牌所需质量的同时，减轻客户端浏览器对大型 PSD 文件的负担。

## 为什么在 Java 中按比例调整图像大小？

对图像进行 **without distortion** 的调整可保持原始宽高比，使图形在任何屏幕尺寸上都保持预期外观。Aspose.PSD 的比例缩放方法会自动计算缺失的维度，消除手动计算以及图像被拉伸或压扁的风险。

## 为什么这对开发者很重要

对于开发者而言，按比例调整大小和 PSD‑to‑PNG 转换可降低内存消耗并提升加载速度，确保应用程序高效处理大型图形。提前缩放图像可保持跨设备的 UI 渲染一致性，并消除构建服务器对 Photoshop 的依赖，从而简化部署并降低运营成本。

- **Reduced PSD file size** – 将 200 MB 的 PSD 缩小至 50 MB，可将内存使用量降低最高 75%，并加快后续处理速度。  
- **Consistent UI rendering** – 按比例调整大小可确保图标和图形在各设备上保持视觉平衡。  
- **No Photoshop dependency** – 您可以在服务器或 CI 流水线中执行这些操作，而无需安装 Photoshop。

## 前提条件

1. **Java Development Kit (JDK)** – 已安装 Java 8 或更高版本。  
2. **Aspose.PSD for Java** – 从官方站点下载最新的 JAR [Aspose.PSD for Java download page](https://releases.aspose.com/psd/java/)。  
3. 将示例 PSD 文件（`sample.psd`）放置在项目可引用的目录中。

## 导入包

`PsdImage` 类是 Aspose.PSD 的顶层对象，表示内存中的单个 PSD 文件。导入必要的命名空间以进行加载、缓存、调整大小和 PNG 导出。

```java
import com.aspose.psd.Image;
import com.aspose.psd.imageoptions.PngOptions;
```

## 步骤 1：加载 PSD 图像

**Direct answer:** 使用 `new PsdImage("sample.psd")` 加载源文件；然后调用 `image.cacheData()` 预加载图像数据，以防止后续操作中重复磁盘读取。

`cacheData()` 将整个 PSD 加载到内存中，提升后续处理速度。`cacheData()` 方法将整个文档读取到内存，以便对大文件进行更快的后续处理。首先，加载源 PSD 文件。如果文件较大，缓存图像数据可在执行后续操作时减少内存波动。

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

Image image = Image.load(sourceFile);

if (!image.isCached()) {
    // Image caching java – improves performance for large files
    image.cacheData();
}
```

## 步骤 2：按比例调整图像大小（java）

**Direct answer:** 调用 `image.resizeWidthProportionally(targetWidth)`（或 `resizeHeightProportionally`）即可在自动保留原始宽高比的同时缩小图像。

`resizeWidthProportionally(int targetWidth)` 会按比例缩放图像宽度，并自动计算匹配的高度以保持原始宽高比。现在决定新的尺寸。在本例中，我们将图像缩小至原始大小的 **half**，同时保持宽高比。您可以根据需要调整目标宽度或高度。

`resizeWidthProportionally` 方法根据原始比例计算匹配的高度，因此图像在 **without distortion** 的情况下被调整大小。两种方法任选其一——Aspose.PSD 会为您处理另一维度。

```java
int newWidth = image.getWidth() / 2;
image.resizeWidthProportionally(newWidth);

int newHeight = image.getHeight() / 2;
image.resizeHeightProportionally(newHeight);
```

> **Pro tip:** 使用 `resizeWidthProportionally` *or* `resizeHeightProportionally`——库会自动计算另一维度以保持图像比例。

## 步骤 3：将调整大小后的图像保存为 PNG

**Direct answer:** 创建 `PngOptions` 实例，将其分配给图像，并调用 `image.save("output.png", pngOptions)` 将调整大小的文件写入 PNG 格式。

`PngOptions` 指定 PNG 导出的设置，如压缩级别和颜色深度。最后，将调整大小的图像导出为 PNG 格式。此步骤完成 **convert PSD to PNG** 工作流。

代码运行后，您会得到一个大小为原始 PSD 一半的 PNG 文件，具有相同的视觉质量且无失真。

```java
String destName = dataDir + "SimpleResizeImageProportionally_out.png";
image.save(destName, new PngOptions());
```

代码运行后，您会得到一个大小为原始 PSD 一半的 PNG 文件，具有相同的视觉质量且无失真。

## 使用 Aspose.PSD 无失真地调整图像大小

Aspose.PSD 支持 30 多种输入和输出格式——包括 PSD、PNG、JPEG、BMP、GIF 和 TIFF——因此您可以依赖单一库完成 **java image conversion** 任务。其比例缩放算法确保输出图像保留原始宽高比，消除手动宽高计算可能导致的任何失真。

## 常见问题与解决方案

| 问题 | 原因 | 解决方案 |
|-------|-------|-----|
| **OutOfMemoryError** | 大型 PSD 未缓存 | 在调整大小之前调用 `image.cacheData()` |
| **Blank PNG output** | 文件路径不正确 | 验证 `dataDir` 并检查写入权限 |
| **Aspect ratio looks off** | 手动同时使用宽度和高度 | 使用 Aspose.PSD 提供的比例方法 |

## 减少 PSD 文件大小的技巧

- **Crop unnecessary layers** 在加载文件之前。  
- **Resize proportionally** 如上所示，提前缩小尺寸。  
- **Save as PNG with appropriate bit depth** 以避免多余数据。

## 常见问题

**Q: Aspose.PSD 是否兼容所有图像格式？**  
A: Aspose.PSD 支持 PSD、PNG、JPEG、BMP、GIF 等等。完整列表请参阅 [documentation](https://reference.aspose.com/psd/java/)。完整的 API 参考请查看指南 **此处**。

**Q: 我可以在商业项目中使用 Aspose.PSD 吗？**  
A: 可以。请在 [Aspose store](https://purchase.aspose.com/buy) 购买商业许可证。

**Q: 是否提供用于测试的临时许可证？**  
A: 当然——可请求 [temporary license request page](https://purchase.aspose.com/temporary-license/) 进行评估。

**Q: 我可以在哪里找到社区支持？**  
A: [Aspose.PSD forum](https://forum.aspose.com/c/psd/34) 是提问和分享解决方案的好地方。

**Q: 我如何访问完整的 API 参考？**  
A: 详细的 API 文档可在 [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/) 获取。

## 结论

现在，您已经了解如何使用 Aspose.PSD for Java **convert PSD to PNG**、**resize image proportionally**，以及高效地处理缓存。将这些步骤整合到自己的应用程序中，可实现快速、高质量的图像处理，而无需依赖本地 Photoshop 安装。此 **aspose psd java** 方法是任何 **java image processing tutorial** 的可靠组成部分，帮助您在保持视觉保真度的同时控制 PSD 文件大小。

---

**最后更新：** 2026-12-12  
**测试环境：** Aspose.PSD 24.12 for Java  
**作者：** Aspose



## 相关教程

- [使用 Aspose.PSD 的简单缩放 – Java 图像处理库](/psd/java/basic-image-operations/simple-resizing/)
- [Java 图像缩放 - 在 Aspose.PSD for Java 中使用 Resize Type 枚举](/psd/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/)
- [在 Aspose.PSD for Java 中使用双三次重采样器进行高质量图像缩放](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}