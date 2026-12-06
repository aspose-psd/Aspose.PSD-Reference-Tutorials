---
date: 2026-12-06
description: Java 用 Aspose.PSD を使用して画像を反転し、PSD を JPEG に変換する方法を学びます。このステップバイステップガイドでは、Photoshop
  を使用せずに PSD レイヤーを回転させる方法も紹介しています。
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: 画像を 270 度回転
og_description: Java 用 Aspose.PSD を使用して画像を反転し、PSD を JPEG に変換する方法を学びます。このステップバイステップガイドでは、Photoshop
  を使用せずに PSD レイヤーを回転させる方法も紹介しています。
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Aspose.PSD を使用して画像を反転し、PSD を JPEG に変換する方法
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
title: Aspose.PSD を使用して画像を反転し、PSD を JPEG に変換する方法
url: /ja/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.PSD を使用した画像の反転と PSD の JPEG への変換方法

## はじめに

この **Java 画像処理チュートリアル** では、PSD ファイルを JPEG に変換しながら **画像を反転** し、キャンバスを 270 度回転させる方法を学びます。バッチ処理パイプライン、Web ベースのエディタ、デスクトップユーティリティのいずれを構築していても、このライブラリを使用すれば Photoshop を使わずに PSD レイヤーを操作できます。また、**PSD レイヤーの回転** と **Java での画像反転** を一度の呼び出しで実行する方法も紹介します。

