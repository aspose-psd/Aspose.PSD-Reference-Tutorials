---
date: 2026-12-06
description: Lär dig hur du vänder bild och konverterar PSD till JPEG med Aspose.PSD
  för Java. Denna steg‑för‑steg‑guide visar också hur du roterar PSD‑lager utan Photoshop.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Rotera bild 270 grader
og_description: Lär dig hur du vänder bild och konverterar PSD till JPEG med Aspose.PSD
  för Java. Denna steg‑för‑steg‑guide visar också hur du roterar PSD‑lager utan Photoshop.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Hur man vänder bild och konverterar PSD till JPEG med Aspose.PSD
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
title: Hur man vänder bild och konverterar PSD till JPEG med Aspose.PSD
url: /sv/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man vänder bild och konverterar PSD till JPEG med Aspose.PSD

## Introduktion

I den här **Java‑bildbehandlingshandledningen** kommer du att lära dig hur du **vänder bild** samtidigt som du konverterar en PSD‑fil till JPEG och roterar duken 270 grader. Oavsett om du bygger en batch‑behandlingspipeline, en webbaserad redigerare eller ett skrivbordsverktyg, låter biblioteket dig manipulera PSD‑lager utan Photoshop. Du kommer också att se hur du **roterar PSD‑lager** och utför en **flip image Java**‑operation i ett enda anrop.

