---
date: 2026-12-06
description: Leer hoe je een afbeelding kunt spiegelen en PSD naar JPEG kunt converteren
  met Aspose.PSD voor Java. Deze stapsgewijze gids laat ook zien hoe je PSD-lagen
  kunt roteren zonder Photoshop.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Afbeelding 270 graden roteren
og_description: Leer hoe je een afbeelding kunt spiegelen en PSD naar JPEG kunt converteren
  met Aspose.PSD voor Java. Deze stapsgewijze gids laat ook zien hoe je PSD-lagen
  kunt roteren zonder Photoshop.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Hoe een afbeelding te spiegelen en PSD naar JPEG te converteren met Aspose.PSD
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
title: Hoe een afbeelding te spiegelen en PSD naar JPEG te converteren met Aspose.PSD
url: /nl/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe afbeelding te spiegelen en PSD naar JPEG te converteren met Aspose.PSD

## Introductie

In deze **Java image‑processing tutorial** leer je hoe je een **flip image** uitvoert terwijl je een PSD‑bestand naar JPEG converteert en het canvas 270 graden draait. Of je nu een batch‑verwerkingspipeline, een web‑gebaseerde editor of een desktop‑hulpmiddel bouwt, de bibliotheek laat je PSD‑lagen manipuleren zonder Photoshop. Je ziet ook hoe je **rotate PSD layers** en een **flip image Java**‑operatie in één oproep kunt uitvoeren.

