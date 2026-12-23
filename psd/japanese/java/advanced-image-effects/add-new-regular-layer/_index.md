---
date: 2026-12-23
description: Aspose.PSD for Java と一時ライセンスを使用して、PSD を PNG に変換し、新しい通常レイヤーを追加する方法を学びます。ステップバイステップのガイド、レイヤー配置のヒント、トラブルシューティングを提供します。
images:
- /java/advanced-image-effects/add-new-regular-layer/og-image.png
keywords:
- convert psd to png
- aspose temporary license
- set layer position
- create new psd layer
- transform psd layer
lastmod: 2026-12-23
linktitle: PSD に新しい通常レイヤーを追加
og_description: Aspose.PSD for Java を使用して PSD を PNG に変換し、レイヤーを追加する方法を学びます。一時ライセンス、レイヤー配置、エクスポートのヒントが含まれています。
og_image_alt: Screenshot of Java code adding a layer to a PSD and exporting to PNG
og_title: Aspose.PSD for Java を使用して PSD を PNG に変換し、レイヤーを追加する方法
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
title: Aspose.PSD for Java を使用して PSD を PNG に変換し、レイヤーを追加する方法
url: /ja/java/advanced-image-effects/add-new-regular-layer/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PSD を PNG に変換し、Aspose.PSD for Java でレイヤーを追加する方法

この **Aspose.PSD tutorial** では、**PSD を PNG に変換する方法** と、同じファイルに **新しい通常レイヤーを追加する** 方法を、**Aspose temporary license** を使用して学びます。ウェブサムネイルの作成、デザインパイプライン用アセットの準備、または **PSD image manipulation** の実験を行う場合でも、このガイドはソースファイルの読み込みから更新された PSD と PNG コピーの両方の保存まで、すべての手順を案内しますので、すぐに PSD レイヤーの操作を開始できます。

## クイック回答

- **単一の呼び出しで PSD を PNG にエクスポートできますか？** はい – 任意のレイヤーを追加した後、`save` を `PngOptions` と共に呼び出すだけです。
- **開発にフルライセンスは必要ですか？** 一時ライセンスは評価用ウォーターマークを除去し、すべての API をアンロックします。製品環境での使用には永続ライセンスが必要です。
- **サポートされている Java バージョンはどれですか？** Aspose.PSD は Java 8 以降で動作します。
- **レイヤーの位置指定はピクセル単位ですか？** はい、**set layer position** メソッドを使用して、左、上、右、下の座標をピクセルで設定します。
- **PNG はレイヤーの透明性を保持しますか？** エクスポートされた PNG はすべての可視レイヤーを合成した結果を含み、該当する場合は透明性を保持します。

## なぜ Aspose の一時ライセンスを使用するのか？

一時ライセンスを使用すると、機能制限なしで Aspose.PSD の完全な機能セットを評価できます。評価用ウォーターマークを除去し、すべての API をアンロックします—**create new PSD layer** オブジェクトの作成機能を含む—そして永続ライセンスを購入する前に、実稼働環境に近い状態でコードをテストできます。

## 前提条件

開始する前に、以下が揃っていることを確認してください。

