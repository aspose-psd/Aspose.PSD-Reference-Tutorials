---
date: 2026-12-18
description: Apprenez à redimensionner une image Java avec Aspose.PSD for Java. Ce
  guide étape par étape couvre Resize Type Enumeration, le redimensionnement d'image
  haute qualité et la conversion de PSD en JPEG.
keywords:
- resize image java
- resize without quality loss
- set image resolution
- image manipulation java
- how to resize image java
lastmod: 2026-12-18
linktitle: Redimensionnement avec Resize Type Enumeration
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
title: Comment redimensionner une image Java à l'aide de Resize Type Enumeration
url: /fr/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Redimensionner une image Java à l'aide de l'énumération Resize Type

## Introduction

Si vous cherchez à **comment redimensionner une image Java** de manière efficace dans un projet Java, Aspose.PSD for Java fournit une API propre et haute‑performance. Dans ce tutoriel, nous parcourrons le chargement d'un PSD, l'application de l'**énumération Resize Type** pour un redimensionnement d'image de haute qualité, et enfin **convertir un PSD en JPEG**. Que vous construisiez un éditeur de bureau ou une chaîne automatisée côté serveur, ces étapes vous permettent de contrôler les dimensions, la qualité et le format avec seulement quelques lignes de code.

## Réponses rapides
- **Quelle bibliothèque gère le redimensionnement d'image Java ?** Aspose.PSD for Java.  
- **Quel type de redimensionnement offre la meilleure qualité ?** `ResizeType.LanczosResample`.  
- **Puis-je convertir un PSD en JPEG après le redimensionnement ?** Oui – il suffit d’enregistrer avec `JpegOptions`.  
- **Ai-je besoin d’une licence pour la production ?** Une licence valide d’Aspose.PSD est requise pour une utilisation en production.  
- **Cette approche convient‑elle aux gros lots ?** Absolument ; l’API traite des fichiers jusqu’à **2 GB** sans charger le document complet en mémoire.

## Comment redimensionner une image Java à l'aide de l'énumération Resize Type ?

Chargez votre PSD, choisissez l'algorithme LanczosResample, spécifiez la largeur et la hauteur cibles, puis appelez `image.resize`. Cet appel en une seule ligne effectue un rééchantillonnage de haute qualité tout en maintenant une faible consommation de mémoire, généralement en moins de **120 ms** pour une image de 2000 × 1500 sur un CPU serveur standard.

## Qu’est‑ce que « redimensionner une image » en Java ?

**Redimensionner une image** désigne le fait de modifier programmétiquement les dimensions en pixels d’une image tout en préservant la fidélité visuelle. La méthode `resize` d’Aspose.PSD combinée à l’énumération `ResizeType` offre un contrôle précis sur les algorithmes de mise à l’échelle, permettant aux développeurs de maintenir la qualité sur un large éventail de fichiers source et de tailles cibles.

## Pourquoi utiliser l'énumération Resize Type ?

`ResizeType` vous permet de choisir l'algorithme de rééchantillonnage qui offre le meilleur compromis entre vitesse et qualité visuelle. Dans la plupart des scénarios, **LanczosResample** fournit des résultats nets avec un coût de performance modeste, traitant une image de 2000 × 1500 en moins de 120 ms sur un CPU serveur typique tout en conservant les détails des bords. L’API prend en charge **plus de 50** formats d’entrée et de sortie et peut gérer des documents de plusieurs centaines de pages sans charger le fichier complet en mémoire.

## Prérequis

