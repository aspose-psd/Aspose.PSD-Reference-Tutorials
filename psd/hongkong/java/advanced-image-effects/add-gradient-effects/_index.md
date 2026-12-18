---
date: 2026-12-18
description: 了解如何使用 Aspose.PSD 建立徑向漸層 Java 效果。本一步一步的教學將示範如何在幾分鐘內新增、客製化及儲存漸層覆蓋層。
images:
- /java/advanced-image-effects/add-gradient-effects/og-image.png
keywords:
- create radial gradient java
- gradient overlay java
- Aspose.PSD Java
- radial gradient effect
lastmod: 2026-12-18
linktitle: 新增漸層效果
og_description: 了解如何使用 Aspose.PSD 建立徑向漸層 Java 效果。教學將指導您載入 PSD、套用徑向漸層覆蓋層，並在幾分鐘內儲存結果。
og_image_alt: Screenshot of Aspose.PSD Java code creating a radial gradient effect
og_title: 使用 Aspose.PSD 建立徑向漸層 Java – 一步一步的教學
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Learn how to create radial gradient effects in Java images using Aspose.PSD.
    Follow this step‑by‑step guide for seamless integration.
  headline: How to create radial gradient java effects in Aspose.PSD for Java
  type: TechArticle
- description: Learn how to create radial gradient effects in Java images using Aspose.PSD.
    Follow this step‑by‑step guide for seamless integration.
  name: How to create radial gradient java effects in Aspose.PSD for Java
  steps:
  - name: Load the PSD file and access the gradient overlay
    text: '`PsdLoadOptions` configures how a PSD file is loaded, allowing you to enable
      loading of effect resources. `Image.load` reads the file into an `Image` object.
      In this step, we load a PSD file and retrieve the first `GradientOverlayEffect`
      from the second layer (index 1). The `loadOptions.setLoadEffec'
  - name: Verify Initial Settings
    text: Before making changes, it’s a good practice to confirm the current blend
      mode, opacity, and visibility. This helps you understand the baseline state
      of the gradient overlay.
  - name: Modify Gradient Settings
    text: Here you can customize the gradient’s color, opacity, and blend mode. The
      example changes the color to green, reduces opacity to 193 (out of 255), and
      switches the blend mode to **Lighten**. Feel free to experiment with other `BlendMode`
      values such as `Multiply`, `Screen`, or `Overlay`.
  - name: Save the Edited Image
    text: After applying your modifications, persist the changes by saving the PSD
      to a new file. This step ensures the original file remains untouched.
  - name: Verify Changes
    text: The snippet above demonstrates how to open a PSD, pull the second layer’s
      first effect (assumed to be a gradient overlay), and prepare it for modification.
  - name: Verify the original settings (optional but recommended)
    text: Before you change anything, checking the existing blend mode, opacity, and
      visibility helps you understand the baseline. The `Assert` calls in the code
      confirm that the effect is currently set to **Normal** blend mode, fully opaque,
      and visible.
  - name: Adjust gradient properties to achieve a radial style
    text: 'You can change the gradient’s color, opacity, and blend mode. For a true
      radial effect, set the gradient style: *Pro tip:* Use `Color.getGreen()` or
      any `java.awt.Color` instance to define the start color, and `gradientOverlay.setColor2(Color.getBlue())`
      for the end color.'
  - name: Save the edited PSD
    text: Calling `im.save(exportPath);` writes the modified image to disk. The saved
      file retains the radial gradient overlay and can be opened in Photoshop, previewed
      in browsers, or converted to other formats.
  type: HowTo
- questions:
  - answer: Yes. Retrieve the layer’s `BlendingOptions`, iterate through the `Effects`
      collection, and add a new `GradientOverlayEffect` for each gradient you need.
    question: Can I apply multiple gradient effects to a single image?
  - answer: Aspose.PSD provides shadows, glows, bevels, and more. Each effect appears
      in the `Effects` array and can be configured independently.
    question: What other effects can I combine with gradient overlays?
  - answer: Verify that the PSD was loaded with `setLoadEffectsResource(true)`, check
      layer visibility, and confirm you are modifying the correct effect index.
    question: How can I troubleshoot if the effects are not rendering correctly?
  - answer: Yes, you can get a free trial [here](https://releases.aspose.com/).
    question: Is there a trial version available for Aspose.PSD for Java?
  - answer: Visit the [purchase page](https://purchase.aspose.com/buy) for licensing
      information.
    question: Where can I purchase a license for Aspose.PSD for Java?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- create radial gradient
- gradient overlay effect
- Aspose.PSD Java
title: 如何使用 Aspose.PSD 建立徑向漸層 Java 效果
url: /zh-hant/java/advanced-image-effects/add-gradient-effects/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.PSD 在 Java 中建立徑向漸層效果

## 介紹

在本指南中，您將學習如何使用 Aspose.PSD 函式庫 **create radial gradient java** 效果。徑向漸層非常適合在不開啟 Photoshop 的情況下為 PSD 圖層添加深度、焦點或微妙的光暈。完成本教學後，您將能夠載入 PSD、套用漸層覆蓋、調整其屬性，並將結果儲存——全部透過 Java 程式碼完成。

## 快速回答
- **What can I achieve?** 添加、編輯及混合 PSD 圖層上的徑向漸層覆蓋。  
- **Which library is required?** Aspose.PSD for Java（最新版本）。  
- **Do I need a license?** 免費試用可用於開發；商業授權則需於正式環境使用。  
- **How long does implementation take?** 基本徑向漸層覆蓋大約需要 10‑15 分鐘。  
- **Is it compatible with Java 8+?** 是，API 支援 Java 8 及更新的執行環境。

## 前置條件

在深入教學之前，請確保您已具備以下前置條件：

1. **Aspose.PSD for Java Library** – 確保您已下載並安裝 Aspose.PSD for Java 函式庫。您可以在 [Aspose.PSD Java documentation page](https://reference.aspose.com/psd/java/) 找到該函式庫及其文件。  
2. **Java Development Environment** – 在您的機器上設置 Java 開發環境（JDK 8 或更高版本，您喜好的 IDE）。  
3. **Latest Aspose.PSD release** – 從 [Aspose releases page](https://releases.aspose.com/) 下載最新版本。  
4. **Support resources** – 若遇到問題，請參考 [Aspose.PSD Support forum](https://forum.aspose.com/c/psd/34)。  
5. **License purchase** – 當您準備好投入正式環境時，可透過 [purchase page](https://purchase.aspose.com/buy) 取得授權。

現在您已完成所有設定，讓我們繼續逐步說明。

## 什麼是漸層覆蓋效果？

漸層覆蓋效果會在圖層的選取區域內在兩種或多種顏色之間繪製平滑過渡。在 Photoshop 中，此效果可以混合、著色與定位，以打造精緻的視覺設計。Aspose.PSD 中的 `GradientOverlayEffect` 類別即代表此樣式，提供顏色停點、透明度、混合模式與漸層樣式等屬性。

## 如何建立徑向漸層效果？

載入 PSD、定位目標圖層、調整 `GradientOverlayEffect` 屬性，最後儲存檔案。整個工作流程在載入影像後只需四行簡潔的 Java 程式碼即可完成。

### 直接回答

`Image.load` 會將 PSD 檔案載入為 `Image` 物件。載入後，取得第二層的第一個效果，設定 `gradientOverlay.setGradientStyle(GradientStyle.Radial)`，調整顏色、透明度與混合模式，最後呼叫 `im.save` 寫入檔案。此流程可在不到一分鐘的程式編寫時間內產生真正的徑向漸層覆蓋。

### 步驟 1：載入 PSD 檔案並存取漸層覆蓋

`PsdLoadOptions` 會設定 PSD 檔案的載入方式，讓您能啟用效果資源的載入。

```java
String dataDir = "Your Document Directory";

