---
date: 2026-12-06
description: 了解如何使用 Aspose.PSD for Java 将 PSD 保存为 PNG、替换缺失字体并导出图像——快速处理缺失字体的 PSD 文件。
keywords:
- replace missing fonts
- save psd png
- convert psd jpeg
- save psd tiff
- export psd bmp
- author: Aspose
  dateModified: '2026-12-06'
  description: Learn how to save PSD as PNG, replace missing fonts, and export images
    using Aspose.PSD for Java – handle missing fonts PSD files quickly.
  headline: How to Save PSD as PNG and Replace Missing Fonts in Java with Aspose
  type: TechArticle
- questions:
  - answer: Yes. While the primary use‑case is PSD, Aspose.PSD also supports PNG,
      JPEG, BMP, and TIFF, allowing font replacement wherever text layers exist.
    question: Can I replace fonts in other image formats besides PSD?
  - answer: No. You can set any TrueType font you prefer, or omit the setting to let
      Aspose use its internal default.
    question: Is the default replacement font mandatory?
  - answer: A commercial license is required for production deployments. See the [purchase
      page](https://purchase.aspose.com/buy) for details.
    question: Are there licensing requirements for using Aspose.PSD?
  - answer: Absolutely. Aspose offers free temporary licenses for evaluation – visit
      the [temporary license page](https://purchase.aspose.com/temporary-license/).
    question: Can I obtain a temporary license for testing?
  - answer: 'The community forum is a great place to ask questions: [Aspose.PSD forum](https://forum.aspose.com/c/psd/34).'
    question: Where can I find additional support or discuss Aspose.PSD‑related issues?
  type: FAQPage
lastmod: 2026-12-06
linktitle: 替换字体
og_description: 使用 Aspose 在 Java 中替换缺失字体并将 PSD 保存为 PNG。自动处理缺失字体的同时，快速导出为 JPEG、TIFF、BMP
  等格式。
og_image_alt: 'Developer guide: Replace missing fonts and save PSD as PNG in Java
  with Aspose'
og_title: 在 Java 中替换缺失字体并将 PSD 保存为 PNG – Aspose
schemas:
- author: Aspose
  dateModified: '2026-12-06'
  description: Learn how to save PSD as PNG, replace missing fonts, and export images
    using Aspose.PSD for Java – handle missing fonts PSD files quickly.
  headline: Replace missing fonts and save PSD as PNG in Java
  type: TechArticle
- questions:
  - answer: Yes. While the primary use‑case is PSD, Aspose.PSD also supports PNG,
      JPEG, BMP, and TIFF, allowing font replacement wherever text layers exist.
    question: Can I replace fonts in other image formats besides PSD?
  - answer: No. You can set any TrueType font you prefer, or omit the setting to let
      Aspose use its internal default.
    question: Is the default replacement font mandatory?
  - answer: A commercial license is required for production deployments. See the [purchase
      page](https://purchase.aspose.com/buy) for details.
    question: Are there licensing requirements for using Aspose.PSD?
  - answer: Absolutely. Aspose offers free temporary licenses for evaluation – visit
      the [temporary license page](https://purchase.aspose.com/temporary-license/).
    question: Can I obtain a temporary license for testing?
  - answer: 'The community forum is a great place to ask questions: [Aspose.PSD forum](https://forum.aspose.com/c/psd/34).'
    question: Where can I find additional support or discuss Aspose.PSD‑related issues?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- replace missing fonts
- save psd png
- Aspose.PSD
- Java image processing
- PSD font substitution
title: 在 Java 中替换缺失字体并将 PSD 保存为 PNG
url: /zh/java/advanced-image-manipulation/replace-fonts/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 将 PSD 保存为 PNG – 在 Java 中替换缺失字体

## 介绍

如果您需要在 Photoshop（PSD）文件中替换缺失或不需要的字体的同时 **save PSD as PNG**，Aspose PSD 字体替换可以轻松实现。在 Java 应用程序中，您可以加载 PSD，告诉 Aspose 使用哪个回退字体，然后以任意格式导出已修正的图像。本教程将带您完整了解工作流——从项目设置到导出更新后的 PNG——让您能够可靠地 **handle missing fonts PSD**，且无需打开 Photoshop。

## 快速答案
- **哪个库处理字体替换？** Aspose.PSD for Java  
- **实现需要多长时间？** About 5‑10 minutes for a basic scenario  
- **默认回退字体是哪种？** You can set any TrueType font, e.g., “Arial”  
- **我可以保存为 PNG 之外的格式吗？** Yes – PSD, JPEG, BMP, and more are supported  
- **生产环境是否需要许可证？** A valid Aspose.PSD license is required for non‑trial use  

## 什么是 Aspose PSD 字体替换？

Aspose PSD 字体替换是指定一个替代字体的过程，当库在 PSD 文件中遇到缺失或不受支持的字体时会使用该字体。这确保文本图层能够正确渲染，无需在 Photoshop 中手动编辑，并让您能够自动 **handle missing fonts PSD** 文件。

## 为什么使用 Aspose.PSD for Java？

Aspose.PSD for Java 提供了一个强大且高性能的引擎，可直接从 Java 代码读取、编辑和转换 Photoshop 文件，从而无需 Photoshop 本身。它支持多种图层类型、效果和大文件尺寸，同时提供简洁的 API 来完成字体替换、图像转换和元数据处理等任务。

- **完整的 PSD 处理功能** – Aspose.PSD 支持 **30+ 图层类型**、**20+ 效果**，并且能够在不将整个文档加载到内存的情况下处理高达 **2 GB** 的文件。  
- **跨平台** – 可在任何支持 Java 8+ 的操作系统上运行。  
- **无外部依赖** – 库内部处理字体替换，因此您无需随应用程序额外提供字体。  

## 如何使用 Aspose.PSD 替换 PSD 中缺失的字体

要替换缺失的字体，首先使用在加载选项中定义的回退字体加载 PSD，然后渲染或保存图像。库会自动用您指定的字体替代缺失的字形，确保视觉输出符合预期，无需手动编辑。

## 先决条件

- **Java Development Kit (JDK)** – 已安装 8 或更高版本。  
- **Aspose.PSD for Java** – 从 [release page](https://releases.aspose.com/psd/java/) 下载最新的 JAR。  
- **IDE** – IntelliJ IDEA、Eclipse 或您喜欢的任何编辑器。  

## 导入包

`PsdImage` 是封装 Photoshop 文件于内存中的核心类。`PsdLoadOptions` 类控制文件的读取方式，包括回退字体，而 `SaveOptions`（或特定格式的子类）定义图像的写入方式。

## 步骤 1：设置文档目录

指定包含源 PSD 文件的文件夹。将占位符替换为您机器上的实际路径。

`File` 对象仅指向您想要处理的 PSD；此处无需额外配置。  

```java
import com.aspose.psd.Image;

import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.imageloadoptions.PsdLoadOptions;
import com.aspose.psd.imageoptions.PngOptions;
```

## 步骤 2：使用替代字体加载图像

创建 `PsdLoadOptions` 实例，设置默认替代字体（例如 **Arial**），并加载 PSD。Aspose 会在遇到缺失字体时自动应用回退字体。

`PsdLoadOptions` 允许您定义加载行为，包括在导入阶段替代任何缺失字形的回退字体。  

```java
String dataDir = "Your Document Directory";
```

## 步骤 3：将替换后的图像保存为 PNG

完成字体替换后，您可以将图像导出为任何受支持的格式。这里我们将其保存为 PNG，但您也可以选择 JPEG、BMP，甚至写回 PSD。

`PsdImage` 的 `save` 方法接受一个 `SaveOptions` 对象；使用 `PngOptions` 可确保输出为适合网页或后续处理的无损 PNG。  

```java
PsdLoadOptions psdLoadOptions = new PsdLoadOptions(); 
psdLoadOptions.setDefaultReplacementFont("Arial");

PsdImage psdImage = (PsdImage)Image.load(dataDir + "Cloud_AzPlat_Banner3A_SB_EN_US_160x600_chinese_font.psd", psdLoadOptions);
```

## 替换字体后，如何将 PSD 保存为 PNG？

使用回退字体加载 PSD，然后调用 `psdImage.save("output.png", new PngOptions())`。此单行保存操作会生成完整渲染的 PNG，反映已替换的字体，让您可以在任何地方嵌入图像而无需担心缺失字体。请确保在保存前已应用替代字体，并可通过 `PngOptions` 对象可选地调整 PNG 压缩设置以获得最佳文件大小。

## 如何在 Java 中将 PSD 转换为 JPEG？

在调用 `save` 时使用 `JpegOptions` 替代 `PngOptions`。该转换在保持原始 PSD 视觉保真度的同时，应用您在加载时定义的回退字体。此方法适用于任何 PSD，无论图层复杂度如何，并生成适合电子邮件或网页传输的紧凑 JPEG。

## 如何在 Java 中将 PSD 保存为 TIFF？

实例化 `TiffOptions` 并将其传递给 `save` 方法。TIFF 输出保持无损质量并支持多页文档，适合归档用途。回退字体在加载步骤中已应用，因此生成的 TIFF 反映了已校正的排版。

## 如何在 Java 中将 PSD 导出为 BMP？

创建 `BmpOptions` 对象并调用 `psdImage.save("output.bmp", new BmpOptions())`。BMP 文件是未压缩的光栅图像，当您需要像素级精确数据用于图形流水线的后续处理时非常有用。您之前配置的字体替换确保导出的 BMP 中文本正确显示。

## 常见问题及解决方案

| 问题 | 原因 | 解决方案 |
|-------|-------|-----|
| 替换后文本出现乱码 | 回退字体不包含所需的字形 | 选择支持所需 Unicode 范围的字体（例如 “Arial Unicode MS”。） |
| `OutOfMemoryError` 在大型 PSD 上 | 在堆内存不足的情况下加载超高分辨率文件 | 增加 JVM 堆大小（`-Xmx2g`）或在可用时以流模式加载图像。 |
| 许可证异常 | 在生产环境使用试用版 | 在加载图像前应用有效的永久或临时许可证。 |

## 常见问题

**问：我可以在除 PSD 之外的其他图像格式中替换字体吗？**  
**答：** 可以。虽然主要用例是 PSD，但 Aspose.PSD 也支持 PNG、JPEG、BMP 和 TIFF，允许在任何存在文本图层的图像中进行字体替换。

**问：默认替代字体是必须的吗？**  
**答：** 否。您可以设置任何您喜欢的 TrueType 字体，或省略此设置，让 Aspose 使用其内部默认字体。

**问：使用 Aspose.PSD 是否有许可要求？**  
**答：** 生产部署需要商业许可证。详情请参阅 [purchase page](https://purchase.aspose.com/buy)。

**问：我可以获取临时许可证用于测试吗？**  
**答：** 当然可以。Aspose 提供免费临时许可证供评估——请访问 [temporary license page](https://purchase.aspose.com/temporary-license/)。

**问：在哪里可以获得更多支持或讨论 Aspose.PSD 相关问题？**  
**答：** 社区论坛是提问的好地方：[Aspose.PSD forum](https://forum.aspose.com/c/psd/34)。

## 结论

您现在已经看到在 Java 中完整的 **save psd as png** 工作流——从导入正确的类、配置回退字体、加载 PSD，到导出已校正的 PNG。将此模式整合到您的图像处理流水线中，以确保所有 PSD 资源的排版一致，并自动 **handle missing fonts PSD**。

---

**最后更新：** 2026-12-06  
**已测试于：** Aspose.PSD for Java 24.12 (latest at time of writing)  
**作者：** Aspose

## 相关教程

- [在 Aspose.PSD for Java 中替换缺失字体的设置](/psd/java/advanced-techniques/settings-replacing-missing-fonts/)
- [在 Aspose.PSD for Java 中将 PSD 保存为 PNG 并应用渲染投影](/psd/java/advanced-image-manipulation/rendering-drop-shadow/)
- [如何使用 Aspose.PSD for Java 将 PSD 转换为 PNG 并等比例调整大小](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

```java
PngOptions pngOptions = new PngOptions();
psdImage.save(dataDir + "replaced_font.png", pngOptions);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}