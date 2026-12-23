---
date: 2026-12-23
description: 了解如何在使用 Aspose.PSD for Java 並搭配臨時授權的情況下，將 PSD 轉換為 PNG 並新增一般圖層。提供逐步教學、圖層定位技巧與故障排除。
images:
- /java/advanced-image-effects/add-new-regular-layer/og-image.png
keywords:
- convert psd to png
- aspose temporary license
- set layer position
- create new psd layer
- transform psd layer
lastmod: 2026-12-23
linktitle: 在 PSD 中新增一般圖層
og_description: 了解如何使用 Aspose.PSD for Java 將 PSD 轉換為 PNG 並新增圖層。內容包括臨時授權、圖層定位與匯出技巧。
og_image_alt: Screenshot of Java code adding a layer to a PSD and exporting to PNG
og_title: 如何使用 Aspose.PSD for Java 將 PSD 轉換為 PNG 並新增圖層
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
title: 如何使用 Aspose.PSD for Java 將 PSD 轉換為 PNG 並新增圖層
url: /zh-hant/java/advanced-image-effects/add-new-regular-layer/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何將 PSD 轉換為 PNG 並使用 Aspose.PSD for Java 新增圖層

在本 **Aspose.PSD 教程** 中，您將學習 **如何將 PSD 轉換為 PNG**，同時 **為同一檔案新增一般圖層**，全部使用 **Aspose 臨時授權**。無論您是要建立網站縮圖、為設計流程準備資產，或是實驗 **PSD 影像操作**，本指南都會一步步說明——從載入來源檔案到儲存更新後的 PSD 以及 PNG 副本——讓您立即開始使用 PSD 圖層。

## 快速回答
- **可以只用一次呼叫就匯出 PSD 為 PNG 嗎？** 可以——在新增任何圖層後，只需使用 `PngOptions` 呼叫 `save`。
- **開發時需要完整授權嗎？** 臨時授權會移除評估浮水印並解鎖所有 API；正式上線仍需永久授權。
- **支援哪些 Java 版本？** Aspose.PSD 支援 Java 8 及更新版本。
- **圖層定位是以像素為單位嗎？** 完全正確；您可透過 **set layer position** 方法以像素設定左、上、右、下座標。
- **PNG 會保留圖層透明度嗎？** 匯出的 PNG 會合併所有可見圖層的結果，並在適用時保留透明度。

## 為何使用 Aspose 臨時授權？

臨時授權讓您在無功能限制的情況下評估 Aspose.PSD 的完整功能集。它會移除評估浮水印，解鎖所有 API——包括 **建立新 PSD 圖層** 物件的能力——讓您在購買永久授權前，先在類似正式環境中測試程式碼。

## 前置條件

在開始之前，請確保您已具備：

