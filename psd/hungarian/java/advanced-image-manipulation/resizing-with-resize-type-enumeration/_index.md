---
date: 2026-12-18
description: Tanulja meg, hogyan méretezhet képet Java-ban az Aspose.PSD for Java
  segítségével. Ez a lépésről‑lépésre útmutató bemutatja a Resize Type Enumeration-t,
  a magas minőségű képméretezést, és azt, hogyan konvertálhatja a PSD-t JPEG-be.
keywords:
- resize image java
- resize without quality loss
- set image resolution
- image manipulation java
- how to resize image java
lastmod: 2026-12-18
linktitle: Átméretezés a Resize Type Enumeration segítségével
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
title: Hogyan méretezzük át a képet Java-ban a Resize Type Enumeration segítségével
url: /hu/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan méretezzünk képet Java-ban a Resize Type Enumeration használatával

## Bevezetés

Ha hatékonyan szeretnél **how to resize image java** fájlokat kezelni egy Java projektben, az Aspose.PSD for Java tiszta, nagy teljesítményű API-t biztosít. Ebben az útmutatóban végigvezetünk a PSD betöltésén, a **Resize Type Enumeration** alkalmazásán a magas minőségű képméretezéshez, és végül a **convert PSD to JPEG** lépésen. Akár asztali szerkesztőt, akár automatizált szerveroldali folyamatot építesz, ezek a lépések néhány kódsorral lehetővé teszik a méretek, a minőség és a formátum vezérlését.

## Gyors válaszok
- **Melyik könyvtár kezeli a resize image java-t?** Aspose.PSD for Java.  
- **Melyik resize típus biztosítja a legjobb minőséget?** `ResizeType.LanczosResample`.  
- **Átalakíthatom a PSD-t JPEG-re a méretezés után?** Igen – egyszerűen mentse a `JpegOptions` használatával.  
- **Szükség van licencre a termeléshez?** Érvényes Aspose.PSD licenc szükséges a termelési használathoz.  
- **Ez a megközelítés alkalmas nagy mennyiségű feldolgozásra?** Teljes mértékben; az API **2 GB**-ig terjedő fájlokat dolgoz fel anélkül, hogy a teljes dokumentumot a memóriába töltené.

## Hogyan méretezzünk képet Java-ban a Resize Type Enumeration használatával?

Töltsd be a PSD-t, válaszd a LanczosResample algoritmust, add meg a cél szélességet és magasságot, majd hívd a `image.resize` metódust. Ez az egy soros hívás magas minőségű újramintavételezést végez, miközben alacsony memóriahasználatot tart, általában egy 2000 × 1500 képet **120 ms** alatt fejez be egy standard szerver‑osztályú CPU-n.

## Mi az a “how to resize image” Java-ban?

**How to resize image** arra utal, hogy programozott módon megváltoztatjuk egy kép pixelméreteit a vizuális hűség megőrzése mellett. Az Aspose.PSD `resize` metódusa a `ResizeType` felsorolással együtt pontos vezérlést biztosít a skálázási algoritmusok felett, lehetővé téve a fejlesztők számára a minőség fenntartását a különböző forrásfájlok és célméretek széles skáláján.

## Miért használjuk a Resize Type Enumeration-t?

`ResizeType` lehetővé teszi a resampling algoritmus kiválasztását, amely a legjobban egyensúlyozza a sebességet és a vizuális minőséget. A legtöbb esetben a **LanczosResample** éles eredményeket nyújt mérsékelt teljesítményköltséggel, egy 2000 × 1500 képet 120 ms alatt dolgoz fel egy tipikus szerver‑osztályú CPU-n, miközben a szélek részletei megmaradnak. Az API **50+** bemeneti és kimeneti formátumot támogat, és több száz oldalas dokumentumokat is kezel anélkül, hogy a teljes fájlt a memóriába töltené.

## Előfeltételek