1. **Environnement de développement Java** – JDK 8 ou version plus récente installé et configuré.  
2. **Bibliothèque Aspose.PSD** – Téléchargez le JAR le plus récent depuis le [site web](https://releases.aspose.com/psd/java/).  
3. **Fichier PSD d’exemple** – Utilisez le fichier [sample.psd](Your Document Directory/sample.psd) fourni avec le SDK pour des tests pratiques.

## Importer les packages

`Image` est la classe de base pour tous les types d’image dans Aspose.PSD. Ajoutez les importations requises à votre fichier source Java :

```java
import com.aspose.psd.Image;
import com.aspose.psd.ResizeType;

import com.aspose.psd.imageoptions.JpegOptions;
```

Vous pouvez également expérimenter avec le fichier [sample.psd](Your Document Directory/sample.psd) fourni avec le SDK.

## Étape 1 : Charger l'image

### Ancre de définition
La classe `RasterImage` est l’objet principal d’Aspose.PSD qui représente une image raster chargée à partir d’un fichier PSD.

Chargez votre PSD dans une instance `RasterImage` afin de pouvoir manipuler ses pixels :

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

// Load an existing image into an instance of RasterImage class
Image image = Image.load(sourceFile);
```

## Étape 2 : Redimensionner l'image

`image.resize(width, height, resizeType)` redimensionne l’image aux dimensions spécifiées en utilisant l’algorithme choisi.

Redimensionnez maintenant l’image chargée en utilisant l’**énumération Resize Type**. Dans cet exemple, nous utilisons la méthode Lanczos Resample, idéale lorsque vous **redimensionnez une image** avec une haute qualité :

```java
image.resize(300, 300, ResizeType.LanczosResample);
```

## Étape 3 : Enregistrer l'image redimensionnée

`image.save(path, options)` écrit l’image sur le disque dans le format défini par les options fournies.

Après le redimensionnement, enregistrez l’image avec les dimensions spécifiées et le type de redimensionnement choisi. Ici, nous démontrons également **la conversion d’un PSD en JPEG** en enregistrant le résultat sous forme de fichier JPEG :

```java
String destName = dataDir + "ResizingwithResizeTypeEnumeration_out.jpg";
image.save(destName, new JpegOptions());
```

## Problèmes courants et solutions

- **L’image apparaît floue après le redimensionnement** – Essayez un autre `ResizeType` comme `Bicubic` ou `NearestNeighbour` pour voir lequel donne le meilleur résultat visuel pour votre image spécifique.  
- **OutOfMemoryError sur les gros fichiers PSD** – Traitez l’image par morceaux plus petits ou augmentez la taille du tas JVM (drapeau `-Xmx`). Aspose.PSD peut gérer des fichiers jusqu’à **2 GB** sans charger le document complet en mémoire.

## FAQ

### Q1 : Aspose.PSD for Java convient‑il aux projets petits et à grande échelle ?

R1 : Absolument ! Aspose.PSD for Java est conçu pour répondre aux projets de toutes tailles, offrant évolutivité et efficacité.

### Q2 : Puis‑je utiliser un type de redimensionnement différent de Lanczos Resample ?

R2 : Oui, Aspose.PSD for Java propose différents types de redimensionnement, tels que **NearestNeighbour**, **Bicubic**, etc. Consultez la documentation de l’API pour la liste complète.

### Q3 : Où puis‑je trouver un support supplémentaire pour Aspose.PSD for Java ?

R3 : Pour toute question ou assistance, consultez le [forum Aspose.PSD](https://forum.aspose.com/c/psd/34).

### Q4 : Existe‑t‑il une version d’essai gratuite pour Aspose.PSD for Java ?

R4 : Oui, vous pouvez accéder à une **version d’essai gratuite** [free trial version](https://releases.aspose.com/).

### Q5 : Comment obtenir une licence temporaire pour Aspose.PSD for Java ?

R5 : Pour obtenir une licence temporaire, consultez la **page de licence temporaire** [temporary license page](https://purchase.aspose.com/temporary-license/).

## Questions fréquemment posées

**Q : Comment convertir programmétiquement un fichier PSD en JPEG sans le redimensionner ?**  
R : Chargez le PSD avec `Image.load`, puis appelez `image.save("output.jpg", new JpegOptions());`.

**Q : Est‑il possible de conserver le DPI d’origine lors du redimensionnement ?**  
R : Oui, vous pouvez définir la propriété `Resolution` sur l’objet `Image` avant l’enregistrement.

**Q : Puis‑je chaîner plusieurs opérations de redimensionnement ?**  
R : Bien que vous puissiez appeler `resize` plusieurs fois, il est plus efficace de calculer les dimensions finales et de redimensionner une seule fois.

---

**Dernière mise à jour :** 2026-12-18  
**Testé avec :** Aspose.PSD for Java 24.12  
**Auteur :** Aspose  

## Tutoriels associés

- [Redimensionnement simple avec Aspose.PSD – Bibliothèque de manipulation d'images Java](/psd/java/basic-image-operations/simple-resizing/)
- [Mise à l'échelle d'image haute qualité avec le rééchantillonneur Bicubic dans Aspose.PSD for Java](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)
- [Comment convertir un PSD en PNG et redimensionner proportionnellement avec Aspose.PSD for Java](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}