## Snabba svar
- **Vilket bibliotek hanterar rotationen?** Aspose.PSD for Java  
- **Vilken rotationsvinkel använder exemplet?** 270 grader  
- **Kan jag också vända bilden?** Ja – använd `RotateFlipType`‑alternativ som `Rotate90FlipX`  
- **Hur sparar jag resultatet?** I exemplet sparar vi som JPEG med `JpegOptions`  
- **Behöver jag en licens för produktion?** En giltig Aspose.PSD‑licens krävs för kommersiell användning  
- **Gratis provversion:** [gratis provversion](https://releases.aspose.com/)  

## Vad betyder “rotera bild 270 grader”?

Att rotera en bild 270 grader betyder att vrida bilden tre fjärdedelar av en hel cirkel medurs (eller 90 grader moturs). Denna orientering återställer ofta den ursprungliga porträttlayouten efter tidigare transformationer, och den används ofta när bilder har tagits i landskapsläge men måste visas i porträttläge. Resultatet blir en korrekt orienterad bild utan kvalitetsförlust.

## Varför använda Aspose.PSD för denna uppgift?

Aspose.PSD stöder **50+ in‑ och utdataformat**—inklusive PSD, JPEG, PNG, BMP, GIF och TIFF—och kan bearbeta filer upp till **2 GB** utan att ladda hela dokumentet i minnet. API‑et fungerar på alla Java‑runtime (JDK 8+), kräver ingen inbyggd Photoshop‑installation och erbjuder ett enda `rotateFlip`‑anrop som hanterar både rotation och vändning i ett steg.

## Förutsättningar

Innan du börjar, se till att du har:

- **Aspose.PSD for Java**‑biblioteket installerat. Du kan ladda ner det och se **fullständig API‑referens** [full API reference](https://reference.aspose.com/psd/java/).  
- En Java‑utvecklingsmiljö (JDK 8 eller högre).  
- En exempel‑PSD‑fil som du vill rotera. Uppdatera variabeln `sourceFile` i koden med rätt sökväg till din fil.  

## Importera paket

Klassena `Image`, `RotateFlipType` och `JpegOptions` krävs för att ladda, transformera och spara filen.  

`Image` är kärnklassen som representerar ett PSD‑dokument i minnet.  
`RotateFlipType` enumererar de stödjade rotations‑ och vändningsoperationerna.  
`JpegOptions` konfigurerar JPEG‑utdatainställningar såsom kvalitet.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Hur konverterar man PSD till JPEG efter rotation?

Läs in käll‑PSD‑filen, applicera en 270‑graders rotation och spara den omedelbart som en JPEG. Detta trestegsflöde körs på under en sekund för typiska 10‑MP‑bilder på en modern CPU, vilket gör det idealiskt för höggenomströmmande batch‑jobb. Genom att bearbeta endast den nödvändiga bilddatan hålls minnesförbrukningen låg, och den resulterande JPEG‑filen behåller visuell kvalitet samtidigt som filstorleken minskar.

### Steg 1: Läs in PSD‑filen

`Image` är Aspose.PSD:s kärnklass som representerar ett enskilt PSD‑dokument i minnet. Vid instansiering läses endast header‑informationen, vilket håller minnesanvändningen låg.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Steg 2: Rotera bilden 270 grader

`rotateFlip` utför den angivna rotationen och valfri vändning på bilden. `RotateFlipType.Rotate270FlipNone` roterar duken 270 grader medurs samtidigt som bildens orientering förblir oförändrad.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Proffstips:** Om du också behöver vända bilden horisontellt eller vertikalt, välj en annan `RotateFlipType` såsom `Rotate90FlipX` eller `Rotate180FlipY`.

### Steg 3: Konvertera PSD till JPEG och spara

`JpegOptions` definierar JPEG‑specifika parametrar såsom komprimeringskvalitet. `save`‑metoden skriver den transformerade bilden till disk i önskat format.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

Filen `RotatedImage_out.jpg` innehåller nu det ursprungliga PSD‑innehållet roterat 270 grader och sparat som en JPEG.

## Varför detta är viktigt för utvecklare

Att kunna **vända bild** och **rotera PSD‑lager** programatiskt eliminerar behovet av dyra skrivbordsprogramlicenser och möjliggör helt automatiserade pipelines. Aspose.PSD bearbetar dokument med flera hundra sidor på under 2 sekunder på en typisk server, och dess minnes‑effektiva design innebär att du kan köra tusentals konverteringar parallellt utan att drabbas av GC‑belastning.

## Vanliga problem och lösningar

| Problem | Lösning |
|-------|----------|
| **Bilden visas upp och ner** | Verifiera att du använde `Rotate270FlipNone`. För en 90‑graders rotation medurs använd `Rotate90FlipNone`. |
| **Utdatfilen är korrupt** | Se till att destinationsmappen finns och att du har skrivbehörighet. |
| **Licensundantag** | Installera en tillfällig eller permanent Aspose.PSD‑licens innan du laddar bilden i produktion. |

## Vanliga frågor

**Q: Är Aspose.PSD kompatibel med olika bildformat?**  
A: Ja, Aspose.PSD stöder PSD, JPEG, PNG, BMP, GIF, TIFF och många andra rasterformat.

**Q: Kan jag applicera anpassade rotationer, inte bara fördefinierade vändningar?**  
A: Absolut! Även om `RotateFlipType` erbjuder vanliga vinklar kan du kedja flera anrop eller använda transformationsmatriser för godtyckliga vinklar.

**Q: Hur konverterar jag den roterade PSD‑filen till ett annat format, till exempel PNG?**  
A: Ersätt `JpegOptions` med `PngOptions` (eller den lämpliga options‑klassen) i `save`‑metoden.

**Q: Var kan jag hitta ytterligare support eller hjälp?**  
A: För gemenskapsstöd, besök [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34). Du kan också bläddra i diskussioner på Aspose.PSD‑forumet för fler exempel.

**Q: Finns det en gratis provversion tillgänglig?**  
A: Ja, du kan utforska Aspose.PSD med en [gratis provversion](https://releases.aspose.com/).

**Q: Hur får jag en tillfällig licens?**  
A: Om du behöver en tillfällig licens kan du skaffa en via sidan **temporary license**: [temporary license](https://purchase.aspose.com/temporary-license/).

---

**Senast uppdaterad:** 2026-12-06  
**Testat med:** Aspose.PSD for Java 24.12  
**Författare:** Aspose  



## Relaterade handledningar

- [Konvertera PSD till rasterbildformat med Aspose.PSD för Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Konvertera PSD till PNG och rotera lager i PSD‑filer med Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Hur man roterar bild i Java med Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}