1. **Java Fejlesztői környezet** – JDK 8 vagy újabb telepítve és konfigurálva.  
2. **Aspose.PSD könyvtár** – Töltsd le a legújabb JAR-t a [website](https://releases.aspose.com/psd/java/) oldalról.  
3. **Minta PSD fájl** – Használd a [sample.psd](Your Document Directory/sample.psd) fájlt, amely az SDK-val együtt kerül a gyakorlati teszteléshez.

## Csomagok importálása

`Image` az alap osztály minden kép típushoz az Aspose.PSD-ben. Add hozzá a szükséges importokat a Java forrásfájlodhoz:

```java
import com.aspose.psd.Image;
import com.aspose.psd.ResizeType;

import com.aspose.psd.imageoptions.JpegOptions;
```

Kísérletezhetsz a [sample.psd](Your Document Directory/sample.psd) fájllal, amely az SDK-val együtt érkezik.

## 1. lépés: Kép betöltése

### Definíció horgony
`RasterImage` osztály az Aspose.PSD központi objektuma, amely egy raszteres képet képvisel, amely PSD fájlból lett betöltve.

Töltsd be a PSD-t egy `RasterImage` példányba, hogy manipulálni tudd a pixeleket:

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

// Load an existing image into an instance of RasterImage class
Image image = Image.load(sourceFile);
```

## 2. lépés: Kép átméretezése

`image.resize(width, height, resizeType)` átméretezi a képet a megadott méretekre a kiválasztott algoritmus használatával.

Most méretezd át a betöltött képet a **Resize Type Enumeration** segítségével. Ebben a példában a Lanczos Resample módszert használjuk, amely ideális, ha **how to resize image** magas minőségben:

```java
image.resize(300, 300, ResizeType.LanczosResample);
```

## 3. lépés: Átméretezett kép mentése

`image.save(path, options)` a megadott opciók által definiált formátumban írja a képet a lemezre.

Az átméretezés után mentsd el a képet a megadott méretekkel és a kiválasztott resize típussal. Itt bemutatjuk a **convert psd to jpeg** folyamatot is, a végeredményt JPEG fájlként mentve:

```java
String destName = dataDir + "ResizingwithResizeTypeEnumeration_out.jpg";
image.save(destName, new JpegOptions());
```

## Gyakori problémák és megoldások

- **A kép elmosódottnak tűnik a méretezés után** – Próbálj ki egy másik `ResizeType`-ot, például `Bicubic` vagy `NearestNeighbour`, hogy megtudd, melyik adja a legjobb vizuális eredményt a konkrét képedhez.  
- **OutOfMemoryError nagy PSD fájloknál** – Dolgozd fel a képet kisebb darabokban, vagy növeld a JVM heap méretét (`-Xmx` flag). Az Aspose.PSD képes **2 GB**-ig terjedő fájlok kezelésére anélkül, hogy a teljes dokumentumot a memóriába töltené.

## Gyakran Ismételt Kérdések

### Q1: Az Aspose.PSD for Java alkalmas kis és nagy léptékű projektekre egyaránt?

A1: Teljes mértékben! Az Aspose.PSD for Java úgy lett tervezve, hogy minden méretű projektet kiszolgáljon, skálázhatóságot és hatékonyságot biztosítva.

### Q2: Használhatok másik resize típust a Lanczos Resample helyett?

A2: Igen, az Aspose.PSD for Java különféle resize típusokat kínál, például **NearestNeighbour**, **Bicubic**, és továbbiakat. Tekintsd meg az API dokumentációt a teljes listáért.

### Q3: Hol találok további támogatást az Aspose.PSD for Java-hoz?

A3: Bármilyen kérdés vagy segítség esetén látogasd meg az [Aspose.PSD fórumot](https://forum.aspose.com/c/psd/34).

### Q4: Van ingyenes próba a Aspose.PSD for Java-hoz?

A4: Igen, elérhető egy **free trial version** [free trial version](https://releases.aspose.com/).

### Q5: Hogyan szerezhetek ideiglenes licencet az Aspose.PSD for Java-hoz?

A5: Ideiglenes licenc megszerzéséhez látogasd meg a **temporary license page** [temporary license page](https://purchase.aspose.com/temporary-license/).

## Gyakran Ismételt Kérdések

**Q: Hogyan konvertálhatok programozott módon egy PSD fájlt JPEG-re méretezés nélkül?**  
A: Töltsd be a PSD-t a `Image.load` segítségével, majd hívd a `image.save("output.jpg", new JpegOptions());` metódust.

**Q: Lehetséges megőrizni az eredeti DPI-t a méretezés során?**  
A: Igen, a `Resolution` tulajdonságot beállíthatod az `Image` objektumon a mentés előtt.

**Q: Láncolhatok több méretezési műveletet?**  
A: Bár többször is meghívhatod a `resize`-t, hatékonyabb egyszer kiszámolni a végső méreteket és egyszer átméretezni.

---

**Utoljára frissítve:** 2026-12-18  
**Tesztelve a következővel:** Aspose.PSD for Java 24.12  
**Szerző:** Aspose  

## Kapcsolódó útmutatók

- [Egyszerű átméretezés az Aspose.PSD-vel – Java képmódosító könyvtár](/psd/java/basic-image-operations/simple-resizing/)
- [Magas minőségű képméretezés Bicubic Resamplerrel az Aspose.PSD for Java-ban](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)
- [Hogyan konvertáljunk PSD-t PNG-re és méretezzünk arányosan az Aspose.PSD for Java-val](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}