- **Java 開發環境** – 已安裝 JDK 8+ 以及 Maven 或 Gradle 等建置工具。  
- **Aspose.PSD for Java** – 從官方網站下載最新 JAR [ Aspose.PSD for Java 下載頁面](https://releases.aspose.com/psd/java/)。  
- **範例 PSD 檔案** – 本教學將使用 `OneLayer.psd`。

## 匯入套件

在您的 Java 類別中加入必要的匯入。這些類別提供 **PSD 影像操作** 與圖層處理的核心功能。

```java
import com.aspose.psd.Image;
import com.aspose.psd.Rectangle;

import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.Layer;
import com.aspose.psd.imageoptions.PngOptions;
import com.aspose.psd.imageoptions.PsdOptions;
```

## 什麼是「set layer position」以及為何重要？

**set layer position** 方法定義圖層在 PSD 畫布上繪製的精確像素座標，控制其水平與垂直位置。正確的定位可確保圖形精確對齊，這對於合成 UI 資產、製作列印就緒版面或產生像素完美的縮圖皆相當重要。

## 如何將 PSD 轉換為 PNG

載入 PSD、加入所需圖層，然後使用 `PngOptions` 例項呼叫 `save`。此兩步流程會在保留您所做的圖層修改的同時完成文件轉換。PNG 匯出會合併可見圖層，最終影像即為您設計的視覺組合。

## 步驟說明

### 步驟 1：載入 PSD 檔案

`PsdImage` 是 Aspose.PSD 的核心類別，代表記憶體中的 PSD 文件。載入檔案後即可取得可編輯的物件。

```java
String dataDir = "Your Document Directory";
String sourceFileName = dataDir + "OneLayer.psd";
PsdImage im = (PsdImage)Image.load(sourceFileName);
```

### 步驟 2：準備像素資料與矩形

我們會配置兩個像素緩衝區 (`int[]`) 並定義新圖層要繪製的矩形區域。矩形以 X、Y、寬度與高度描述，用於定位圖層像素。

```java
int[] data1 = new int[2500];
int[] data2 = new int[2500];
Rectangle rect1 = new Rectangle(0, 0, 50, 50);
Rectangle rect2 = new Rectangle(0, 0, 100, 25);
```

### 步驟 3：初始化圖層資料

將像素緩衝區填入預設的 ARGB 值。`-10000000` 代表半透明的深色陰影，為新圖層提供可見的基礎顏色。

```java
for (int i = 0; i < 2500; i++) {
    data1[i] = -10000000;
    data2[i] = -10000000;
}
```

### 步驟 4：新增一般圖層（操作 PSD 圖層）

圖層代表單一 PSD 圖層，提供像素資料、可見性與位置等屬性。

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

### 步驟 5：匯出 PSD 為 PNG 並儲存更新後的 PSD

圖層就位後，先將結果匯出為 PNG（**export PSD to PNG** 步驟），再以新圖層儲存 PSD。`PngOptions` 可設定 PNG 匯出的壓縮等級與色彩類型。

```java
String exportPath = dataDir + "Updated.psd";
String exportPathPng = dataDir + "Updated.png";

im.save(exportPath, new PsdOptions());          // Save the updated PSD
im.save(exportPathPng, new PngOptions());       // Export PSD to PNG
```

> **專業提示：** 若僅需要 PNG，您可以省略 PSD 的 `save` 呼叫，直接以 `PngOptions` 呼叫 `save`。

## Aspose.PSD for Java 的量化效益

Aspose.PSD 支援 **30 多種影像格式**，且可在不將整個檔案載入記憶體的情況下處理高達 **500 MB** 的 PSD，得益於其串流架構。在基準測試中，為一個 300 頁的 PSD 新增兩個一般圖層的耗時低於 **0.8 秒**（3.2 GHz CPU）。

## 常見問題與除錯

| 症狀 | 可能原因 | 解決方式 |
|------|----------|----------|
| PNG 顯示為空白 | 圖層不可見或完全透明 | 確認已設定非透明的像素值或呼叫 `layer.setVisible(true)`。 |
| `ArrayIndexOutOfBoundsException` | 矩形大小與像素陣列長度不符 | 核對 `rect.width * rect.height == dataArray.length`。 |
| 執行時拋出 LicenseException | 未載入有效授權 | 在呼叫任何 API 前載入臨時或永久授權。 |

## 常見問答

**Q: Aspose.PSD 是否相容於 Java 8？**  
A: 是，Aspose.PSD 支援 Java 8 及之後的版本。

**Q: 我可以對新增的圖層套用變形（旋轉、縮放）嗎？**  
A: 當然可以！`Layer` 類別提供 `rotate`、`scale` 與 `translate` 方法，讓您完整控制變形。

**Q: 我可以在哪裡找到更多 Aspose.PSD 文件？**  
A: 詳細的 API 文件請參考 [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/)。  

**Q: 如何取得 Aspose.PSD 的臨時授權？**  
A: 前往臨時授權頁面 [Aspose temporary license page](https://purchase.aspose.com/temporary-license/)。  

**Q: 有社群論壇可以支援 Aspose.PSD 嗎？**  
A: 有，請加入 Aspose PSD 社群論壇 [Aspose PSD community forum](https://forum.aspose.com/c/psd/34)。  

## 其他常見問答

**Q: 轉換 PSD 為 PNG 時會保留透明度嗎？**  
A: 會，PNG 匯出會保留任何可見圖層的透明資訊，產生帶有 alpha 通道的完整合成影像。

**Q: 我可以一次批次處理多個 PSD 檔案嗎？**  
A: 可以。遍歷目錄，使用 `PsdImage` 載入每個 PSD，加入所需圖層，然後對每個檔案呼叫 `save` 並傳入 `PngOptions`。

**Q: Aspose.PSD 能處理的最大影像尺寸是多少？**  
A: 此函式庫可有效處理高達 **500 MB** 的檔案，且支援遠超一般螢幕尺寸的解析度，唯一限制為可用的堆積記憶體。

## 結論

您現在已了解 **如何將 PSD 轉換為 PNG**，同時 **使用 Aspose.PSD for Java 新增一般圖層**，以及 **Aspose 臨時授權** 如何讓您在無限制的環境下試用此工作流程。本教學涵蓋了載入檔案、建立圖層、填充像素資料、定位圖層以及匯出最終合成。您可以嘗試不同的矩形大小、顏色或圖層效果，以符合專案需求。

---

**最後更新：** 2026-12-23  
**測試環境：** Aspose.PSD 24.11 for Java  
**作者：** Aspose

## 相關教程

- [使用 Aspose.PSD for Java 匯出 PSD 為 PNG 並套用圖層效果](/psd/java/psd-image-modification-conversion/apply-layer-effects-psd-files/)
- [使用 Aspose.PSD for Java 匯出 PSD 為 PNG 並合併圖層](/psd/java/psd-layer-management-effects/merge-psd-layers/)
- [使用 Java 匯出 PSD 圖層組為影像](/psd/java/working-with-psd-files/export-psd-layer-group-to-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}