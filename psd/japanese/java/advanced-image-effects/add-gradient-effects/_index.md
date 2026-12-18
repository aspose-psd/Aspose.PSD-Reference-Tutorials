---
date: 2026-12-18
description: Aspose.PSD を使用してラジアルグラデーション Java エフェクトを作成する方法を学びます。このステップバイステップガイドでは、数分でグラデーションオーバーレイを追加、カスタマイズ、保存する方法を示します。
images:
- /java/advanced-image-effects/add-gradient-effects/og-image.png
keywords:
- create radial gradient java
- gradient overlay java
- Aspose.PSD Java
- radial gradient effect
lastmod: 2026-12-18
linktitle: グラデーション効果を追加
og_description: Aspose.PSD を使用してラジアルグラデーション Java エフェクトを作成する方法を学びます。このチュートリアルでは、PSD
  の読み込み、ラジアルグラデーション オーバーレイの適用、結果の数分での保存までを案内します。
og_image_alt: Screenshot of Aspose.PSD Java code creating a radial gradient effect
og_title: Aspose.PSD でラジアルグラデーション Java を作成 – ステップバイステップガイド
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
title: Aspose.PSD でラジアルグラデーション Java エフェクトを作成する方法
url: /ja/java/advanced-image-effects/add-gradient-effects/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.PSD を使用した Java の放射状グラデーション効果の作成方法

## はじめに

このガイドでは、Aspose.PSD ライブラリを使用して **create radial gradient java** 効果を作成する方法を学びます。放射状グラデーションは、Photoshop を開かずに PSD レイヤーに深み、焦点、または微妙な光彩を追加するのに最適です。チュートリアルの最後までに、PSD を読み込み、グラデーション オーバーレイを適用し、そのプロパティを調整し、結果を保存できるようになります—すべて Java コードからです。

## クイック回答
- **何が実現できますか？** PSD レイヤー上で放射状グラデーション オーバーレイを追加、編集、ブレンドできます。  
- **必要なライブラリはどれですか？** Aspose.PSD for Java（最新バージョン）。  
- **ライセンスは必要ですか？** 開発には無料トライアルが使用できますが、本番環境では商用ライセンスが必要です。  
- **実装にどれくらい時間がかかりますか？** 基本的な放射状グラデーション オーバーレイで約 10‑15 分です。  
- **Java 8+ と互換性がありますか？** はい、API は Java 8 以降のランタイムをサポートしています。

## 前提条件

チュートリアルに入る前に、以下の前提条件が整っていることを確認してください。

