---
date: 2026-12-06
description: Ismerje meg, hogyan fordíthatja meg a képet és konvertálhatja a PSD-t
  JPEG-re az Aspose.PSD for Java segítségével. Ez a lépésről‑lépésre útmutató azt
  is bemutatja, hogyan lehet a PSD rétegeket elforgatni Photoshop nélkül.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Kép forgatása 270 fokkal
og_description: Ismerje meg, hogyan fordíthatja meg a képet és konvertálhatja a PSD-t
  JPEG-re az Aspose.PSD for Java segítségével. Ez a lépésről‑lépésre útmutató azt
  is bemutatja, hogyan lehet a PSD rétegeket elforgatni Photoshop nélkül.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Hogyan fordítsuk meg a képet és konvertáljuk a PSD-t JPEG-re az Aspose.PSD
  használatával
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
title: Hogyan fordítsuk meg a képet és konvertáljuk a PSD-t JPEG-re az Aspose.PSD
  használatával
url: /hu/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan fordítsuk meg a képet és konvertáljuk a PSD-t JPEG-re az Aspose.PSD használatával

## Bevezetés

Ebben a **Java képfeldolgozó oktatóanyagban** megtanulja, hogyan **fordítsa meg a képet** miközben egy PSD fájlt JPEG-re konvertál, és a vásznat 270 fokkal elforgatja. Akár kötegelt feldolgozási csővezetéket, webes szerkesztőt vagy asztali segédprogramot épít, a könyvtár lehetővé teszi a PSD rétegek manipulálását Photoshop nélkül. Emellett láthatja, hogyan **forgassuk el a PSD rétegeket** és hajtsunk végre egy **flip image Java** műveletet egyetlen hívásban.

