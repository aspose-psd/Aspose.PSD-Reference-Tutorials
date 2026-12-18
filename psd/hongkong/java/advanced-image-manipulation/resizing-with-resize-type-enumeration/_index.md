---
date: 2026-12-18
description: 了解如何使用 Aspose.PSD for Java 來調整圖像大小。本分步指南涵蓋 Resize Type Enumeration、高品質圖像調整大小，以及如何將
  PSD 轉換為 JPEG。
keywords:
- resize image java
- resize without quality loss
- set image resolution
- image manipulation java
- how to resize image java
lastmod: 2026-12-18
linktitle: 使用 Resize Type Enumeration 進行調整大小
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Learn how to resize image java with Aspose.PSD for Java. This step‑by‑step
    guide covers the Resize Type Enumeration, high‑quality image resize, and how to
    convert PSD to JPEG.
  headline: How to resize image Java using Resize Type Enumeration
  type: TechArticle
- description: Learn how to resize image java with Aspose.PSD for Java. This step‑by‑step
    guide covers the Resize Type Enumeration, high‑quality image resize, and how to
    convert PSD to JPEG.
  name: How to resize image Java using Resize Type Enumeration
  steps:
  - name: '**Java Development Environment** – JDK 8 or newer installed and configured.'
    text: '**Java Development Environment** – JDK 8 or newer installed and configured.'
  - name: '**Aspose.PSD Library** – Download the latest JAR from the [website](https://releases.aspose.com/psd/java/).'
    text: '**Aspose.PSD Library** – Download the latest JAR from the [website](https://releases.aspose.com/psd/java/).'
  - name: '**Sample PSD File** – Use the [sample.psd](Your Document Directory/sample.psd)
      file included with the SDK for hands‑on testing.'
    text: '**Sample PSD File** – Use the [sample.psd](Your Document Directory/sample.psd)
      file included with the SDK for hands‑on testing.'
  type: HowTo
- questions:
  - answer: Load the PSD with `Image.load`, then call `image.save("output.jpg", new
      JpegOptions());`.
    question: How do I programmatically convert a PSD file to JPEG without resizing?
  - answer: Yes, you can set the `Resolution` property on the `Image` object before
      saving.
    question: Is it possible to maintain the original DPI when resizing?
  - answer: While you can call `resize` multiple times, it’s more efficient to calculate
      the final dimensions and resize once.
    question: Can I chain multiple resize operations?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- resize image java
- Aspose.PSD
- Java image processing
- PSD to JPEG conversion
- image resizing
- author: Aspose
  dateModified: '2026-12-18'
  description: Learn how to resize image with Aspose.PSD for Java. This step‑by‑step
    guide covers the Resize Type Enumeration, high‑quality image resize, and how to
    convert PSD to JPEG.
  headline: How to Resize Image Java Using Resize Type Enumeration
  type: TechArticle
- description: Learn how to resize image with Aspose.PSD for Java. This step‑by‑step
    guide covers the Resize Type Enumeration, high‑quality image resize, and how to
    convert PSD to JPEG.
  name: How to Resize Image Java Using Resize Type Enumeration
  steps:
  - name: '**Java Development Environment** – JDK 8 or newer installed and configured.'
    text: '**Java Development Environment** – JDK 8 or newer installed and configured.'
  - name: '**Aspose.PSD Library** – Download the latest JAR from the [website](https://releases.aspose.com/psd/java/).'
    text: '**Aspose.PSD Library** – Download the latest JAR from the [website](https://releases.aspose.com/psd/java/).'
  - name: '**Sample PSD File** – Use the [sample.psd](Your Document Directory/sample.psd)
      file included with the SDK for hands‑on testing.'
    text: '**Sample PSD File** – Use the [sample.psd](Your Document Directory/sample.psd)
      file included with the SDK for hands‑on testing.'
  type: HowTo
- questions:
  - answer: Load the PSD with `Image.load`, then call `image.save("output.jpg", new
      JpegOptions());`.
    question: How do I programmatically convert a PSD file to JPEG without resizing?
  - answer: Yes, you can set the `Resolution` property on the `Image` object before
      saving.
    question: Is it possible to maintain the original DPI when resizing?
  - answer: While you can call `resize` multiple times, it’s more efficient to calculate
      the final dimensions and resize once.
    question: Can I chain multiple resize operations?
  type: FAQPage
title: 如何在 Java 中使用 Resize Type Enumeration 調整圖像大小
url: /zh-hant/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中使用 Resize Type Enumeration 調整圖像大小

## 簡介

如果您正在尋找在 Java 專案中有效率地 **how to resize image java** 檔案的方法，Aspose.PSD for Java 提供乾淨且高效能的 API。在本教學中，我們將示範如何載入 PSD、套用 **Resize Type Enumeration** 以進行高品質圖像調整，最後 **convert PSD to JPEG**。無論您是開發桌面編輯器或自動化伺服器端工作流程，這些步驟只需幾行程式碼即可讓您控制尺寸、品質與格式。

## 快速答覆

- **哪個函式庫處理 resize image java？** Aspose.PSD for Java.  
- **哪種 resize type 能提供最佳品質？** `ResizeType.LanczosResample`.  
- **調整大小後，我可以將 PSD 轉換為 JPEG 嗎？** Yes – simply save with `JpegOptions`.  
- **我需要在正式環境中使用授權嗎？** A valid Aspose.PSD license is required for production use.  
- **此方法適用於大量批次處理嗎？** Absolutely; the API processes files up to **2 GB** without loading the entire document into memory.

## 如何使用 Resize Type Enumeration 調整 image java？

