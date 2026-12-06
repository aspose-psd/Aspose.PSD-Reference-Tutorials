---
date: 2026-12-06
description: 了解如何使用 Aspose.PSD for Java 翻轉圖像並將 PSD 轉換為 JPEG。本分步指南亦示範如何在不使用 Photoshop
  的情況下旋轉 PSD 圖層。
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: 旋轉圖像 270 度
og_description: 了解如何使用 Aspose.PSD for Java 翻轉圖像並將 PSD 轉換為 JPEG。本分步指南亦示範如何在不使用 Photoshop
  的情況下旋轉 PSD 圖層。
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: 使用 Aspose.PSD 翻轉圖像並將 PSD 轉換為 JPEG 的方法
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
title: 使用 Aspose.PSD 翻轉圖像並將 PSD 轉換為 JPEG 的方法
url: /zh-hant/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何翻轉圖像並使用 Aspose.PSD 將 PSD 轉換為 JPEG

## 介紹

在本 **Java 圖像處理教學** 中，您將學習如何在將 PSD 檔案轉換為 JPEG 並將畫布旋轉 270 度的同時 **翻轉圖像**。無論您是構建批次處理管線、網頁編輯器，或是桌面工具，這個函式庫都能讓您在不使用 Photoshop 的情況下操作 PSD 圖層。您還會看到如何 **旋轉 PSD 圖層** 並在一次呼叫中執行 **flip image Java** 操作。

## 快速解答
- **什麼函式庫負責旋轉？** Aspose.PSD for Java  
- **範例使用的旋轉角度為何？** 270 degrees  
- **我也可以翻轉圖像嗎？** Yes – use `RotateFlipType` options like `Rotate90FlipX`  
- **如何儲存結果？** In the example we save as JPEG using `JpegOptions`  
- **生產環境需要授權嗎？** A valid Aspose.PSD license is required for commercial use  
- **免費試用：** [免費試用](https://releases.aspose.com/)  

## 什麼是「旋轉圖像 270 度」？

將圖像旋轉 270 度表示將圖片順時針旋轉完整圓的四分之三（或逆時針旋轉 90 度）。此方向常用於在先前的變換後恢復原始的直式版面，亦常見於相片原本以橫向模式拍攝，但需要以直式顯示的情況。最終可得到正確方向且不失真的視覺效果。

## 為何在此任務使用 Aspose.PSD？

Aspose.PSD 支援 **50 多種輸入與輸出格式**——包括 PSD、JPEG、PNG、BMP、GIF 與 TIFF，且可在不將整個文件載入記憶體的情況下處理高達 **2 GB** 的檔案。此 API 可於任何 Java 執行環境 (JDK 8+) 上運作，無需安裝原生 Photoshop，並提供單一 `rotateFlip` 呼叫即可同時完成旋轉與翻轉。

## 前置條件

在開始之前，請確保您已具備：

- **Aspose.PSD for Java** 函式庫已安裝。您可以下載並查看 **完整 API 參考** [完整 API 參考](https://reference.aspose.com/psd/java/)。  
- Java 開發環境 (JDK 8 或更高版本)。  
- 一個您想要旋轉的 PSD 範例檔案。請在程式碼中將 `sourceFile` 變數更新為檔案的正確路徑。  

## 匯入套件

`Image`、`RotateFlipType` 與 `JpegOptions` 類別是載入、轉換與儲存檔案所必需的。

`Image` 是代表記憶體中 PSD 文件的核心類別。  
`RotateFlipType` 列舉了支援的旋轉與翻轉操作。  
`JpegOptions` 設定 JPEG 輸出參數，例如品質。  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## 如何在旋轉後將 PSD 轉換為 JPEG？

載入來源 PSD，套用 270 度旋轉，並立即儲存為 JPEG。此三步流程在現代 CPU 上對於一般 10 MP 圖像可在一秒內完成，非常適合高吞吐量的批次作業。僅處理必要的圖像資料即可降低記憶體使用，且產生的 JPEG 在減少檔案大小的同時仍保有視覺品質。

### 步驟 1：載入 PSD 檔案

`Image` 是 Aspose.PSD 的核心類別，代表記憶體中的單一 PSD 文件。實例化時僅讀取標頭資訊，保持低記憶體使用。

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### 步驟 2：將圖像旋轉 270 度

`rotateFlip` 會對圖像執行指定的旋轉與可選的翻轉。`RotateFlipType.Rotate270FlipNone` 會將畫布順時針旋轉 270 度，同時保持圖像方向不變。

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **小技巧：** 如果您還需要水平或垂直翻轉圖像，可選擇其他 `RotateFlipType`，例如 `Rotate90FlipX` 或 `Rotate180FlipY`。

### 步驟 3：將 PSD 轉換為 JPEG 並儲存

`JpegOptions` 定義 JPEG 專屬的參數，例如壓縮品質。`save` 方法會將轉換後的圖像以指定格式寫入磁碟。

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

檔案 `RotatedImage_out.jpg` 現在包含已旋轉 270 度的原始 PSD 內容，且已儲存為 JPEG。

## 為何這對開發者很重要

能以程式方式 **翻轉圖像** 與 **旋轉 PSD 圖層** 可免除昂貴的桌面軟體授權需求，並實現全自動化管線。Aspose.PSD 能在一般伺服器上於 2 秒內處理數百頁文件，其記憶體效能設計讓您可平行執行上千次轉換而不致產生 GC 壓力。

## 常見問題與解決方案

| 問題 | 解決方案 |
|-------|----------|
| **圖像顯示顛倒** | 確認您使用的是 `Rotate270FlipNone`。若要順時針旋轉 90 度，請使用 `Rotate90FlipNone`。 |
| **輸出檔案損壞** | 確保目標資料夾存在且您具有寫入權限。 |
| **授權例外** | 在生產環境載入圖像前，安裝臨時或永久的 Aspose.PSD 授權。 |

## 常見問答

**Q: Aspose.PSD 是否相容於不同的圖像格式？**  
A: 是的，Aspose.PSD 支援 PSD、JPEG、PNG、BMP、GIF、TIFF 以及許多其他點陣圖格式。

**Q: 我可以套用自訂旋轉，而不僅限於預定義的翻轉嗎？**  
A: 當然可以！雖然 `RotateFlipType` 提供常見角度，您仍可串接多次呼叫或使用變換矩陣來實作任意角度。

**Q: 如何將旋轉後的 PSD 轉換為其他格式，例如 PNG？**  
A: 在 `save` 方法中將 `JpegOptions` 換成 `PngOptions`（或相應的選項類別）。

**Q: 我可以在哪裡取得額外的支援或協助？**  
A: 可前往社群協助，造訪 [Aspose.PSD 論壇](https://forum.aspose.com/c/psd/34)。您也可以在 Aspose.PSD 論壇上瀏覽討論以取得更多範例。

**Q: 是否提供免費試用？**  
A: 是的，您可以透過 [免費試用](https://releases.aspose.com/) 來體驗 Aspose.PSD。

**Q: 我要如何取得臨時授權？**  
A: 若您需要臨時授權，可透過 **臨時授權** 頁面取得：[temporary license](https://purchase.aspose.com/temporary-license/)。

**最後更新：** 2026-12-06  
**測試環境：** Aspose.PSD for Java 24.12  
**作者：** Aspose  

## 相關教學

- [使用 Aspose.PSD for Java 將 PSD 轉換為點陣圖像格式](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [使用 Java 將 PSD 轉換為 PNG 並旋轉 PSD 檔案中的圖層](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [如何在 Java 中使用 Aspose.PSD 旋轉圖像](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}