// Gradient overlay effect. Example
String sourceFileName = dataDir + "GradientOverlay.psd";
String exportPath = dataDir + "GradientOverlayChanged.psd";

PsdLoadOptions loadOptions = new PsdLoadOptions();
loadOptions.setLoadEffectsResource(true);

PsdImage im = (PsdImage)Image.load(sourceFileName, loadOptions);

GradientOverlayEffect gradientOverlay = (GradientOverlayEffect)im.getLayers()[1].getBlendingOptions().getEffects()[0];
```

在此步驟中，我們載入 PSD 檔案並取得第二層（索引 1）中的第一個 `GradientOverlayEffect`。`loadOptions.setLoadEffectsResource(true)` 呼叫可確保效果資源可供編輯。

### 步驟 2：驗證初始設定

在進行變更之前，最好先確認目前的混合模式、透明度與可見性。這有助於您了解漸層覆蓋的基線狀態。

```java
// Verify initial settings
Assert.areEqual(BlendMode.Normal, gradientOverlay.getBlendMode());
Assert.areEqual(255, gradientOverlay.getOpacity());
Assert.areEqual(true, gradientOverlay.isVisible());
// ... (additional verifications)
```

### 步驟 3：修改漸層設定

`BlendMode` 指定漸層與底層像素的混合方式。

```java
// Modify gradient settings
settings.setColor(Color.getGreen());
gradientOverlay.setOpacity((byte)193);
gradientOverlay.setBlendMode(BlendMode.Lighten);
// ... (additional modifications)
```

在此您可以自訂漸層的顏色、透明度與混合模式。範例將顏色改為綠色，將透明度降低至 193（255 為滿值），並將混合模式切換為 **Lighten**。您也可以嘗試其他 `BlendMode` 值，如 `Multiply`、`Screen` 或 `Overlay`。

### 步驟 4：儲存編輯後的影像

`im.save` 會將影像寫入磁碟上的檔案。

```java
// Save the edited image
im.save(exportPath);
```

套用修改後，將 PSD 儲存為新檔案以持久化變更。此步驟可確保原始檔案保持不變。

### 步驟 5：驗證變更

```java
// Verify changes after editing
PsdImage img = (PsdImage)Image.load(sourceFileName, loadOptions);

