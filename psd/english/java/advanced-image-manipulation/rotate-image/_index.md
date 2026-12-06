---
date: 2026-12-06
description: Learn how to flip image and convert PSD to JPEG using Aspose.PSD for
  Java. This step‑by‑step guide also shows how to rotate PSD layers without Photoshop.
images:
- /java/advanced-image-manipulation/rotate-image/og-image.png
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Rotate Image 270 Degrees
og_description: Learn how to flip image and convert PSD to JPEG using Aspose.PSD for
  Java. This guide also shows how to rotate PSD layers without Photoshop.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: How to flip image and convert PSD to JPEG using Aspose.PSD
schemas:
- author: Aspose
  dateModified: '2026-12-06'
  description: Learn how to flip image and convert PSD to JPEG using Aspose.PSD for
    Java. This step‑by‑step guide also shows how to rotate PSD layers without Photoshop.
  headline: How to flip image and convert PSD to JPEG using Aspose.PSD
  type: TechArticle
- description: Learn how to flip image and convert PSD to JPEG using Aspose.PSD for
    Java. This step‑by‑step guide also shows how to rotate PSD layers without Photoshop.
  name: How to flip image and convert PSD to JPEG using Aspose.PSD
  steps:
  - name: Load the PSD file
    text: '`Image` is Aspose.PSD''s core class that represents a single PSD document
      in memory. Instantiating it reads only the header information, keeping memory
      usage low.'
  - name: Rotate the image 270 degrees
    text: '`rotateFlip` performs the specified rotation and optional flip on the image.
      `RotateFlipType.Rotate270FlipNone` rotates the canvas 270 degrees clockwise
      while leaving the image orientation unchanged. > **Pro tip:** If you also need
      to flip the image horizontally or vertically, choose a different `Ro'
  - name: Convert PSD to JPEG and save
    text: '`JpegOptions` defines JPEG‑specific parameters such as compression quality.
      The `save` method writes the transformed image to disk in the desired format.
      The file `RotatedImage_out.jpg` now contains the original PSD content rotated
      270 degrees and saved as a JPEG.'
  type: HowTo
- questions:
  - answer: Yes, Aspose.PSD supports PSD, JPEG, PNG, BMP, GIF, TIFF, and many other
      raster formats.
    question: Is Aspose.PSD compatible with different image formats?
  - answer: Absolutely! While `RotateFlipType` provides common angles, you can chain
      multiple calls or use transformation matrices for arbitrary angles.
    question: Can I apply custom rotations, not just predefined flips?
  - answer: Replace `JpegOptions` with `PngOptions` (or the appropriate options class)
      in the `save` method.
    question: How do I convert the rotated PSD to another format, such as PNG?
  - answer: For community help, visit the [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34).
      You can also browse discussions on the Aspose.PSD Forum for more examples.
    question: Where can I find additional support or assistance?
  - answer: Yes, you can explore Aspose.PSD with a [free trial](https://releases.aspose.com/).
    question: Is there a free trial available?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- image rotation Java
- Aspose.PSD
- PSD to JPEG conversion
- flip image tutorial
title: How to flip image and convert PSD to JPEG using Aspose.PSD
url: /java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to flip image and convert PSD to JPEG using Aspose.PSD

## Introduction

In this **Java image‑processing tutorial**, you’ll learn how to **flip image** while converting a PSD file to JPEG and rotating the canvas 270 degrees. Whether you’re building a batch‑processing pipeline, a web‑based editor, or a desktop utility, the library lets you manipulate PSD layers without Photoshop. You’ll also see how to **rotate PSD layers** and perform a **flip image Java** operation in a single call.

## Quick Answers
- **What library handles the rotation?** Aspose.PSD for Java  
- **Which rotation angle does the example use?** 270 degrees  
- **Can I also flip the image?** Yes – use `RotateFlipType` options like `Rotate90FlipX`  
- **How do I save the result?** In the example we save as JPEG using `JpegOptions`  
- **Do I need a license for production?** A valid Aspose.PSD license is required for commercial use  
- **Free trial:** [free trial](https://releases.aspose.com/)  

## What is “rotate image 270 degrees”?

Rotating an image 270 degrees means turning the picture three‑quarters of a full circle clockwise (or 90 degrees counter‑clockwise). This orientation often restores the original portrait layout after prior transformations, and it is commonly used when images were captured in landscape mode but need to be displayed in portrait. The result is a correctly oriented visual without loss of quality.

## Why use Aspose.PSD for this task?

Aspose.PSD supports **50+ input and output formats**—including PSD, JPEG, PNG, BMP, GIF, and TIFF—and can process files up to **2 GB** without loading the entire document into memory. The API works on any Java runtime (JDK 8+), requires no native Photoshop installation, and provides a single `rotateFlip` call that handles both rotation and flipping in one step.

## Prerequisites

Before you start, make sure you have:

- **Aspose.PSD for Java** library installed. You can download it and view the **full API reference** [full API reference](https://reference.aspose.com/psd/java/).  
- A Java development environment (JDK 8 or higher).  
- A sample PSD file that you want to rotate. Update the `sourceFile` variable in the code with the correct path to your file.  

## Import packages

The `Image`, `RotateFlipType`, and `JpegOptions` classes are required for loading, transforming, and saving the file.  

`Image` is the core class representing a PSD document in memory.  
`RotateFlipType` enumerates the supported rotation and flip operations.  
`JpegOptions` configures JPEG output settings such as quality.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## How to convert PSD to JPEG after rotating?

Load the source PSD, apply a 270‑degree rotation, and immediately save it as a JPEG. This three‑step flow runs in under a second for typical 10‑MP images on a modern CPU, making it ideal for high‑throughput batch jobs. By processing only the necessary image data, memory consumption stays low, and the resulting JPEG retains visual fidelity while reducing file size.

### Step 1: Load the PSD file

`Image` is Aspose.PSD's core class that represents a single PSD document in memory. Instantiating it reads only the header information, keeping memory usage low.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Step 2: Rotate the image 270 degrees

`rotateFlip` performs the specified rotation and optional flip on the image. `RotateFlipType.Rotate270FlipNone` rotates the canvas 270 degrees clockwise while leaving the image orientation unchanged.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Pro tip:** If you also need to flip the image horizontally or vertically, choose a different `RotateFlipType` such as `Rotate90FlipX` or `Rotate180FlipY`.

### Step 3: Convert PSD to JPEG and save

`JpegOptions` defines JPEG‑specific parameters such as compression quality. The `save` method writes the transformed image to disk in the desired format.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

The file `RotatedImage_out.jpg` now contains the original PSD content rotated 270 degrees and saved as a JPEG.

## Why this matters for developers

Being able to **flip image** and **rotate PSD layers** programmatically eliminates the need for costly desktop software licenses and enables fully automated pipelines. Aspose.PSD processes multi‑hundred‑page documents in under 2 seconds on a typical server, and its memory‑efficient design means you can run thousands of conversions in parallel without hitting GC pressure.

## Common issues and solutions

| Issue | Solution |
|-------|----------|
| **Image appears upside‑down** | Verify you used `Rotate270FlipNone`. For a 90‑degree clockwise rotation use `Rotate90FlipNone`. |
| **Output file is corrupted** | Ensure the destination folder exists and you have write permissions. |
| **License exception** | Install a temporary or permanent Aspose.PSD license before loading the image in production. |

## Frequently asked questions

**Q: Is Aspose.PSD compatible with different image formats?**  
A: Yes, Aspose.PSD supports PSD, JPEG, PNG, BMP, GIF, TIFF, and many other raster formats.

**Q: Can I apply custom rotations, not just predefined flips?**  
A: Absolutely! While `RotateFlipType` provides common angles, you can chain multiple calls or use transformation matrices for arbitrary angles.

**Q: How do I convert the rotated PSD to another format, such as PNG?**  
A: Replace `JpegOptions` with `PngOptions` (or the appropriate options class) in the `save` method.

**Q: Where can I find additional support or assistance?**  
A: For community help, visit the [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34). You can also browse discussions on the Aspose.PSD Forum for more examples.

**Q: Is there a free trial available?**  
A: Yes, you can explore Aspose.PSD with a [free trial](https://releases.aspose.com/).

**Q: How do I obtain a temporary license?**  
A: If you need a temporary license, you can obtain one via the **temporary license** page: [temporary license](https://purchase.aspose.com/temporary-license/).

---

**Last Updated:** 2026-12-06  
**Tested With:** Aspose.PSD for Java 24.12  
**Author:** Aspose  



## Related tutorials

- [Convert PSD to Raster Image Formats with Aspose.PSD for Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Convert PSD to PNG and Rotate Layers in PSD Files using Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [How to Rotate Image in Java with Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}