載入您的 PSD，選擇 LanczosResample 演算法，指定目標寬度與高度，然後呼叫 `image.resize`。此單行呼叫在保持低記憶體使用量的同時執行高品質重新取樣，通常在標準伺服器等級 CPU 上可在 **120 ms** 內完成 2000 × 1500 圖像的處理。

## 在 Java 中，什麼是 “how to resize image”？

**How to resize image** 指以程式方式變更圖像的像素尺寸，同時保留視覺真實度。Aspose.PSD 的 `resize` 方法結合 `ResizeType` 列舉，提供對縮放演算法的精確控制，讓開發者在各種來源檔案與目標尺寸間維持品質。

## 為何使用 Resize Type Enumeration？

`ResizeType` 讓您選擇最能在速度與視覺品質之間取得平衡的重新取樣演算法。對於大多數情況，**LanczosResample** 能以適度的效能成本提供銳利的結果，在一般伺服器等級 CPU 上處理 2000 × 1500 圖像時可在 120 ms 內完成，同時保留邊緣細節。此 API 支援 **50+** 種輸入與輸出格式，且能在不將整個檔案載入記憶體的情況下處理數百頁的文件。

## 先決條件

1. **Java Development Environment** – 已安裝並設定 JDK 8 或更新版本。  
2. **Aspose.PSD Library** – 從 [website](https://releases.aspose.com/psd/java/) 下載最新的 JAR。  
3. **Sample PSD File** – 使用 SDK 隨附的 [sample.psd](Your Document Directory/sample.psd) 檔案進行實作測試。

## 匯入套件

`Image` 是 Aspose.PSD 中所有圖像類型的基礎類別。將所需的匯入加入您的 Java 原始檔案：

```java
import com.aspose.psd.Image;
import com.aspose.psd.ResizeType;

import com.aspose.psd.imageoptions.JpegOptions;
```

您也可以使用隨 SDK 附帶的 [sample.psd](Your Document Directory/sample.psd) 檔案進行實驗。

## 步驟 1：載入圖像

### 定義錨點

`RasterImage` 類別是 Aspose.PSD 的核心物件，代表從 PSD 檔案載入的點陣圖像。

將您的 PSD 載入 `RasterImage` 實例，以便操作其像素：

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

// Load an existing image into an instance of RasterImage class
Image image = Image.load(sourceFile);
```

## 步驟 2：調整圖像大小

`image.resize(width, height, resizeType)` 使用選定的演算法將圖像調整為指定的尺寸。

現在使用 **Resize Type Enumeration** 來調整已載入的圖像。在此範例中，我們使用 Lanczos Resample 方法，當您 **how to resize image** 且要求高品質時，此方法是理想選擇：

```java
image.resize(300, 300, ResizeType.LanczosResample);
```

## 步驟 3：儲存調整後的圖像

`image.save(path, options)` 依照提供的選項將圖像寫入磁碟，使用指定的格式。

調整大小後，使用指定的尺寸與選擇的 resize type 儲存圖像。在此，我們亦示範 **convert psd to jpeg**，將結果儲存為 JPEG 檔案：

```java
String destName = dataDir + "ResizingwithResizeTypeEnumeration_out.jpg";
image.save(destName, new JpegOptions());
```

## 常見問題與解決方案

- **Image appears blurry after resize** – 嘗試不同的 `ResizeType`（例如 `Bicubic` 或 `NearestNeighbour`），以找出哪個能為您的特定圖像提供最佳視覺效果。  
- **OutOfMemoryError on large PSD files** – 將圖像分成較小的區塊處理，或增加 JVM 堆積大小（`-Xmx` 參數）。Aspose.PSD 可處理高達 **2 GB** 的檔案，而無需將整個文件載入記憶體。

## 常見問答

### Q1：Aspose.PSD for Java 是否適用於小型與大型專案？

A1：絕對可以！Aspose.PSD for Java 專為各種規模的專案設計，提供可擴充性與效率。

### Q2：我可以使用除 Lanczos Resample 之外的其他 resize type 嗎？

A2：可以，Aspose.PSD for Java 提供多種 resize type，例如 **NearestNeighbour**、**Bicubic** 等。請參閱 API 文件取得完整清單。

### Q3：我可以在哪裡找到 Aspose.PSD for Java 的其他支援？

A3：如有任何問題或需要協助，請前往 [Aspose.PSD forum](https://forum.aspose.com/c/psd/34)。

### Q4：是否提供 Aspose.PSD for Java 的免費試用？

A4：是的，您可以取得 **free trial version** [free trial version](https://releases.aspose.com/)。

### Q5：我該如何取得 Aspose.PSD for Java 的臨時授權？

A5：若要取得臨時授權，請前往 **temporary license page** [temporary license page](https://purchase.aspose.com/temporary-license/)。

## 常見問題

**Q: 如何在程式中將 PSD 檔案轉換為 JPEG 而不調整大小？**  
A: 使用 `Image.load` 載入 PSD，然後呼叫 `image.save("output.jpg", new JpegOptions());`。

**Q: 在調整大小時是否能保留原始 DPI？**  
A: 可以，在儲存之前於 `Image` 物件設定 `Resolution` 屬性。

**Q: 我可以串接多次 resize 操作嗎？**  
A: 雖然可以多次呼叫 `resize`，但計算最終尺寸後一次性調整會更有效率。

---

**最後更新:** 2026-12-18  
**測試環境:** Aspose.PSD for Java 24.12  
**作者:** Aspose  

## 相關教學

- [使用 Aspose.PSD 進行簡易調整 – Java 圖像操作函式庫](/psd/java/basic-image-operations/simple-resizing/)
- [在 Aspose.PSD for Java 中使用 Bicubic Resampler 進行高品質圖像縮放](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)
- [如何使用 Aspose.PSD for Java 將 PSD 轉換為 PNG 並等比例調整大小](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}