## Snelle antwoorden
- **Welke bibliotheek behandelt de rotatie?** Aspose.PSD for Java  
- **Welke rotatiehoek gebruikt het voorbeeld?** 270 degrees  
- **Kan ik ook de afbeelding spiegelen?** Ja – gebruik `RotateFlipType` opties zoals `Rotate90FlipX`  
- **Hoe sla ik het resultaat op?** In het voorbeeld slaan we op als JPEG met `JpegOptions`  
- **Heb ik een licentie nodig voor productie?** Een geldige Aspose.PSD‑licentie is vereist voor commercieel gebruik  
- **Gratis proefversie:** [free trial](https://releases.aspose.com/)  

## Wat is “rotate image 270 degrees”?

Een afbeelding 270 graden draaien betekent dat je de foto drie‑kwart van een volledige cirkel met de klok mee draait (of 90 graden tegen de klok in). Deze oriëntatie herstelt vaak de oorspronkelijke portretindeling na eerdere transformaties, en wordt vaak gebruikt wanneer afbeeldingen in landschapsmodus zijn vastgelegd maar in portret moeten worden weergegeven. Het resultaat is een correct georiënteerde weergave zonder kwaliteitsverlies.

## Waarom Aspose.PSD voor deze taak gebruiken?

Aspose.PSD ondersteunt **50+ invoer- en uitvoerformaten**—inclusief PSD, JPEG, PNG, BMP, GIF en TIFF—en kan bestanden tot **2 GB** verwerken zonder het volledige document in het geheugen te laden. De API werkt op elke Java‑runtime (JDK 8+), vereist geen native Photoshop‑installatie, en biedt een enkele `rotateFlip`‑aanroep die zowel rotatie als spiegelen in één stap afhandelt.

## Voorvereisten

Before you start, make sure you have:

- **Aspose.PSD for Java** bibliotheek geïnstalleerd. Je kunt deze downloaden en de **full API reference** bekijken [full API reference](https://reference.aspose.com/psd/java/).  
- Een Java‑ontwikkelomgeving (JDK 8 of hoger).  
- Een voorbeeld‑PSD‑bestand dat je wilt draaien. Werk de `sourceFile`‑variabele in de code bij met het juiste pad naar je bestand.  

## Importer pakketten

De `Image`, `RotateFlipType` en `JpegOptions` klassen zijn vereist voor het laden, transformeren en opslaan van het bestand.

`Image` is de kernklasse die een PSD‑document in het geheugen vertegenwoordigt.  
`RotateFlipType` somt de ondersteunde rotatie‑ en spiegeloperaties op.  
`JpegOptions` configureert JPEG‑uitvoerinstellingen zoals kwaliteit.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Hoe PSD naar JPEG te converteren na het draaien?

Laad de bron‑PSD, pas een rotatie van 270 graden toe, en sla deze direct op als JPEG. Deze drie‑stappen‑stroom duurt minder dan een seconde voor typische 10‑MP‑afbeeldingen op een moderne CPU, waardoor het ideaal is voor high‑throughput batch‑taken. Door alleen de noodzakelijke afbeeldingsdata te verwerken blijft het geheugenverbruik laag, en behoudt de resulterende JPEG visuele getrouwheid terwijl de bestandsgrootte wordt verkleind.

### Stap 1: Laad het PSD‑bestand

`Image` is de kernklasse van Aspose.PSD die een enkel PSD‑document in het geheugen vertegenwoordigt. Het instantieren leest alleen de header‑informatie, waardoor het geheugenverbruik laag blijft.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Stap 2: Draai de afbeelding 270 graden

`rotateFlip` voert de opgegeven rotatie en optionele spiegeling uit op de afbeelding. `RotateFlipType.Rotate270FlipNone` draait het canvas 270 graden met de klok mee terwijl de afbeeldingsoriëntatie ongewijzigd blijft.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Pro tip:** Als je de afbeelding ook horizontaal of verticaal wilt spiegelen, kies dan een andere `RotateFlipType` zoals `Rotate90FlipX` of `Rotate180FlipY`.

### Stap 3: Converteer PSD naar JPEG en sla op

`JpegOptions` definieert JPEG‑specifieke parameters zoals compressiekwaliteit. De `save`‑methode schrijft de getransformeerde afbeelding naar schijf in het gewenste formaat.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

Het bestand `RotatedImage_out.jpg` bevat nu de oorspronkelijke PSD‑inhoud die 270 graden is gedraaid en opgeslagen als een JPEG.

## Waarom dit belangrijk is voor ontwikkelaars

Het kunnen **flip image** en **rotate PSD layers** programmatisch maakt het niet meer nodig om dure desktop‑softwarelicenties aan te schaffen en maakt volledig geautomatiseerde pipelines mogelijk. Aspose.PSD verwerkt documenten van honderden pagina's in minder dan 2 seconden op een typische server, en het geheugen‑efficiënte ontwerp betekent dat je duizenden conversies parallel kunt uitvoeren zonder GC‑druk.

## Veelvoorkomende problemen en oplossingen

| Probleem | Oplossing |
|----------|-----------|
| **Afbeelding verschijnt ondersteboven** | Controleer of je `Rotate270FlipNone` hebt gebruikt. Voor een rotatie van 90 graden met de klok mee gebruik je `Rotate90FlipNone`. |
| **Uitvoerbestand is corrupt** | Zorg ervoor dat de doelmap bestaat en dat je schrijfrechten hebt. |
| **Licentie‑exception** | Installeer een tijdelijke of permanente Aspose.PSD‑licentie voordat je de afbeelding in productie laadt. |

## Veelgestelde vragen

**Q: Is Aspose.PSD compatibel met verschillende afbeeldingsformaten?**  
A: Ja, Aspose.PSD ondersteunt PSD, JPEG, PNG, BMP, GIF, TIFF en vele andere rasterformaten.

**Q: Kan ik aangepaste rotaties toepassen, niet alleen vooraf gedefinieerde flips?**  
A: Absoluut! Hoewel `RotateFlipType` veelvoorkomende hoeken biedt, kun je meerdere aanroepen combineren of transformatie‑matrices gebruiken voor willekeurige hoeken.

**Q: Hoe converteer ik de gedraaide PSD naar een ander formaat, zoals PNG?**  
A: Vervang `JpegOptions` door `PngOptions` (of de juiste opties‑klasse) in de `save`‑methode.

**Q: Waar kan ik extra ondersteuning of hulp vinden?**  
A: Voor community‑hulp, bezoek het [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34). Je kunt ook discussies op het Aspose.PSD Forum bekijken voor meer voorbeelden.

**Q: Is er een gratis proefversie beschikbaar?**  
A: Ja, je kunt Aspose.PSD verkennen met een [free trial](https://releases.aspose.com/).

**Q: Hoe verkrijg ik een tijdelijke licentie?**  
A: Als je een tijdelijke licentie nodig hebt, kun je er een verkrijgen via de **temporary license** pagina: [temporary license](https://purchase.aspose.com/temporary-license/).

**Laatst bijgewerkt:** 2026-12-06  
**Getest met:** Aspose.PSD for Java 24.12  
**Auteur:** Aspose  



## Gerelateerde tutorials

- [PSD naar rasterafbeeldingsformaten converteren met Aspose.PSD voor Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [PSD naar PNG converteren en lagen in PSD‑bestanden roteren met Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Hoe afbeelding roteren in Java met Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}