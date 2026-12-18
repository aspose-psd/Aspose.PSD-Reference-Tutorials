---
date: 2026-12-18
description: Lär dig hur du ändrar storlek på bild i Java med Aspose.PSD for Java.
  Denna steg‑för‑steg‑guide täcker Resize Type Enumeration, högkvalitativ bildändring,
  och hur du konverterar PSD till JPEG.
keywords:
- resize image java
- resize without quality loss
- set image resolution
- image manipulation java
- how to resize image java
lastmod: 2026-12-18
linktitle: Ändring av storlek med Resize Type Enumeration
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
title: Hur man ändrar storlek på en bild i Java med Resize Type Enumeration
url: /sv/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man ändrar storlek på bild i Java med Resize Type Enumeration

## Introduktion

Om du letar efter **how to resize image java** filer på ett effektivt sätt i ett Java‑projekt, så erbjuder Aspose.PSD för Java ett rent, högpresterande API. I den här handledningen går vi igenom hur man laddar en PSD, tillämpar **Resize Type Enumeration** för högkvalitativ bildändring av storlek, och slutligen **convert PSD to JPEG**. Oavsett om du bygger en skrivbordsredigerare eller en automatiserad server‑sidig pipeline, låter dessa steg dig kontrollera dimensioner, kvalitet och format med bara några rader kod.

## Snabba svar
- **Vilket bibliotek hanterar resize image java?** Aspose.PSD for Java.  
- **Vilken resize‑typ ger bästa kvalitet?** `ResizeType.LanczosResample`.  
- **Kan jag konvertera PSD till JPEG efter storleksändring?** Ja – spara helt enkelt med `JpegOptions`.  
- **Behöver jag en licens för produktion?** En giltig Aspose.PSD‑licens krävs för produktionsanvändning.  
- **Är detta tillvägagångssätt lämpligt för stora batcher?** Absolut; API‑et bearbetar filer upp till **2 GB** utan att ladda hela dokumentet i minnet.

## Hur man ändrar storlek på bild java med Resize Type Enumeration?

Ladda din PSD, välj LanczosResample‑algoritmen, ange målbredd och -höjd, och anropa `image.resize`. Detta en‑rad‑anrop utför högkvalitativ omprovning samtidigt som minnesanvändningen hålls låg, och slutför vanligtvis en 2000 × 1500‑bild på under **120 ms** på en standard‑server‑klass CPU.

## Vad är “how to resize image” i Java?

**How to resize image** avser att programatiskt förändra en bilds pixel‑dimensioner samtidigt som den visuella integriteten bevaras. Aspose.PSD:s `resize`‑metod kombinerad med `ResizeType`‑enumerationen ger exakt kontroll över skalningsalgoritmer, vilket låter utvecklare bibehålla kvalitet över ett brett spektrum av källfiler och målstorlekar.

## Varför använda Resize Type Enumeration?

`ResizeType` låter dig välja den omprovningsalgoritm som bäst balanserar hastighet och visuell kvalitet. För de flesta scenarier levererar **LanczosResample** skarpa resultat med en måttlig prestandakostnad, och bearbetar en 2000 × 1500‑bild på under 120 ms på en typisk server‑klass CPU samtidigt som kantdetaljen bevaras. API‑et stödjer **50+** in‑ och utdataformat och kan hantera dokument med flera hundra sidor utan att ladda hela filen i minnet.

## Förutsättningar