## クイック回答
- **回転を処理するライブラリは何ですか？** Aspose.PSD for Java  
- **例で使用されている回転角度は？** 270 度  
- **画像も反転できますか？** はい – `RotateFlipType` の `Rotate90FlipX` などのオプションを使用します  
- **結果はどのように保存しますか？** 例では `JpegOptions` を使用して JPEG として保存します  
- **本番環境でライセンスが必要ですか？** 商用利用には有効な Aspose.PSD ライセンスが必要です  
- **無料トライアル:** [free trial](https://releases.aspose.com/)  

## 「画像を 270 度回転」とは？

画像を 270 度回転させるということは、画像を時計回りに 3/4 回転（または反時計回りに 90 度）させることを意味します。この向きは、以前の変換後に元の縦向きレイアウトを復元することが多く、横向きで撮影された画像を縦向きで表示する必要がある場合に一般的に使用されます。結果として、品質の低下なしに正しい向きのビジュアルが得られます。

## このタスクに Aspose.PSD を使用する理由

Aspose.PSD は **50 以上の入力および出力フォーマット**（PSD、JPEG、PNG、BMP、GIF、TIFF など）をサポートし、**2 GB** までのファイルをドキュメント全体をメモリに読み込まずに処理できます。API は任意の Java ランタイム（JDK 8 以上）で動作し、ネイティブの Photoshop のインストールは不要です。また、`rotateFlip` の単一呼び出しで回転と反転の両方を一度に処理できます。

## 前提条件

- **Aspose.PSD for Java** ライブラリがインストールされていること。ダウンロードして **完全な API リファレンス** を確認できます [full API reference](https://reference.aspose.com/psd/java/)。  
- Java 開発環境（JDK 8 以上）。  
- 回転させたいサンプル PSD ファイル。コード内の `sourceFile` 変数をファイルの正しいパスに更新してください。  

## パッケージのインポート

`Image`、`RotateFlipType`、`JpegOptions` クラスは、ファイルの読み込み、変換、保存に必要です。

`Image` はメモリ内の PSD ドキュメントを表すコアクラスです。  
`RotateFlipType` はサポートされている回転および反転操作を列挙します。  
`JpegOptions` は品質などの JPEG 出力設定を構成します。  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## 回転後に PSD を JPEG に変換する方法

ソース PSD を読み込み、270 度回転を適用し、すぐに JPEG として保存します。この 3 ステップのフローは、最新の CPU 上で典型的な 10 MP 画像の場合、1 秒未満で完了し、高スループットのバッチジョブに最適です。必要な画像データのみを処理することでメモリ使用量を抑え、生成された JPEG は視覚的忠実度を保ちつつファイルサイズを削減します。

### 手順 1: PSD ファイルを読み込む

`Image` は Aspose.PSD のコアクラスで、メモリ内の単一 PSD ドキュメントを表します。インスタンス化するとヘッダー情報のみを読み込み、メモリ使用量を抑えます。

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### 手順 2: 画像を 270 度回転する

`rotateFlip` は画像に対して指定された回転とオプションの反転を実行します。`RotateFlipType.Rotate270FlipNone` はキャンバスを時計回りに 270 度回転させ、画像の向きは変更しません。

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **プロのコツ:** 画像を水平または垂直に反転する必要がある場合は、`Rotate90FlipX` や `Rotate180FlipY` などの別の `RotateFlipType` を選択してください。

### 手順 3: PSD を JPEG に変換して保存

`JpegOptions` は圧縮品質などの JPEG 固有のパラメータを定義します。`save` メソッドは変換された画像を指定された形式でディスクに書き込みます。

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

ファイル `RotatedImage_out.jpg` には、元の PSD コンテンツが 270 度回転され、JPEG として保存されたものが含まれます。

## 開発者にとっての重要性

プログラムで **画像を反転** し **PSD レイヤーを回転** できることで、高価なデスクトップソフトウェアのライセンスが不要になり、完全に自動化されたパイプラインが実現します。Aspose.PSD は典型的なサーバー上で数百ページのドキュメントを 2 秒未満で処理でき、メモリ効率の高い設計により、GC の負荷に悩まされることなく数千件の変換を並列で実行できます。

## よくある問題と解決策

| Issue | Solution |
|-------|----------|
| **画像が上下逆になる** | `Rotate270FlipNone` を使用したか確認してください。時計回りに 90 度回転する場合は `Rotate90FlipNone` を使用します。 |
| **出力ファイルが破損している** | 宛先フォルダーが存在し、書き込み権限があることを確認してください。 |
| **ライセンス例外** | 本番環境で画像を読み込む前に、一時的または永続的な Aspose.PSD ライセンスをインストールしてください。 |

## よくある質問

**Q: Aspose.PSD はさまざまな画像フォーマットに対応していますか？**  
A: はい、Aspose.PSD は PSD、JPEG、PNG、BMP、GIF、TIFF など多数のラスターフォーマットをサポートしています。

**Q: 事前定義されたフリップだけでなく、カスタム回転を適用できますか？**  
A: もちろんです！`RotateFlipType` は一般的な角度を提供しますが、複数の呼び出しをチェーンしたり、変換行列を使用して任意の角度を実現できます。

**Q: 回転した PSD を別のフォーマット（例: PNG）に変換するにはどうすればよいですか？**  
A: `save` メソッドで `JpegOptions` を `PngOptions`（または適切なオプションクラス）に置き換えてください。

**Q: 追加のサポートや支援はどこで得られますか？**  
A: コミュニティの支援は [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34) をご覧ください。Aspose.PSD フォーラムでさらに多くの例を探すこともできます。

**Q: 無料トライアルは利用できますか？**  
A: はい、[free trial](https://releases.aspose.com/) で Aspose.PSD をお試しいただけます。

**Q: 一時ライセンスはどのように取得できますか？**  
A: 一時ライセンスが必要な場合は、**temporary license** ページから取得できます: [temporary license](https://purchase.aspose.com/temporary-license/).

**最終更新日:** 2026-12-06  
**テスト環境:** Aspose.PSD for Java 24.12  
**作者:** Aspose  

## 関連チュートリアル

- [Aspose.PSD for Java を使用した PSD のラスタ画像フォーマットへの変換](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Java を使用した PSD を PNG に変換し、PSD ファイル内のレイヤーを回転](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Aspose.PSD を使用した Java での画像回転方法](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}