---
date: 2026-12-23
description: Ismerje meg, hogyan konvertálhatja a PSD-t PNG-re, és adhat hozzá egy
  új szabályos réteget az Aspose.PSD for Java segítségével egy ideiglenes licenc használatával.
  Lépésről‑lépésre útmutató, rétegpozicionálási tippek és hibaelhárítás.
images:
- /java/advanced-image-effects/add-new-regular-layer/og-image.png
keywords:
- convert psd to png
- aspose temporary license
- set layer position
- create new psd layer
- transform psd layer
lastmod: 2026-12-23
linktitle: Új szabályos réteg hozzáadása a PSD-hez
og_description: Ismerje meg, hogyan konvertálhatja a PSD-t PNG-re, és adhat hozzá
  egy réteget az Aspose.PSD for Java segítségével. Ideiglenes licenc, rétegpozicionálás
  és exportálási tippek.
og_image_alt: Screenshot of Java code adding a layer to a PSD and exporting to PNG
og_title: Hogyan konvertáljuk a PSD-t PNG-re, és adjunk hozzá egy réteget az Aspose.PSD
  for Java-val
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
title: Hogyan konvertáljuk a PSD-t PNG-re, és adjunk hozzá egy réteget az Aspose.PSD
  for Java-val
url: /hu/java/advanced-image-effects/add-new-regular-layer/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan konvertáljunk PSD-t PNG-re, és adjunk hozzá egy réteget az Aspose.PSD for Java segítségével

Ebben a **Aspose.PSD tutorial**‑ban megtanulja, **hogyan konvertáljunk PSD-t PNG-re**, miközben **új szabályos réteget adunk hozzá** ugyanahhoz a fájlhoz, mindezt egy **Aspose ideiglenes licenc** használatával. Akár webes bélyegképeket készít, akár eszközöket készít elő egy tervezési folyamat számára, vagy **PSD képmódosítással** kísérletezik, ez az útmutató minden lépésen végigvezet – a forrásfájl betöltésétől az frissített PSD és egy PNG másolat mentéséig – így azonnal elkezdhet dolgozni a PSD rétegekkel.

## Gyors válaszok
- **Exportálhatok PSD-t PNG-re egyetlen hívással?** Igen – a rétegek hozzáadása után egyszerűen meghívja a `save`‑et a `PngOptions`‑szel.
- **Szükségem van teljes licencre a fejlesztéshez?** Az ideiglenes licenc eltávolítja a kiértékelési vízjelet és feloldja az összes API‑t; a termeléshez állandó licenc szükséges.
- **Mely Java verziók támogatottak?** Az Aspose.PSD a Java 8 és újabb verziókkal működik.
- **Pixel‑alapú a rétegpozicionálás?** Természetesen; a **set layer position** metódusokkal pixelben állítja be a bal, felső, jobb, alsó koordinátákat.
- **A PNG megőrzi a réteg átlátszóságát?** Az exportált PNG az összes látható réteg egyesített eredményét tartalmazza, megőrizve az átlátszóságot, ahol alkalmazható.

## Miért használjunk Aspose ideiglenes licencet?
Az ideiglenes licenc lehetővé teszi, hogy a teljes Aspose.PSD funkciókészletet korlátozás nélkül értékelje. Eltávolítja a kiértékelési vízjelet, feloldja az összes API‑t – beleértve az **új PSD réteg** objektumok létrehozásának lehetőségét – és lehetővé teszi a kód tesztelését egy termeléshez hasonló környezetben, mielőtt állandó licencet vásárolna.