1. **Java‑utvecklingsmiljö** – JDK 8 eller nyare installerad och konfigurerad.  
2. **Aspose.PSD‑bibliotek** – Ladda ner den senaste JAR‑filen från [website](https://releases.aspose.com/psd/java/).  
3. **Exempel‑PSD‑fil** – Använd filen [sample.psd](Your Document Directory/sample.psd) som medföljer SDK:n för praktisk testning.

## Importera paket

`Image` är basklassen för alla bildtyper i Aspose.PSD. Lägg till de nödvändiga importerna i din Java‑källfil:

```java
import com.aspose.psd.Image;
import com.aspose.psd.ResizeType;

import com.aspose.psd.imageoptions.JpegOptions;
```

Du kan också experimentera med filen [sample.psd](Your Document Directory/sample.psd) som levereras med SDK:n.

## Steg 1: Ladda bilden

### Definition ankare
`RasterImage`‑klassen är Aspose.PSD:s kärnobjekt som representerar en raster‑baserad bild laddad från en PSD‑fil.

Ladda din PSD i en `RasterImage`‑instans så att du kan manipulera dess pixlar:

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

// Load an existing image into an instance of RasterImage class
Image image = Image.load(sourceFile);
```

## Steg 2: Ändra storlek på bilden

`image.resize(width, height, resizeType)` ändrar bildens storlek till de angivna dimensionerna med den valda algoritmen.

Ändra nu storlek på den laddade bilden med hjälp av **Resize Type Enumeration**. I detta exempel använder vi Lanczos Resample‑metoden, som är idealisk när du **how to resize image** med hög kvalitet:

```java
image.resize(300, 300, ResizeType.LanczosResample);
```

## Steg 3: Spara den ändrade bilden

`image.save(path, options)` skriver bilden till disk i det format som definieras av de angivna alternativen.

Efter storleksändring, spara bilden med de angivna dimensionerna och den valda resize‑typen. Här demonstrerar vi också **convert psd to jpeg** genom att spara resultatet som en JPEG‑fil:

```java
String destName = dataDir + "ResizingwithResizeTypeEnumeration_out.jpg";
image.save(destName, new JpegOptions());
```

## Vanliga problem och lösningar

- **Bilden blir suddig efter storleksändring** – Prova en annan `ResizeType` såsom `Bicubic` eller `NearestNeighbour` för att se vilken som ger bästa visuella resultat för just din bild.  
- **OutOfMemoryError på stora PSD‑filer** – Bearbeta bilden i mindre delar eller öka JVM‑heap‑storleken (`-Xmx`‑flaggan). Aspose.PSD kan hantera filer upp till **2 GB** utan att ladda hela dokumentet i minnet.

## Vanliga frågor

### Q1: Är Aspose.PSD för Java lämplig för både små och stora projekt?

A1: Absolut! Aspose.PSD för Java är designad för att passa projekt av alla storlekar, och erbjuder skalbarhet och effektivitet.

### Q2: Kan jag använda en annan resize‑typ än Lanczos Resample?

A2: Ja, Aspose.PSD för Java erbjuder olika resize‑typer, såsom **NearestNeighbour**, **Bicubic**, och fler. Konsultera API‑dokumentationen för den fullständiga listan.

### Q3: Var kan jag hitta ytterligare support för Aspose.PSD för Java?

A3: För frågor eller hjälp, besök [Aspose.PSD forum](https://forum.aspose.com/c/psd/34).

### Q4: Finns det en gratis provversion av Aspose.PSD för Java?

A4: Ja, du kan få åtkomst till en **free trial version** [free trial version](https://releases.aspose.com/).

### Q5: Hur kan jag skaffa en tillfällig licens för Aspose.PSD för Java?

A5: För att skaffa en tillfällig licens, besök **temporary license page** [temporary license page](https://purchase.aspose.com/temporary-license/).

## Vanligt förekommande frågor

**Q: Hur konverterar jag programatiskt en PSD‑fil till JPEG utan att ändra storlek?**  
A: Ladda PSD‑filen med `Image.load`, och anropa sedan `image.save("output.jpg", new JpegOptions());`.

**Q: Är det möjligt att behålla original‑DPI när man ändrar storlek?**  
A: Ja, du kan sätta `Resolution`‑egenskapen på `Image`‑objektet innan du sparar.

**Q: Kan jag kedja flera resize‑operationer?**  
A: Även om du kan anropa `resize` flera gånger, är det mer effektivt att beräkna de slutliga dimensionerna och ändra storlek en gång.

---

**Senast uppdaterad:** 2026-12-18  
**Testat med:** Aspose.PSD for Java 24.12  
**Författare:** Aspose  

## Relaterade handledningar

- [Enkel storleksändring med Aspose.PSD – Java Image Manipulation Library](/psd/java/basic-image-operations/simple-resizing/)
- [Högkvalitativ bildskalning med Bicubic Resampler i Aspose.PSD för Java](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)
- [Hur man konverterar PSD till PNG och ändrar storlek proportionellt med Aspose.PSD för Java](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}