## Gyors válaszok
- **Melyik könyvtár kezeli a forgatást?** Aspose.PSD for Java  
- **Milyen forgatási szöget használ a példa?** 270 fok  
- **Forgathatom is a képet?** Igen – használja a `RotateFlipType` opciókat, például `Rotate90FlipX`  
- **Hogyan mentem az eredményt?** A példában JPEG-ként mentünk a `JpegOptions` segítségével  
- **Szükségem van licencre a termeléshez?** Érvényes Aspose.PSD licenc szükséges kereskedelmi felhasználáshoz  
- **Ingyenes próba:** [free trial](https://releases.aspose.com/)  

## Mi az a „rotate image 270 degrees”?

Egy kép 270 fokos forgatása azt jelenti, hogy a képet háromnegyed körrel (90 fokkal) forgatjuk az óramutató járásával megegyező irányba (vagy 90 fokkal az ellenkező irányba). Ez a tájolás gyakran visszaállítja az eredeti álló (portrait) elrendezést korábbi átalakítások után, és gyakran használják, amikor a képeket tájolásban (landscape) rögzítették, de álló módra kell megjeleníteni őket. Az eredmény egy helyesen orientált vizuális megjelenítés minőségromlás nélkül.

## Miért használjuk az Aspose.PSD-t ehhez a feladathoz?

Az Aspose.PSD **50+ bemeneti és kimeneti formátumot** támogat – köztük PSD, JPEG, PNG, BMP, GIF és TIFF – és akár **2 GB** méretű fájlokat is képes feldolgozni anélkül, hogy a teljes dokumentumot a memóriába töltené. Az API bármely Java futtatókörnyezeten (JDK 8+) működik, nem igényel natív Photoshop telepítést, és egyetlen `rotateFlip` hívással kezeli a forgatást és a tükrözést egy lépésben.

## Előfeltételek

Mielőtt elkezdené, győződjön meg róla, hogy rendelkezik:

- **Aspose.PSD for Java** könyvtárral telepítve. Letöltheti, és megtekintheti a **teljes API referenciát** [full API reference](https://reference.aspose.com/psd/java/).  
- Java fejlesztői környezettel (JDK 8 vagy újabb).  
- Egy mint PSD fájllal, amelyet forgatni szeretne. Frissítse a `sourceFile` változót a kódban a fájl helyes elérési útjára.  

## Csomagok importálása

Az `Image`, `RotateFlipType` és `JpegOptions` osztályok szükségesek a fájl betöltéséhez, átalakításához és mentéséhez.  

`Image` az a magosztály, amely egy PSD dokumentumot képvisel a memóriában.  
`RotateFlipType` felsorolja a támogatott forgatási és tükrözési műveleteket.  
`JpegOptions` a JPEG kimeneti beállításokat konfigurálja, például a minőséget.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Hogyan konvertáljuk a PSD-t JPEG-re a forgatás után?

Töltse be a forrás PSD-t, alkalmazzon egy 270‑fokos forgatást, majd azonnal mentse JPEG‑ként. Ez a háromlépéses folyamat tipikusan kevesebb, mint egy másodperc alatt lefut egy modern CPU‑n 10‑MP képek esetén, így ideális nagy áteresztőképességű kötegelt feladatokhoz. Csak a szükséges képadatokat dolgozza fel, így az memóriahasználat alacsony marad, és a kapott JPEG megőrzi a vizuális hűséget, miközben csökkenti a fájlméretet.

### 1. lépés: PSD fájl betöltése

`Image` az Aspose.PSD magosztálya, amely egyetlen PSD dokumentumot képvisel a memóriában. Példányosítása csak a fejlécinformációkat olvassa be, így alacsony a memóriahasználat.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### 2. lépés: Kép forgatása 270 fokkal

`rotateFlip` végrehajtja a megadott forgatást és opcionális tükrözést a képen. A `RotateFlipType.Rotate270FlipNone` 270 fokkal forgatja el a vásznat az óramutató járásával megegyező irányba, miközben a kép orientációja változatlan marad.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Pro tip:** Ha a képet vízszintesen vagy függőlegesen is tükrözni szeretné, válasszon másik `RotateFlipType` értéket, például `Rotate90FlipX` vagy `Rotate180FlipY`.

### 3. lépés: PSD konvertálása JPEG-re és mentése

`JpegOptions` meghatározza a JPEG‑specifikus paramétereket, például a tömörítési minőséget. A `save` metódus a transzformált képet a kívánt formátumban írja a lemezre.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

A `RotatedImage_out.jpg` fájl most már a 270 fokkal elforgatott eredeti PSD tartalmat tartalmazza, JPEG‑ként mentve.

## Miért fontos ez a fejlesztők számára

A **kép megfordítása** és a **PSD rétegek forgatása** programozott módon lehetővé teszi a drága asztali szoftverlicencek elkerülését, és teljesen automatizált csővezetékek kialakítását. Az Aspose.PSD több száz oldalas dokumentumot kevesebb, mint 2 másodperc alatt dolgoz fel egy tipikus szerveren, és memóriahatékony tervezése révén több ezer konverzió futtatható párhuzamosan GC‑nyomás nélkül.

## Gyakori problémák és megoldások

| Probléma | Megoldás |
|----------|----------|
| **A kép fejjel lefelé jelenik meg** | Ellenőrizze, hogy a `Rotate270FlipNone` opciót használta. 90 fokos óramutató járásával megegyező forgatáshoz használja a `Rotate90FlipNone` értéket. |
| **A kimeneti fájl sérült** | Győződjön meg arról, hogy a célmappa létezik, és rendelkezik írási jogosultsággal. |
| **Licenckivétel** | Telepítsen ideiglenes vagy állandó Aspose.PSD licencet a kép betöltése előtt a termelésben. |

## Gyakran ismételt kérdések

**Q:** Az Aspose.PSD kompatibilis különböző képtípusokkal?  
**A:** Igen, az Aspose.PSD támogatja a PSD, JPEG, PNG, BMP, GIF, TIFF és számos más raszteres formátumot.

**Q:** Alkalmazhatok egyedi forgatásokat, nem csak előre definiált tükrözéseket?  
**A:** Természetesen! Bár a `RotateFlipType` a gyakori szögeket biztosítja, több hívást láncolhat vagy transzformációs mátrixokat használhat tetszőleges szögekhez.

**Q:** Hogyan konvertáljam a forgatott PSD-t egy másik formátumba, például PNG‑re?  
**A:** Cserélje le a `JpegOptions`‑t `PngOptions`‑ra (vagy a megfelelő opciós osztályra) a `save` metódusban.

**Q:** Hol találok további támogatást vagy segítséget?  
**A:** Közösségi segítségért látogasson el az [Aspose.PSD Fórumra](https://forum.aspose.com/c/psd/34). További példákért böngészheti az Aspose.PSD Fórum beszélgetéseit is.

**Q:** Van ingyenes próba?  
**A:** Igen, felfedezheti az Aspose.PSD-t egy [free trial](https://releases.aspose.com/) segítségével.

**Q:** Hogyan szerezhetek ideiglenes licencet?  
**A:** Ha ideiglenes licencre van szüksége, azt a **temporary license** oldalon szerezheti be: [temporary license](https://purchase.aspose.com/temporary-license/).

---

**Utolsó frissítés:** 2026-12-06  
**Tesztelve a következővel:** Aspose.PSD for Java 24.12  
**Szerző:** Aspose  

## Kapcsolódó oktatóanyagok

- [PSD konvertálása raszteres képformátumokra Aspose.PSD for Java segítségével](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [PSD konvertálása PNG-re és rétegek forgatása PSD fájlokban Java használatával](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Hogyan forgassuk el a képet Java-ban az Aspose.PSD segítségével](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}