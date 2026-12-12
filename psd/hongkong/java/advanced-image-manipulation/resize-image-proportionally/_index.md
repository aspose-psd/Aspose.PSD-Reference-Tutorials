---
date: 2026-12-12
description: 了解如何使用 Aspose.PSD for Java 調整圖像大小並將 PSD 轉換為 PNG，涵蓋快取、等比例縮放以及 PNG 匯出。
keywords:
- convert psd to png
- save psd as png
- how to cache image
- resize image without distortion
- proportional image scaling
lastmod: 2026-12-12
linktitle: 將 PSD 轉換為 PNG 並等比例調整大小
og_description: 了解如何使用 Aspose.PSD for Java 調整圖像大小並將 PSD 轉換為 PNG，這是一個具備等比例縮放功能的快速 Java
  圖像轉換解決方案。
og_image_alt: Developer guide showing PSD to PNG conversion and proportional resizing
  using Aspose.PSD in Java
og_title: 如何使用 Aspose.PSD 調整圖像大小並將 PSD 轉換為 PNG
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
title: 如何使用 Aspose.PSD 調整圖像大小並將 PSD 轉換為 PNG
url: /zh-hant/java/advanced-image-manipulation/resize-image-proportionally/
weight: 17
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何調整圖像大小並將 PSD 轉換為 PNG（使用 Aspose.PSD）

## 介紹

如果您需要在保持原始長寬比的情況下 **將 PSD 轉換為 PNG**，且同時想了解 **如何調整圖像大小** 而不失真，您已來對地方。在本 **Aspose.PSD Java** 教程中，我們將完整示範一個 **java 圖像處理教程**，說明如何 **按比例調整圖像大小**、快取圖像以提升效能，最後將結果儲存為 PNG。完成後，您即可將此工作流程整合至任何基於 Java 的圖像處理管線。

## 快速回答
- **Aspose.PSD 能將 PSD 轉換為 PNG 嗎？** 是的 – 只需載入 PSD 並使用 `PngOptions` 儲存。
- **此函式庫支援按比例調整大小嗎？** 當然可以；使用 `resizeWidthProportionally` 與 `resizeHeightProportionally`。
- **需要先快取圖像嗎？** 快取 (`image.cacheData()`) 可提升大型 PSD 檔案的效能。
- **需要哪個 Java 版本？** 完全支援 Java 8 或更新版本。
- **生產環境需要授權嗎？** 需要，商業授權會移除評估水印。

## 什麼是「將 PSD 轉換為 PNG」以及為何重要？
**將 PSD 轉換為 PNG** 指的是將具多層的 Photoshop 文件轉換為單層、無失真的 PNG 檔案，保留透明度與視覺完整性。此轉換讓您無需 Photoshop 即可分享設計，產生適合網路使用的資產與縮圖，並在客戶端瀏覽器中減輕大型 PSD 檔案的負擔，同時維持 UI 元件與品牌所需的品質。

## 為何在 Java 中按比例調整圖像大小？
在 **不失真的情況** 下調整圖像大小可保持原始寬高比，讓圖形在任何螢幕尺寸上都能呈現預期的外觀。Aspose.PSD 的按比例縮放方法會自動計算缺少的尺寸，省去手動計算，避免圖像被拉伸或壓扁的風險。

## 為何這對開發者很重要
對開發者而言，按比例調整大小與 PSD 轉 PNG 可降低記憶體使用量並提升載入速度，確保應用程式能有效處理大型圖形。提前縮放圖像可使 UI 呈現於各裝置保持一致，且不需在建置伺服器上安裝 Photoshop，簡化部署並降低營運成本。
- **減少 PSD 檔案大小** – 將 200 MB 的 PSD 縮小至 50 MB，可將記憶體使用量降低最高 75 %，並加速後續處理。  
- **一致的 UI 呈現** – 按比例調整可確保圖示與圖形在各裝置上保持視覺平衡。  
- **不依賴 Photoshop** – 可在伺服器或 CI 流程中執行這些操作，無需安裝 Photoshop。

## 前置條件