GradientOverlayEffect gradientOverlayEffect = (GradientOverlayEffect)img.getLayers()[1].getBlendingOptions().getEffects()[0];
// ... (additional verifications)
```

上述程式碼示範了如何開啟 PSD、取得第二層的第一個效果（假設為漸層覆蓋），並為後續修改做好準備。

### 步驟 2：驗證原始設定（可選但建議）

在您變更任何內容之前，檢查現有的混合模式、透明度與可見性有助於了解基線。程式碼中的 `Assert` 呼叫會確認效果目前設定為 **Normal** 混合模式、完全不透明且可見。

### 步驟 3：調整漸層屬性以實現徑向樣式

您可以變更漸層的顏色、透明度與混合模式。若要實現真正的徑向效果，請設定漸層樣式：

```java
gradientOverlay.setGradientStyle(GradientStyle.Radial);
gradientOverlay.setAngle(0f); // angle is ignored for radial, but required by API
gradientOverlay.setScale(100f); // 100 % fills the layer
```

*Pro tip:* 使用 `Color.getGreen()` 或任何 `java.awt.Color` 實例來定義起始顏色，並使用 `gradientOverlay.setColor2(Color.getBlue())` 設定結束顏色。

### 步驟 4：儲存編輯後的 PSD

呼叫 `im.save(exportPath);` 會將修改後的影像寫入磁碟。儲存的檔案保留徑向漸層覆蓋，且可在 Photoshop 中開啟、於瀏覽器預覽，或轉換為其他格式。

## 為什麼要建立徑向漸層覆蓋？

徑向漸層可為設計增添深度與焦點，使元素呈現三維或聚光燈效果。它們非常適合用於將視線引向中心主題的背景填充、需要微光的按鈕或圖示高亮，以及創意照片效果（如暈影或光束）。透過程式碼，您可以在大型資產庫中一致地套用這些效果。

## 常見問題與技巧

- **Effect not visible:** 確認 `gradientOverlay.isVisible()` 回傳 `true`。某些 PSD 檔案預設會隱藏效果。  
- **Incorrect layer index:** 圖層索引從 0 開始，請再次確認您定位的是正確的圖層（`im.getLayers()[1]` 代表第二層）。  
- **Opacity casting:** `setOpacity` 方法需要 `byte` 型別。傳入 `int` 會導致編譯錯誤，請如範例中明確轉型。  
- **Resource loading:** 若在存取效果時出現 `null`，請確認在載入影像前已設定 `loadOptions.setLoadEffectsResource(true)`。

## 常見問答

**Q: Can I apply multiple gradient effects to a single image?**  
A: 可以。取得圖層的 `BlendingOptions`，遍歷 `Effects` 集合，並為每個需要的漸層新增 `GradientOverlayEffect`。

**Q: What other effects can I combine with gradient overlays?**  
A: Aspose.PSD 提供陰影、光暈、斜角等多種效果。每個效果皆出現在 `Effects` 陣列中，可獨立設定。

**Q: How can I troubleshoot if the effects are not rendering correctly?**  
A: 確認已使用 `setLoadEffectsResource(true)` 載入 PSD，檢查圖層可見性，並確認您修改的是正確的效果索引。

**Q: Is there a trial version available for Aspose.PSD for Java?**  
A: 有，您可以在 [here](https://releases.aspose.com/) 取得免費試用。

**Q: Where can I purchase a license for Aspose.PSD for Java?**  
A: 請前往 [purchase page](https://purchase.aspose.com/buy) 了解授權資訊。

## 其他常見問答

**Q: Can I change the gradient direction programmatically?**  
A: 可以。使用 `GradientOverlayEffect.setAngle(float angle)` 方法設定漸層角度（單位為度）。對於徑向漸層，此角度會被忽略，但仍需呼叫該方法。

**Q: Does Aspose.PSD support radial gradients?**  
A: 當然支援。只要透過 `GradientOverlayEffect` 的屬性將漸層樣式設定為 `GradientStyle.Radial` 即可。

**Q: Are gradient overlays preserved when converting PSD to other formats (e.g., PNG)?**  
A: 當您將 PSD 點陣化（例如另存為 PNG）時，漸層覆蓋的視覺效果會被保留，但效果本身會成為像素資料的一部分。

**Q: How do I remove a gradient overlay from a layer?**  
A: 取得圖層的 `BlendingOptions`，在 `Effects` 集合中找到 `GradientOverlayEffect`，然後使用 `remove(effect)` 移除。

**Q: Is it possible to animate gradient changes?**  
A: 雖然 Aspose.PSD 本身不直接支援動畫，您可以產生一系列具有不同漸層參數的 PSD 檔案，然後使用其他程式庫將其組合成影片或 GIF。

## 結論

恭喜！您已學會 **how to create radial gradient java** 效果，並可使用 Aspose.PSD for Java 套用於影像。依照上述步驟，您可以程式化地新增、修改與儲存漸層覆蓋，完整掌握 PSD 資產的創意控制。請嘗試不同的顏色、混合模式與透明度，以達到所需的視覺衝擊。

---

**最後更新：** 2026-10-18  
**測試環境：** Aspose.PSD for Java 24.12 (latest at time of writing)  
**作者：** Aspose  

```java
import com.aspose.psd.Color;
import com.aspose.psd.Image;