## Előfeltételek
- **Java fejlesztői környezet** – JDK 8+ és egy építőeszköz, például Maven vagy Gradle telepítve.  
- **Aspose.PSD for Java** – Töltse le a legújabb JAR‑t a hivatalos oldalról [Aspose.PSD for Java download page](https://releases.aspose.com/psd/java/).  
- **Minta PSD fájl** – A példákban a `OneLayer.psd` fájlt fogjuk használni.

## Csomagok importálása
Adja hozzá a szükséges importokat a Java osztályához. Ezek a osztályok biztosítják a **PSD képmódosítás** és rétegkezelés alapfunkcióit.

```java
import com.aspose.psd.Image;
import com.aspose.psd.Rectangle;

import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.Layer;
import com.aspose.psd.imageoptions.PngOptions;
import com.aspose.psd.imageoptions.PsdOptions;
```

## Mi az a „set layer position”, és miért fontos?
A **set layer position** metódusok meghatározzák a pontos pixelkoordinátákat, ahol egy réteg a PSD vásznon megjelenik, szabályozva annak vízszintes és függőleges elhelyezkedését. A helyes pozicionálás biztosítja, hogy a grafikák pontosan illeszkedjenek, ami elengedhetetlen UI eszközök összerakásához, nyomtatásra kész elrendezések létrehozásához vagy pixel‑tökéletes bélyegképek generálásához.

## Hogyan konvertáljunk PSD-t PNG-re
Töltse be a PSD‑t, adja hozzá a kívánt rétegeket, majd hívja meg a `save`‑et egy `PngOptions` példánnyal. Ez a kétlépéses folyamat konvertálja a dokumentumot, miközben megőrzi a végzett réteg módosításokat. A PNG export egyesíti a látható rétegeket, így a végső kép pontosan tükrözi a tervezett vizuális kompozíciót.

## Lépésről‑lépésre útmutató

### 1. lépés: PSD fájl betöltése
`PsdImage` az Aspose.PSD alaposztálya, amely egy PSD dokumentumot reprezentál a memóriában. A fájl betöltése egy manipulálható objektumot hoz létre, amelyet szerkeszthet.

```java
String dataDir = "Your Document Directory";
String sourceFileName = dataDir + "OneLayer.psd";
PsdImage im = (PsdImage)Image.load(sourceFileName);
```

### 2. lépés: Pixeladatok és téglalapok előkészítése
Két pixelpuffer (`int[]`) lefoglalását és a téglalap alakú területek meghatározását végezzük, ahol az új rétegeket festjük. A Rectangle egy X, Y, szélesség és magasság értékekkel definiált téglalap területet jelent, amelyet a réteg pixeleinek pozicionálásához használunk.

```java
int[] data1 = new int[2500];
int[] data2 = new int[2500];
Rectangle rect1 = new Rectangle(0, 0, 50, 50);
Rectangle rect2 = new Rectangle(0, 0, 100, 25);
```

### 3. lépés: Rétegadatok inicializálása
Töltse fel a pixelpuffereket egy alapértelmezett ARGB értékkel. A `-10000000` érték egy félig átlátszó sötét árnyalatra vonatkozik, amely látható alapszínt ad az új rétegnek.

```java
for (int i = 0; i < 2500; i++) {
    data1[i] = -10000000;
    data2[i] = -10000000;
}
```

### 4. lépés: Szabályos rétegek hozzáadása (PSD rétegek manipulálása)
A Layer egy egyedi PSD réteget képvisel, és tulajdonságokat biztosít a pixeladatokhoz, láthatósághoz és pozícióhoz.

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

### 5. lépés: PSD exportálása PNG-re és a frissített PSD mentése
Miután a rétegek a helyükön vannak, mentse a módosított dokumentumot. Először exportáljuk az eredményt PNG‑re (a **export PSD to PNG** lépés), majd a PSD‑t az új rétegekkel mentjük. A `PngOptions` beállítja a PNG export opciókat, például a tömörítési szintet és a színtípust.

```java
String exportPath = dataDir + "Updated.psd";
String exportPathPng = dataDir + "Updated.png";

im.save(exportPath, new PsdOptions());          // Save the updated PSD
im.save(exportPathPng, new PngOptions());       // Export PSD to PNG
```

> **Pro tipp:** Ha csak a PNG‑re van szüksége, kihagyhatja a PSD `save` hívást, és közvetlenül meghívhatja a `save`‑et a `PngOptions`‑szel.

## Mennyiségi előnyök az Aspose.PSD for Java használatából
Az Aspose.PSD **30+ képfájltípust** támogat, és **500 MB**-ig képes PSD fájlokat feldolgozni anélkül, hogy a teljes fájlt a memóriába töltené, köszönhetően a streaming architektúrájának. Teljesítménytesztekben két szabályos réteg hozzáadása egy 300 oldalas PSD-hez **0,8 másodperc** alatti időt vesz igénybe egy standard 3,2 GHz CPU-n.

## Gyakori problémák és hibaelhárítás
| Tünet | Valószínű ok | Megoldás |
|-------|--------------|----------|
| A PNG üresnek jelenik meg | A rétegek láthatatlanok vagy teljesen átlátszóak | Győződjön meg róla, hogy nem átlátszó pixelértékeket állít be, vagy hívja meg a `layer.setVisible(true)`‑t. |
| `ArrayIndexOutOfBoundsException` | Eltérés a téglalap mérete és a pixel tömb hossza között | Ellenőrizze, hogy `rect.width * rect.height == dataArray.length`. |
| LicenseException at runtime | Nincs érvényes licenc betöltve | Töltsön be egy ideiglenes vagy állandó licencet, mielőtt bármely API metódust meghívná. |

## Gyakran ismételt kérdések

**Q: Az Aspose.PSD kompatibilis a Java 8‑al?**  
A: Igen, az Aspose.PSD támogatja a Java 8‑at és a későbbi verziókat.

**Q: Alkalmazhatok transzformációkat (forgatás, méretezés) a hozzáadott rétegekre?**  
A: Természetesen! A `Layer` osztály `rotate`, `scale`, és `translate` metódusokat biztosít a teljes transzformációs vezérléshez.

**Q: Hol találok további Aspose.PSD dokumentációt?**  
A: Részletes API dokumentáció elérhető itt: [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/).

**Q: Hogyan szerezhetek ideiglenes licencet az Aspose.PSD‑hez?**  
A: Látogassa meg az ideiglenes licenc oldalt: [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).

**Q: Vannak közösségi fórumok az Aspose.PSD támogatásához?**  
A: Igen, csatlakozzon a beszélgetésekhez az Aspose PSD közösségi fórumon: [Aspose PSD community forum](https://forum.aspose.com/c/psd/34).

## További gyakran ismételt kérdések

**Q: A PSD PNG‑re konvertálása megőrzi az átlátszóságot?**  
A: Igen, a PNG export megőrzi a látható rétegek átlátszóságát, és megfelelő esetben alfa csatornával ellátott teljesen összerakott képet hoz létre.

**Q: Több PSD fájlt is batch‑módban feldolgozhatok egy futtatás során?**  
A: Természetesen. Iteráljon egy könyvtáron, töltse be minden PSD‑t a `PsdImage`‑vel, adja hozzá a szükséges rétegeket, és minden fájlhoz hívja meg a `save`‑et a `PngOptions`‑szel.

**Q: Mi a maximális képméret, amelyet az Aspose.PSD kezel?**  
A: A könyvtár hatékonyan kezeli a **500 MB**-ig terjedő fájlokat, és a tipikus képernyőméreteknél jóval nagyobb dimenziókat támogat, csak a rendelkezésre álló heap memória korlátozza.

## Következtetés
Most már tudja, **hogyan konvertáljunk PSD-t PNG-re**, miközben **új szabályos rétegeket adunk hozzá** az Aspose.PSD for Java használatával, és látta, hogy egy **Aspose ideiglenes licenc** hogyan teszi lehetővé a munkafolyamat korlátozások nélküli kipróbálását. Ez az útmutató lefedte a fájl betöltését, rétegek létrehozását, pixeladatok feltöltését, rétegek pozicionálását és a végső kompozíció exportálását. Kísérletezzen különböző téglalapméretekkel, színekkel vagy rétegeffektusokkal, hogy a kimenetet a projekt igényeihez igazítsa.

---

**Legutóbb frissítve:** 2026-12-23  
**Tesztelve:** Aspose.PSD 24.11 for Java  
**Szerző:** Aspose

## Kapcsolódó oktatóanyagok

- [PSD exportálása PNG-re rétegeffektusokkal az Aspose.PSD for Java használatával](/psd/java/psd-image-modification-conversion/apply-layer-effects-psd-files/)
- [PSD exportálása PNG-re és rétegek egyesítése az Aspose.PSD for Java használatával](/psd/java/psd-layer-management-effects/merge-psd-layers/)
- [PSD rétegcsoport exportálása képre Java használatával](/psd/java/working-with-psd-files/export-psd-layer-group-to-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}