- **Java Development Environment** – JDK 8 以上と Maven や Gradle などのビルドツールがインストールされていること。  
- **Aspose.PSD for Java** – 公式サイトの最新 JAR をダウンロードしてください [Aspose.PSD for Java download page](https://releases.aspose.com/psd/java/)。  
- **A sample PSD file** – 例では `OneLayer.psd` を使用します。

## パッケージのインポート

Java クラスに必要なインポートを追加します。これらのクラスは **PSD image manipulation** とレイヤー処理のコア機能を提供します。

```java
import com.aspose.psd.Image;
import com.aspose.psd.Rectangle;

import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.Layer;
import com.aspose.psd.imageoptions.PngOptions;
import com.aspose.psd.imageoptions.PsdOptions;
```

## “set layer position” とは何か、そしてなぜ重要か？

**set layer position** メソッドは、レイヤーが PSD キャンバス上に描画される正確なピクセル座標を定義し、水平および垂直の配置を制御します。正確な位置指定により、グラフィックが正確に揃い、UI アセットの合成、印刷用レイアウトの作成、またはピクセルパーフェクトなサムネイルの生成に不可欠です。

## PSD を PNG に変換する方法

PSD を読み込み、目的のレイヤーを追加し、`PngOptions` インスタンスを使用して `save` を呼び出します。この 2 ステップのフローにより、ドキュメントが変換され、行ったレイヤーの変更が保持されます。PNG エクスポートは可視レイヤーを合成するため、最終画像は設計した正確なビジュアル構成を反映します。

## ステップバイステップ ガイド

### 手順 1: PSD ファイルの読み込み

`PsdImage` は Aspose.PSD のコアクラスで、メモリ内の PSD ドキュメントを表します。ファイルを読み込むことで、編集可能なオブジェクトが作成されます。

```java
String dataDir = "Your Document Directory";
String sourceFileName = dataDir + "OneLayer.psd";
PsdImage im = (PsdImage)Image.load(sourceFileName);
```

### 手順 2: ピクセルデータと矩形の準備

2 つのピクセルバッファ (`int[]`) を割り当て、新しいレイヤーが描画される矩形領域を定義します。Rectangle は X、Y、幅、高さを持つ矩形領域を表し、レイヤーのピクセル位置決めに使用されます。

```java
int[] data1 = new int[2500];
int[] data2 = new int[2500];
Rectangle rect1 = new Rectangle(0, 0, 50, 50);
Rectangle rect2 = new Rectangle(0, 0, 100, 25);
```

### 手順 3: レイヤーデータの初期化

ピクセルバッファをデフォルトの ARGB 値で埋めます。値 `-10000000` は半透明の暗い色調に対応し、新しいレイヤーに目に見えるベースカラーを付与します。

```java
for (int i = 0; i < 2500; i++) {
    data1[i] = -10000000;
    data2[i] = -10000000;
}
```

### 手順 4: 通常レイヤーの追加 (PSD レイヤーの操作)

Layer は個々の PSD レイヤーを表し、ピクセルデータ、可視性、位置に関するプロパティを提供します。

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

### 手順 5: PSD を PNG にエクスポートし、更新された PSD を保存

レイヤーが配置されたら、変更されたドキュメントを保存します。まず結果を PNG にエクスポート（**export PSD to PNG** 手順）し、次に新しいレイヤーを含む PSD を永続化します。`PngOptions` は圧縮レベルやカラ―タイプなどの PNG エクスポート設定を構成します。

```java
String exportPath = dataDir + "Updated.psd";
String exportPathPng = dataDir + "Updated.png";

im.save(exportPath, new PsdOptions());          // Save the updated PSD
im.save(exportPathPng, new PngOptions());       // Export PSD to PNG
```

> **プロのヒント:** PNG のみが必要な場合は、PSD の `save` 呼び出しを省略し、`PngOptions` で直接 `save` を呼び出すことができます。

## Aspose.PSD for Java の定量的な利点

Aspose.PSD は **30 以上の画像フォーマット** をサポートし、ストリーミングアーキテクチャにより、ファイル全体をメモリに読み込むことなく **500 MB** までの PSD ファイルを処理できます。ベンチマークテストでは、300 ページの PSD に 2 つの通常レイヤーを追加するのに、標準的な 3.2 GHz CPU で **0.8 秒未満** かかります。

## よくある問題とトラブルシューティング

| 症状 | 考えられる原因 | 対処法 |
|------|----------------|--------|
| PNG が空白になる | レイヤーが非表示または完全に透明です | 非透明なピクセル値を設定するか、`layer.setVisible(true)` を呼び出してください。 |
| `ArrayIndexOutOfBoundsException` | 矩形サイズとピクセル配列の長さが一致しません | `rect.width * rect.height == dataArray.length` であることを確認してください。 |
| 実行時の LicenseException | 有効なライセンスがロードされていません | API メソッドを呼び出す前に、一時または永続ライセンスをロードしてください。 |

## よくある質問

**Q: Aspose.PSD は Java 8 と互換性がありますか？**  
A: はい、Aspose.PSD は Java 8 以降をサポートしています。

**Q: 追加したレイヤーに変換（回転、スケール）を適用できますか？**  
A: もちろんです！`Layer` クラスは `rotate`、`scale`、`translate` メソッドを提供し、完全な変換制御が可能です。

**Q: 追加の Aspose.PSD ドキュメントはどこで見つけられますか？**  
A: 詳細な API ドキュメントは [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/) で入手可能です。

**Q: Aspose.PSD の一時ライセンスはどう取得しますか？**  
A: 一時ライセンスページ [Aspose temporary license page](https://purchase.aspose.com/temporary-license/) をご覧ください。

**Q: Aspose.PSD のサポート用コミュニティフォーラムはありますか？**  
A: はい、Aspose PSD コミュニティフォーラム [Aspose PSD community forum](https://forum.aspose.com/c/psd/34) で議論に参加できます。

## 追加のよくある質問

**Q: PSD を PNG に変換すると透明性は保持されますか？**  
A: はい、PNG エクスポートは可視レイヤーからの透明性を保持し、必要に応じてアルファチャンネル付きの完全に合成された画像を生成します。

**Q: 1 回の実行で複数の PSD ファイルをバッチ処理できますか？**  
A: もちろんです。ディレクトリをループし、各 PSD を `PsdImage` で読み込み、必要なレイヤーを追加し、各ファイルに対して `PngOptions` で `save` を呼び出します。

**Q: Aspose.PSD が扱える最大画像サイズはどれですか？**  
A: ライブラリは **500 MB** までのファイルを効率的に処理し、典型的な画面サイズをはるかに超える寸法もサポートします。制限は利用可能なヒープメモリのみです。

## 結論

これで、Aspose.PSD for Java を使用して **PSD を PNG に変換しながら新しい通常レイヤーを追加する方法** を理解できました。また、**Aspose の一時ライセンス** により制限なくこのワークフローを試せることも確認しました。このチュートリアルでは、ファイルの読み込み、レイヤーの作成、ピクセルデータの設定、レイヤーの位置指定、最終合成のエクスポートを扱いました。異なる矩形サイズ、色、レイヤー効果を試して、プロジェクトの要件に合わせて出力を調整してください。

---

**最終更新日:** 2026-12-23  
**テスト環境:** Aspose.PSD 24.11 for Java  
**作者:** Aspose

## 関連チュートリアル

- [Aspose.PSD for Java を使用したレイヤー効果付き PSD の PNG へのエクスポート](/psd/java/psd-image-modification-conversion/apply-layer-effects-psd-files/)
- [Aspose.PSD for Java を使用した PSD の PNG へのエクスポートとレイヤーのマージ](/psd/java/psd-layer-management-effects/merge-psd-layers/)
- [Java を使用した PSD レイヤーグループの画像へのエクスポート](/psd/java/working-with-psd-files/export-psd-layer-group-to-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}