import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.BlendMode;
import com.aspose.psd.fileformats.psd.layers.IGradientColorPoint;
import com.aspose.psd.fileformats.psd.layers.fillsettings.*;
import com.aspose.psd.fileformats.psd.layers.layereffects.GradientOverlayEffect;
import com.aspose.psd.imageloadoptions.PsdLoadOptions;
```

上述程式碼示範了如何：

* 載入 PSD 同時保留效果資源。  
* 取得第二層的第一個效果（假設為漸層覆蓋）。  
* 將漸層樣式切換為 **Radial**，設定顏色、透明度與如 **Lighten** 的混合模式。  
* 儲存編輯後的檔案而不改變原始來源。

### 步驟 2：驗證變更

儲存後，重新載入檔案並檢查 `GradientOverlayEffect`，以確認徑向樣式、顏色與透明度已正確套用。此驗證步驟在自動化測試套件中相當有用。

## 為什麼使用 Aspose.PSD for Java？

Aspose.PSD 支援 **50+** 種輸入與輸出格式——包括 PSD、PSB、TIFF、PNG、JPEG、BMP、GIF 與 SVG——讓您無需外部轉換器即可處理各類資產。此函式庫在一般開發機上可於 2 秒內處理數百頁文件，且永遠不需要安裝 Photoshop。

## 常見問題與除錯

* **Effect not visible** – 確認已設定 `loadOptions.setLoadEffectsResource(true)`；否則在載入時會跳過漸層資料。  
* **Incorrect colors** – 請確認使用 `java.awt.Color` 實例；傳入 null 會回復為預設顏色。  
* **Performance slowdown on large files** – 使用 `PsdImage.setLoadOnDemand(true)` 可延遲載入圖層，降低記憶體使用。

## 相關教學

- [使用 Aspose.PSD 於 Java 建立漸層填充 PSD – 新增漸層填充圖層](/psd/java/psd-image-modification-conversion/add-gradient-fill-layer-psd-files/)
- [Pattern Overlay PSD：使用 Aspose.PSD for Java 新增效果](/psd/java/advanced-image-effects/add-pattern-effects/)
- [在 Java 中使用 Aspose.PSD 套用顏色覆蓋並設定透明度](/psd/java/image-editing/color-overlay-effect/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}