---
date: 2026-12-06
description: Java용 Aspose.PSD를 사용하여 이미지 뒤집기 및 PSD를 JPEG로 변환하는 방법을 배웁니다. 이 단계별 가이드는
  Photoshop 없이 PSD 레이어를 회전하는 방법도 보여줍니다.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: 이미지 270도 회전
og_description: Java용 Aspose.PSD를 사용하여 이미지 뒤집기 및 PSD를 JPEG로 변환하는 방법을 배웁니다. 이 가이드는
  Photoshop 없이 PSD 레이어를 회전하는 방법도 보여줍니다.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Aspose.PSD를 사용하여 이미지 뒤집기 및 PSD를 JPEG로 변환하는 방법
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
title: Aspose.PSD를 사용하여 이미지 뒤집기 및 PSD를 JPEG로 변환하는 방법
url: /ko/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.PSD를 사용하여 이미지 뒤집기 및 PSD를 JPEG로 변환하는 방법

## 소개

이 **Java 이미지‑처리 튜토리얼**에서는 PSD 파일을 JPEG로 변환하면서 이미지를 **뒤집기**하고 캔버스를 270 도 회전하는 방법을 배웁니다. 배치‑처리 파이프라인, 웹‑기반 편집기, 데스크톱 유틸리티를 구축하든, 이 라이브러리를 사용하면 포토샵 없이도 PSD 레이어를 조작할 수 있습니다. 또한 **PSD 레이어 회전**과 **flip image Java** 작업을 한 번에 수행하는 방법도 확인할 수 있습니다.

