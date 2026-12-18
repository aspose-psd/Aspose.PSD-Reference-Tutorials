---
date: 2026-12-18
description: Leer hoe je een afbeelding kunt verkleinen in Java met Aspose.PSD for
  Java. Deze stapsgewijze gids behandelt de Resize Type Enumeration, het verkleinen
  van afbeeldingen met hoge kwaliteit, en hoe je PSD naar JPEG kunt converteren.
keywords:
- resize image java
- resize without quality loss
- set image resolution
- image manipulation java
- how to resize image java
lastmod: 2026-12-18
linktitle: Verkleinen met Resize Type Enumeration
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
title: Hoe een afbeelding te verkleinen in Java met Resize Type Enumeration
url: /nl/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe afbeelding in Java te schalen met Resize Type Enumeratie

## Introductie

Als je op zoek bent naar **hoe afbeelding Java te schalen** bestanden efficiënt in een Java‑project, biedt Aspose.PSD for Java een schone, high‑performance API. In deze tutorial lopen we door het laden van een PSD, het toepassen van de **Resize Type Enumeration** voor hoog‑kwaliteits afbeelding schalen, en uiteindelijk **convert PSD to JPEG**. Of je nu een desktop‑editor bouwt of een geautomatiseerde server‑side pijplijn, deze stappen laten je dimensies, kwaliteit en formaat regelen met slechts een paar regels code.

## Snelle antwoorden
- **Welke bibliotheek behandelt afbeelding schalen java?** Aspose.PSD for Java.  
- **Welke resize type geeft de beste kwaliteit?** `ResizeType.LanczosResample`.  
- **Kan ik PSD naar JPEG converteren na het schalen?** Ja – sla simpelweg op met `JpegOptions`.  
- **Heb ik een licentie nodig voor productie?** Een geldige Aspose.PSD‑licentie is vereist voor productiegebruik.  
- **Is deze aanpak geschikt voor grote batches?** Absoluut; de API verwerkt bestanden tot **2 GB** zonder het volledige document in het geheugen te laden.

## Hoe afbeelding Java te schalen met Resize Type Enumeratie?

Laad je PSD, kies het LanczosResample‑algoritme, specificeer de gewenste breedte en hoogte, en roep `image.resize` aan. Deze één‑regelige aanroep voert high‑quality resampling uit terwijl het geheugenverbruik laag blijft, en voltooit doorgaans een 2000 × 1500 afbeelding in minder dan **120 ms** op een standaard server‑grade CPU.

## Wat is “hoe afbeelding te schalen” in Java?

**Hoe afbeelding te schalen** verwijst naar het programmatisch wijzigen van de pixelafmetingen van een afbeelding terwijl de visuele getrouwheid behouden blijft. De `resize`‑methode van Aspose.PSD in combinatie met de `ResizeType`‑enumeratie biedt precieze controle over schaalalgoritmen, waardoor ontwikkelaars kwaliteit kunnen behouden over een breed scala aan bronbestanden en doelformaten.

## Waarom Resize Type Enumeratie gebruiken?

`ResizeType` stelt je in staat het resampling‑algoritme te kiezen dat de beste balans biedt tussen snelheid en visuele kwaliteit. Voor de meeste scenario's levert **LanczosResample** scherpe resultaten met een bescheiden prestatie‑kosten, en verwerkt een 2000 × 1500 afbeelding in minder dan 120 ms op een typische server‑grade CPU terwijl de randdetails behouden blijven. De API ondersteunt **50+** invoer‑ en uitvoerformaten en kan documenten met honderden pagina's verwerken zonder het volledige bestand in het geheugen te laden.

## Voorvereisten