1. **Java Development Kit (JDK)** – 已安裝 Java 8 或更新版本。  
2. **Aspose.PSD for Java** – 從官方網站下載最新的 JAR [Aspose.PSD for Java 下載頁面](https://releases.aspose.com/psd/java/)。  
3. 一個範例 PSD 檔案 (`sample.psd`)，放置於可於專案中參考的目錄下。

## 匯入套件

`PsdImage` 類別是 Aspose.PSD 的頂層物件，代表記憶體中的單一 PSD 檔案。匯入必要的命名空間以進行載入、快取、調整大小與 PNG 匯出。

```java
import com.aspose.psd.Image;
import com.aspose.psd.imageoptions.PngOptions;
```

## 步驟 1：載入 PSD 圖像

**直接答案：** 使用 `new PsdImage("sample.psd")` 載入來源檔案；接著呼叫 `image.cacheData()` 以預先載入圖像資料，避免後續操作時重複讀取磁碟。

`cacheData()` 會將整個 PSD 載入記憶體，提升後續處理速度。`cacheData()` 方法會將整個文件讀入記憶體，對大型檔案的後續處理更快。首先，載入來源 PSD 檔案。若檔案較大，快取圖像資料可減少在執行後續操作時的記憶體波動。

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

Image image = Image.load(sourceFile);

if (!image.isCached()) {
    // Image caching java – improves performance for large files
    image.cacheData();
}
```

## 步驟 2：按比例調整圖像大小（Java）

**直接答案：** 呼叫 `image.resizeWidthProportionally(targetWidth)`（或 `resizeHeightProportionally`）即可在自動保留原始長寬比的同時縮小圖像。

`resizeWidthProportionally(int targetWidth)` 會縮放圖像寬度，並自動計算相對應的高度以保留原始長寬比。現在決定新的尺寸。本例中，我們將圖像縮小至原始大小的 **一半**，同時保持長寬比。您可以依需求調整目標寬度或高度。

`resizeWidthProportionally` 方法根據原始比例計算相對應的高度，因而使圖像 **不失真** 地被調整大小。兩種方法皆可使用—Aspose.PSD 會為您處理另一維度。

```java
int newWidth = image.getWidth() / 2;
image.resizeWidthProportionally(newWidth);

int newHeight = image.getHeight() / 2;
image.resizeHeightProportionally(newHeight);
```

> **專業提示：** 使用 `resizeWidthProportionally` *或* `resizeHeightProportionally` 皆可—函式庫會自動計算另一個維度以保持圖像比例。

## 步驟 3：將調整大小後的圖像儲存為 PNG

**直接答案：** 建立 `PngOptions` 實例，將其指派給圖像，然後呼叫 `image.save("output.png", pngOptions)` 以 PNG 格式寫入調整大小後的檔案。

`PngOptions` 用於指定 PNG 匯出的設定，例如壓縮等級與色彩深度。最後，將調整大小後的圖像匯出為 PNG 格式。此步驟完成 **將 PSD 轉換為 PNG** 的工作流程。

程式執行後，您會得到一個 PNG 檔案，其大小為原始 PSD 的一半，且具備相同的視覺品質且不失真。

```java
String destName = dataDir + "SimpleResizeImageProportionally_out.png";
image.save(destName, new PngOptions());
```

程式執行後，您會得到一個 PNG 檔案，其大小為原始 PSD 的一半，且具備相同的視覺品質且不失真。

## 使用 Aspose.PSD 無失真調整圖像大小

Aspose.PSD 支援超過 30 種輸入與輸出格式，包括 PSD、PNG、JPEG、BMP、GIF 與 TIFF，讓您僅使用單一函式庫即可完成 **java 圖像轉換** 任務。其比例縮放演算法保證輸出圖像保留原始長寬比，避免手動寬高計算所產生的任何失真。

## 常見問題與解決方案

| 問題 | 原因 | 解決方式 |
|-------|-------|-----|
| **OutOfMemoryError** | 大型 PSD 未快取 | 在調整大小前呼叫 `image.cacheData()` |
| **Blank PNG output** | 檔案路徑不正確 | 確認 `dataDir` 及寫入權限 |
| **Aspect ratio looks off** | 手動同時設定寬度與高度 | 使用 Aspose.PSD 提供的比例方法 |

## 減少 PSD 檔案大小的技巧

- **在載入檔案前裁剪不必要的圖層**。  
- **如上所示按比例調整大小**，提前縮小尺寸。  
- **以適當的位元深度儲存為 PNG**，避免多餘資料。

## 常見問答

**Q: Aspose.PSD 是否相容所有圖像格式？**  
A: Aspose.PSD 支援 PSD、PNG、JPEG、BMP、GIF 等多種格式。完整列表請參閱 [文件說明](https://reference.aspose.com/psd/java/)。完整 API 參考請見 **此處** 的指南。

**Q: 我可以在商業專案中使用 Aspose.PSD 嗎？**  
A: 可以。請於 [Aspose 商店](https://purchase.aspose.com/buy) 購買商業授權。

**Q: 是否提供測試用的臨時授權？**  
A: 當然可以 – 請前往 [臨時授權申請頁面](https://purchase.aspose.com/temporary-license/) 以取得評估用授權。

**Q: 我可以在哪裡取得社群支援？**  
A: [Aspose.PSD 論壇](https://forum.aspose.com/c/psd/34) 是提問與分享解決方案的好地方。

**Q: 如何取得完整的 API 參考文件？**  
A: 詳細的 API 文件可在 [Aspose.PSD Java API 參考](https://reference.aspose.com/psd/java/) 中取得。

## 結論

您現在已了解如何使用 Aspose.PSD for Java **將 PSD 轉換為 PNG**、**按比例調整圖像大小**，以及有效地處理快取。將這些步驟整合至您的應用程式，即可提供快速且高品質的圖像處理，無需依賴本機 Photoshop 安裝。此 **aspose psd java** 方法是任何 **java 圖像處理教程** 中可靠的一環，能協助您在控制 PSD 檔案大小的同時保持視覺完整性。

---

**最後更新：** 2026-12-12  
**測試環境：** Aspose.PSD 24.12 for Java  
**作者：** Aspose



## 相關教程

- [使用 Aspose.PSD 進行簡易縮放 – Java 圖像操作函式庫](/psd/java/basic-image-operations/simple-resizing/)
- [Java 圖像縮放 - 在 Aspose.PSD for Java 中使用 Resize Type 列舉](/psd/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/)
- [使用雙三次重取樣器在 Aspose.PSD for Java 中進行高品質圖像縮放](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}