## 빠른 답변
- **어떤 라이브러리가 회전을 처리합니까?** Aspose.PSD for Java  
- **예제에서 사용하는 회전 각도는?** 270 도  
- **이미지를 뒤집을 수도 있나요?** 예 – `RotateFlipType` 옵션 중 `Rotate90FlipX` 등을 사용하세요  
- **결과는 어떻게 저장합니까?** 예제에서는 `JpegOptions`를 사용해 JPEG로 저장합니다  
- **상용 환경에 라이선스가 필요합니까?** 상업적 사용을 위해서는 유효한 Aspose.PSD 라이선스가 필요합니다  
- **무료 체험:** [free trial](https://releases.aspose.com/)  

## “이미지 270도 회전”이란?

이미지를 270도 회전한다는 것은 시계 방향으로 전체 원의 3/4을 돌리거나(또는 반시계 방향으로 90도) 하는 것을 의미합니다. 이 회전은 이전 변환 후 원래의 세로 레이아웃을 복원하는 데 자주 사용되며, 가로 모드로 촬영된 이미지를 세로로 표시해야 할 때 일반적으로 활용됩니다. 결과는 품질 손실 없이 올바르게 방향이 맞춰진 시각적 이미지가 됩니다.

## 이 작업에 Aspose.PSD를 사용하는 이유

Aspose.PSD는 **50개 이상의 입력 및 출력 형식**—PSD, JPEG, PNG, BMP, GIF, TIFF 등을 포함—을 지원하며, **2 GB**까지의 파일을 전체 문서를 메모리에 로드하지 않고 처리할 수 있습니다. API는 모든 Java 런타임(JDK 8 이상)에서 동작하고, 네이티브 포토샵 설치가 필요 없으며, 회전과 뒤집기를 한 번에 처리하는 `rotateFlip` 호출을 제공합니다.

## 전제 조건

시작하기 전에 다음이 설치되어 있는지 확인하세요:

- **Aspose.PSD for Java** 라이브러리. 다운로드 및 **전체 API 참조**는 [full API reference](https://reference.aspose.com/psd/java/)에서 확인할 수 있습니다.  
- Java 개발 환경(JDK 8 이상).  
- 회전하려는 샘플 PSD 파일. 코드의 `sourceFile` 변수를 파일 경로에 맞게 업데이트하세요.  

## 패키지 가져오기

파일을 로드하고 변환하며 저장하기 위해 `Image`, `RotateFlipType`, `JpegOptions` 클래스가 필요합니다.  

`Image`는 메모리 내 PSD 문서를 나타내는 핵심 클래스입니다.  
`RotateFlipType`은 지원되는 회전 및 뒤집기 작업을 열거합니다.  
`JpegOptions`는 품질 등 JPEG 출력 설정을 구성합니다.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## 회전 후 PSD를 JPEG로 변환하는 방법

소스 PSD를 로드하고 270도 회전을 적용한 뒤 즉시 JPEG로 저장합니다. 이 3단계 흐름은 일반적인 10 MP 이미지의 경우 현대 CPU에서 1초 미만에 실행되어 고처리량 배치 작업에 이상적입니다. 필요한 이미지 데이터만 처리하므로 메모리 사용량이 낮고, 결과 JPEG는 파일 크기를 줄이면서 시각적 충실도를 유지합니다.

### 단계 1: PSD 파일 로드

`Image`는 Aspose.PSD의 핵심 클래스이며, 메모리 내 단일 PSD 문서를 나타냅니다. 인스턴스를 생성하면 헤더 정보만 읽어 메모리 사용량을 최소화합니다.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### 단계 2: 이미지 270 도 회전

`rotateFlip`은 지정된 회전 및 선택적 뒤집기를 이미지에 적용합니다. `RotateFlipType.Rotate270FlipNone`은 캔버스를 시계 방향으로 270도 회전시키고 이미지 방향은 그대로 유지합니다.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **프로 팁:** 이미지를 수평 또는 수직으로 뒤집어야 하는 경우 `RotateFlipType.Rotate90FlipX` 또는 `RotateFlipType.Rotate180FlipY`와 같은 다른 옵션을 선택하세요.

### 단계 3: PSD를 JPEG로 변환하고 저장

`JpegOptions`는 압축 품질 등 JPEG 전용 매개변수를 정의합니다. `save` 메서드는 변환된 이미지를 원하는 형식으로 디스크에 기록합니다.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

파일 `RotatedImage_out.jpg`에는 원본 PSD 내용이 270 도 회전된 후 JPEG로 저장된 결과가 들어 있습니다.

## 개발자에게 중요한 이유

프로그램matically **이미지 뒤집기**와 **PSD 레이어 회전**을 수행하면 비용이 많이 드는 데스크톱 소프트웨어 라이선스가 필요 없으며 완전 자동화된 파이프라인을 구현할 수 있습니다. Aspose.PSD는 수백 페이지 문서를 일반 서버에서 2 초 이하로 처리하며, 메모리 효율적인 설계 덕분에 수천 개의 변환을 병렬로 실행해도 GC 압박을 크게 받지 않습니다.

## 일반적인 문제 및 해결책

| Issue | Solution |
|-------|----------|
| **이미지가 뒤집혀 보임** | `Rotate270FlipNone`을 사용했는지 확인하세요. 시계 방향 90도 회전은 `Rotate90FlipNone`을 사용합니다. |
| **출력 파일이 손상됨** | 대상 폴더가 존재하고 쓰기 권한이 있는지 확인하세요. |
| **라이선스 예외** | 프로덕션에서 이미지를 로드하기 전에 임시 또는 영구 Aspose.PSD 라이선스를 설치하세요. |

## 자주 묻는 질문

**Q: Aspose.PSD는 다양한 이미지 형식을 지원합니까?**  
A: 예, Aspose.PSD는 PSD, JPEG, PNG, BMP, GIF, TIFF 등 많은 래스터 형식을 지원합니다.

**Q: 미리 정의된 뒤집기 외에 사용자 정의 회전을 적용할 수 있나요?**  
A: 물론입니다! `RotateFlipType`이 일반 각도를 제공하지만, 여러 호출을 체인하거나 변환 행렬을 사용해 임의 각도를 적용할 수 있습니다.

**Q: 회전된 PSD를 PNG와 같은 다른 형식으로 변환하려면 어떻게 해야 하나요?**  
A: `save` 메서드에서 `JpegOptions` 대신 `PngOptions`(또는 해당 옵션 클래스)를 사용하면 됩니다.

**Q: 추가 지원이나 도움을 어디서 받을 수 있나요?**  
A: 커뮤니티 도움을 위해 [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34)을 방문하세요. Aspose.PSD 포럼에서 더 많은 예제를 찾아볼 수 있습니다.

**Q: 무료 체험 버전이 있나요?**  
A: 예, [free trial](https://releases.aspose.com/)을 통해 Aspose.PSD를 체험할 수 있습니다.

**Q: 임시 라이선스는 어떻게 얻나요?**  
A: 임시 라이선스가 필요하면 **임시 라이선스** 페이지에서 받을 수 있습니다: [temporary license](https://purchase.aspose.com/temporary-license/).

---

**마지막 업데이트:** 2026-12-06  
**테스트 환경:** Aspose.PSD for Java 24.12  
**작성자:** Aspose  

## 관련 튜토리얼

- [Convert PSD to Raster Image Formats with Aspose.PSD for Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Convert PSD to PNG and Rotate Layers in PSD Files using Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [How to Rotate Image in Java with Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}