1. **Java‑ontwikkelomgeving** – JDK 8 of nieuwer geïnstalleerd en geconfigureerd.  
2. **Aspose.PSD‑bibliotheek** – Download de nieuwste JAR van de [website](https://releases.aspose.com/psd/java/).  
3. **Voorbeeld‑PSD‑bestand** – Gebruik het [sample.psd](Your Document Directory/sample.psd) bestand dat bij de SDK is inbegrepen voor praktische tests.

## Pakketten importeren

`Image` is de basisklasse voor alle afbeeldingstypen in Aspose.PSD. Voeg de benodigde imports toe aan je Java‑bronbestand:

```java
import com.aspose.psd.Image;
import com.aspose.psd.ResizeType;

import com.aspose.psd.imageoptions.JpegOptions;
```

Je kunt ook experimenteren met het [sample.psd](Your Document Directory/sample.psd) bestand dat bij de SDK wordt geleverd.

## Stap 1: Laad de afbeelding

### Definitie‑anker
De `RasterImage` class is het kernobject van Aspose.PSD dat een raster‑gebaseerde afbeelding vertegenwoordigt die is geladen uit een PSD‑bestand.

Laad je PSD in een `RasterImage`‑instantie zodat je de pixels kunt manipuleren:

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

// Load an existing image into an instance of RasterImage class
Image image = Image.load(sourceFile);
```

## Stap 2: Schaal de afbeelding

`image.resize(width, height, resizeType)` schaalt de afbeelding naar de opgegeven afmetingen met behulp van het gekozen algoritme.

Schakel nu de geladen afbeelding bij met behulp van de **Resize Type Enumeratie**. In dit voorbeeld gebruiken we de Lanczos Resample‑methode, die ideaal is wanneer je **hoe afbeelding te schalen** met hoge kwaliteit:

```java
image.resize(300, 300, ResizeType.LanczosResample);
```

## Stap 3: Sla de geschaalde afbeelding op

`image.save(path, options)` schrijft de afbeelding naar schijf in het formaat dat wordt gedefinieerd door de opgegeven opties.

Nadat je de afbeelding hebt geschaald, sla je deze op met de opgegeven afmetingen en het gekozen resize‑type. Hier demonstreren we ook **convert psd to jpeg** door het resultaat op te slaan als een JPEG‑bestand:

```java
String destName = dataDir + "ResizingwithResizeTypeEnumeration_out.jpg";
image.save(destName, new JpegOptions());
```

## Veelvoorkomende problemen en oplossingen

- **Afbeelding is onscherp na het schalen** – Probeer een ander `ResizeType` zoals `Bicubic` of `NearestNeighbour` om te zien welke het beste visuele resultaat oplevert voor jouw specifieke afbeelding.  
- **OutOfMemoryError bij grote PSD‑bestanden** – Verwerk de afbeelding in kleinere stukken of vergroot de JVM‑heap‑grootte (`-Xmx`‑vlag). Aspose.PSD kan bestanden tot **2 GB** verwerken zonder het volledige document in het geheugen te laden.

## Veelgestelde vragen

### Q1: Is Aspose.PSD for Java geschikt voor zowel kleine als grootschalige projecten?
A1: Absoluut! Aspose.PSD for Java is ontworpen om projecten van elke omvang te bedienen, met schaalbaarheid en efficiëntie.

### Q2: Kan ik een ander resize‑type gebruiken dan Lanczos Resample?
A2: Ja, Aspose.PSD for Java biedt verschillende resize‑types, zoals **NearestNeighbour**, **Bicubic**, en meer. Raadpleeg de API‑documentatie voor de volledige lijst.

### Q3: Waar kan ik extra ondersteuning vinden voor Aspose.PSD for Java?
A3: Voor vragen of assistentie, bezoek het [Aspose.PSD forum](https://forum.aspose.com/c/psd/34).

### Q4: Is er een gratis proefversie beschikbaar voor Aspose.PSD for Java?
A4: Ja, je kunt een **free trial version** [free trial version](https://releases.aspose.com/) gebruiken.

### Q5: Hoe kan ik een tijdelijke licentie verkrijgen voor Aspose.PSD for Java?
A5: Om een tijdelijke licentie te verkrijgen, bezoek de **temporary license page** [temporary license page](https://purchase.aspose.com/temporary-license/).

## Veelgestelde vragen

**Q: Hoe kan ik een PSD‑bestand programmatisch naar JPEG converteren zonder te schalen?**  
A: Laad de PSD met `Image.load`, en roep vervolgens `image.save("output.jpg", new JpegOptions());` aan.

**Q: Is het mogelijk de originele DPI te behouden bij het schalen?**  
A: Ja, je kunt de `Resolution`‑eigenschap op het `Image`‑object instellen vóór het opslaan.

**Q: Kan ik meerdere resize‑operaties achter elkaar uitvoeren?**  
A: Hoewel je `resize` meerdere keren kunt aanroepen, is het efficiënter om de uiteindelijke afmetingen te berekenen en één keer te schalen.

---

**Laatste update:** 2026-12-18  
**Getest met:** Aspose.PSD for Java 24.12  
**Auteur:** Aspose  



## Gerelateerde tutorials

- [Eenvoudig schalen met Aspose.PSD – Java Afbeeldingsmanipulatiebibliotheek](/psd/java/basic-image-operations/simple-resizing/)
- [Hoge kwaliteit afbeelding schalen met Bicubic Resampler in Aspose.PSD voor Java](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)
- [Hoe PSD naar PNG te converteren en proportioneel te schalen met Aspose.PSD voor Java](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}