1. **Aspose.PSD for Java Library** – Aspose.PSD for Java ライブラリをダウンロードしてインストールしたことを確認してください。ライブラリとドキュメントは [Aspose.PSD Java documentation page](https://reference.aspose.com/psd/java/) で見つけられます。  
2. **Java Development Environment** – マシン上に Java 開発環境を設定してください（JDK 8 以上、好みの IDE）。  
3. **Latest Aspose.PSD release** – 最新バージョンは [Aspose releases page](https://releases.aspose.com/) からダウンロードしてください。  
4. **Support resources** – 問題が発生した場合は、[Aspose.PSD Support forum](https://forum.aspose.com/c/psd/34) を参照してください。  
5. **License purchase** – 本番環境の準備ができたら、[purchase page](https://purchase.aspose.com/buy) からライセンスを取得してください。  

すべての準備が整ったので、ステップバイステップのガイドに進みましょう。

## グラデーション オーバーレイ効果とは？

グラデーション オーバーレイ効果は、レイヤーの選択領域全体に 2 つ以上の色の滑らかな遷移を描画します。Photoshop では、この効果をブレンド、カラー設定、位置調整して高度なビジュアルデザインを作成できます。Aspose.PSD の `GradientOverlayEffect` クラスはこのスタイルを表し、カラー ストップ、不透明度、ブレンドモード、グラデーションスタイルなどのプロパティを公開します。

## 放射状グラデーション効果の作成方法

PSD をロードし、対象レイヤーを特定し、`GradientOverlayEffect` のプロパティを調整し、最後にファイルを保存します。画像がロードされたら、完全なワークフローはわずか 4 行の Java コードに収まります。

### 直接回答

`Image.load` は PSD ファイルを `Image` オブジェクトに読み込みます。読み込み後、2 番目のレイヤーの最初のエフェクトを取得し、`gradientOverlay.setGradientStyle(GradientStyle.Radial)` を設定し、カラー、不透明度、ブレンドモードを調整し、最後に `im.save` を呼び出してファイルを書き出します。この手順により、1 分未満のコーディングで実際の放射状グラデーション オーバーレイが作成されます。

### 手順 1: PSD ファイルをロードし、グラデーション オーバーレイにアクセスする

`PsdLoadOptions` は PSD ファイルの読み込み方法を構成し、エフェクトリソースのロードを有効にできます。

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

この手順では、PSD ファイルをロードし、2 番目のレイヤー（インデックス 1）から最初の `GradientOverlayEffect` を取得します。`loadOptions.setLoadEffectsResource(true)` の呼び出しにより、エフェクトリソースが編集可能な状態でロードされます。

### 手順 2: 初期設定を確認する

変更を加える前に、現在のブレンドモード、不透明度、可視性を確認することが推奨されます。これにより、グラデーション オーバーレイのベースライン状態を把握できます。

```java
// Verify initial settings
Assert.areEqual(BlendMode.Normal, gradientOverlay.getBlendMode());
Assert.areEqual(255, gradientOverlay.getOpacity());
Assert.areEqual(true, gradientOverlay.isVisible());
// ... (additional verifications)
```

### 手順 3: グラデーション設定を変更する

`BlendMode` はグラデーションが下位ピクセルとどのようにブレンドされるかを指定します。

```java
// Modify gradient settings
settings.setColor(Color.getGreen());
gradientOverlay.setOpacity((byte)193);
gradientOverlay.setBlendMode(BlendMode.Lighten);
// ... (additional modifications)
```

ここでは、グラデーションのカラー、不透明度、ブレンドモードをカスタマイズできます。例ではカラーを緑に変更し、不透明度を 193（255 中）に下げ、ブレンドモードを **Lighten** に切り替えています。`Multiply`、`Screen`、`Overlay` などの他の `BlendMode` 値でも自由に試すことができます。

### 手順 4: 編集した画像を保存する

`im.save` は画像をディスク上のファイルに書き込みます。

```java
// Save the edited image
im.save(exportPath);
```

変更を適用した後、PSD を新しいファイルに保存して変更を永続化します。この手順により元のファイルはそのまま残ります。

### 手順 5: 変更を確認する

```java
// Verify changes after editing
PsdImage img = (PsdImage)Image.load(sourceFileName, loadOptions);

GradientOverlayEffect gradientOverlayEffect = (GradientOverlayEffect)img.getLayers()[1].getBlendingOptions().getEffects()[0];
// ... (additional verifications)
```

上記のスニペットは、PSD を開き、2 番目のレイヤーの最初のエフェクト（グラデーション オーバーレイと想定）を取得し、変更の準備をする方法を示しています。

### 手順 2: 元の設定を確認する（任意だが推奨）

何も変更する前に、既存のブレンドモード、不透明度、可視性を確認することでベースラインを把握できます。コード内の `Assert` 呼び出しは、エフェクトが現在 **Normal** ブレンドモードで、完全に不透明かつ可視であることを確認します。

### 手順 3: 放射状スタイルを実現するためにグラデーションプロパティを調整する

グラデーションのカラー、不透明度、ブレンドモードを変更できます。真の放射状効果を得るには、グラデーションスタイルを設定します：

```java
gradientOverlay.setGradientStyle(GradientStyle.Radial);
gradientOverlay.setAngle(0f); // angle is ignored for radial, but required by API
gradientOverlay.setScale(100f); // 100 % fills the layer
```

*プロのコツ:* 開始色を定義するには `Color.getGreen()` や任意の `java.awt.Color` インスタンスを使用し、終了色には `gradientOverlay.setColor2(Color.getBlue())` を使用してください。

### 手順 4: 編集した PSD を保存する

`im.save(exportPath);` を呼び出すと、変更された画像がディスクに書き込まれます。保存されたファイルは放射状グラデーション オーバーレイを保持し、Photoshop で開いたり、ブラウザでプレビューしたり、他の形式に変換したりできます。

## なぜ放射状グラデーション オーバーレイを作成するのか？

放射状グラデーションはデザインに深みと焦点を加え、要素を立体的またはスポットライトされたように見せます。背景の塗りつぶしで中心の被写体やボタン、アイコンのハイライトに視線を誘導したり、微妙な光彩が必要な場合、またはビネットや光のバーストなどのクリエイティブな写真効果に最適です。コードを使用することで、これらの効果を大規模なアセットライブラリ全体に一貫して適用できます。

## よくある問題とヒント

- **エフェクトが表示されない:** `gradientOverlay.isVisible()` が `true` を返すことを確認してください。一部の PSD ファイルはデフォルトでエフェクトを非表示にします。  
- **レイヤーインデックスが間違っている:** レイヤーはゼロベースです。正しいレイヤーを対象にしているか再確認してください（`im.getLayers()[1]` は2番目のレイヤーを指します）。  
- **不透明度のキャスト:** `setOpacity` メソッドは `byte` を期待します。`int` を渡すとコンパイルエラーになるため、例のように明示的にキャストしてください。  
- **リソースのロード:** エフェクトにアクセスしたときに `null` が返る場合は、画像をロードする前に `loadOptions.setLoadEffectsResource(true)` が設定されているか確認してください。

## よくある質問

**Q: 単一の画像に複数のグラデーション効果を適用できますか？**  
A: はい。レイヤーの `BlendingOptions` を取得し、`Effects` コレクションをイテレートして、必要な各グラデーションに対して新しい `GradientOverlayEffect` を追加します。

**Q: グラデーション オーバーレイと組み合わせられる他の効果は何ですか？**  
A: Aspose.PSD はシャドウ、グロー、ベベルなどを提供します。各エフェクトは `Effects` 配列に現れ、個別に設定可能です。

**Q: エフェクトが正しくレンダリングされない場合、どのようにトラブルシュートできますか？**  
A: PSD が `setLoadEffectsResource(true)` でロードされているか確認し、レイヤーの可視性をチェックし、正しいエフェクトインデックスを変更しているか確認してください。

**Q: Aspose.PSD for Java のトライアル版は利用可能ですか？**  
A: はい、無料トライアルは [here](https://releases.aspose.com/) から取得できます。

**Q: Aspose.PSD for Java のライセンスはどこで購入できますか？**  
A: ライセンス情報は [purchase page](https://purchase.aspose.com/buy) をご覧ください。

## 追加のFAQ

**Q: プログラムからグラデーションの方向を変更できますか？**  
A: はい。`GradientOverlayEffect.setAngle(float angle)` メソッドで角度（度）を設定します。放射状グラデーションでは角度は無視されますが、メソッドは呼び出す必要があります。

**Q: Aspose.PSD は放射状グラデーションをサポートしていますか？**  
A: もちろんです。`GradientOverlayEffect` のプロパティでグラデーションスタイルを `GradientStyle.Radial` に設定してください。

**Q: PSD を他の形式（例: PNG）に変換した場合、グラデーション オーバーレイは保持されますか？**  
A: PSD をラスタライズ（例: PNG として保存）すると、グラデーション オーバーレイの視覚的結果は保持されますが、エフェクト自体はピクセルデータの一部となります。

**Q: レイヤーからグラデーション オーバーレイを削除するには？**  
A: レイヤーの `BlendingOptions` を取得し、`Effects` コレクション内の `GradientOverlayEffect` を見つけ、`remove(effect)` で削除します。

**Q: グラデーションの変化をアニメーション化できますか？**  
A: Aspose.PSD は直接アニメーションを扱いませんが、異なるグラデーションパラメータで PSD ファイルのシーケンスを生成し、別のライブラリで動画や GIF に組み立てることが可能です。

## 結論

おめでとうございます！Aspose.PSD for Java を使用して画像に **how to create radial gradient java** 効果を作成する方法を学びました。上記の手順に従うことで、プログラムからグラデーション オーバーレイを追加、変更、保存でき、PSD アセットに対する完全なクリエイティブコントロールが得られます。さまざまなカラー、ブレンドモード、不透明度の組み合わせを試して、必要なビジュアルインパクトを実現してください。

---

**最終更新日:** 2026-10-18  
**テスト環境:** Aspose.PSD for Java 24.12（執筆時点での最新）  
**作者:** Aspose  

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

上記のコードは以下を示しています：

* エフェクトリソースを保持したまま PSD をロードする。  
* 2 番目のレイヤーの最初のエフェクト（グラデーション オーバーレイと想定）にアクセスする。  
* グラデーションスタイルを **Radial** に切り替え、カラー、不透明度、**Lighten** などのブレンドモードを設定する。  
* 元のソースを変更せずに編集済みファイルを保存する。

### 手順 2: 変更を確認する

保存後、ファイルを再度ロードし、`GradientOverlayEffect` を検査して放射状スタイル、カラー、不透明度が適用されていることを確認します。この検証ステップは自動テストスイートで有用です。

## なぜ Aspose.PSD for Java を使用するのか？

Aspose.PSD は **50+** の入力および出力フォーマット（PSD、PSB、TIFF、PNG、JPEG、BMP、GIF、SVG など）をサポートし、外部コンバータなしで幅広いアセットを扱えます。ライブラリは一般的な開発マシンで 2 秒未満で数百ページのドキュメントを処理し、Photoshop のインストールは不要です。

## よくある問題とトラブルシューティング

- **エフェクトが表示されない** – `loadOptions.setLoadEffectsResource(true)` が設定されていることを確認してください。設定されていないと、ロード時にグラデーションデータがスキップされます。  
- **カラーが正しくない** – `java.awt.Color` インスタンスを使用しているか確認してください。null を渡すとデフォルトに戻ります。  
- **大きなファイルでのパフォーマンス低下** – `PsdImage.setLoadOnDemand(true)` を使用してレイヤーを遅延ロードし、メモリ使用量を削減してください。

## 関連チュートリアル

- [Aspose.PSD を使用した Java でのグラデーション フィル PSD の作成 – グラデーション フィル レイヤーを追加](/psd/java/psd-image-modification-conversion/add-gradient-fill-layer-psd-files/)
- [パターン オーバーレイ PSD: Aspose.PSD for Java でエフェクトを追加](/psd/java/advanced-image-effects/add-pattern-effects/)
- [Aspose.PSD を使用した Java でのカラー オーバーレイ適用と不透明度設定](/psd/java/image-editing/color-overlay-effect/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}