---
date: 2026-12-06
description: Apprenez comment flip image et convert PSD to JPEG en utilisant Aspose.PSD
  pour Java. Ce guide montre également comment rotate PSD layers sans Photoshop.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Rotate Image 270 degrés
og_description: Apprenez comment flip image et convert PSD to JPEG en utilisant Aspose.PSD
  pour Java. Ce guide montre également comment rotate PSD layers sans Photoshop.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Comment flip image et convert PSD to JPEG avec Aspose.PSD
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
title: Comment flip image et convert PSD to JPEG avec Aspose.PSD
url: /fr/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment retourner une image et convertir PSD en JPEG avec Aspose.PSD

## Introduction

Dans ce **tutoriel de traitement d'images Java**, vous apprendrez comment **retourner une image** tout en convertissant un fichier PSD en JPEG et en faisant pivoter le canevas de 270 degrés. Que vous construisiez une chaîne de traitement par lots, un éditeur web ou un utilitaire de bureau, la bibliothèque vous permet de manipuler les calques PSD sans Photoshop. Vous verrez également comment **faire pivoter les calques PSD** et effectuer une opération **flip image Java** en un seul appel.

## Réponses rapides
- **Quelle bibliothèque gère la rotation ?** Aspose.PSD for Java  
- **Quel angle de rotation l'exemple utilise-t-il ?** 270 degrés  
- **Puis-je également retourner l'image ?** Oui – utilisez les options `RotateFlipType` comme `Rotate90FlipX`  
- **Comment enregistrer le résultat ?** Dans l'exemple, nous enregistrons en JPEG avec `JpegOptions`  
- **Ai-je besoin d'une licence pour la production ?** Une licence valide Aspose.PSD est requise pour une utilisation commerciale  
- **Essai gratuit :** [free trial](https://releases.aspose.com/)  

## Qu’est‑ce que « faire pivoter l’image de 270 degrés » ?

Faire pivoter une image de 270 degrés consiste à tourner la photo de trois quarts de tour complet dans le sens des aiguilles d'une montre (ou de 90 degrés dans le sens inverse). Cette orientation restaure souvent la mise en page portrait d'origine après des transformations antérieures, et elle est couramment utilisée lorsque les images ont été capturées en mode paysage mais doivent être affichées en portrait. Le résultat est une image correctement orientée sans perte de qualité.

## Pourquoi utiliser Aspose.PSD pour cette tâche ?

Aspose.PSD prend en charge **plus de 50 formats d'entrée et de sortie** — y compris PSD, JPEG, PNG, BMP, GIF et TIFF — et peut traiter des fichiers jusqu'à **2 Go** sans charger le document complet en mémoire. L'API fonctionne sur n'importe quel runtime Java (JDK 8+), ne nécessite aucune installation native de Photoshop, et fournit un appel unique `rotateFlip` qui gère à la fois la rotation et le retournement en une étape.

## Prérequis

Avant de commencer, assurez‑vous d'avoir :

- **Bibliothèque Aspose.PSD for Java** installée. Vous pouvez la télécharger et consulter la **référence complète de l'API** [full API reference](https://reference.aspose.com/psd/java/).  
- Un environnement de développement Java (JDK 8 ou supérieur).  
- Un fichier PSD d'exemple que vous souhaitez faire pivoter. Mettez à jour la variable `sourceFile` dans le code avec le chemin correct vers votre fichier.  

## Importer les packages

Les classes `Image`, `RotateFlipType` et `JpegOptions` sont requises pour charger, transformer et enregistrer le fichier.  

`Image` est la classe principale représentant un document PSD en mémoire.  
`RotateFlipType` énumère les opérations de rotation et de retournement prises en charge.  
`JpegOptions` configure les paramètres de sortie JPEG tels que la qualité.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Comment convertir PSD en JPEG après rotation ?

Chargez le PSD source, appliquez une rotation de 270 degrés, puis enregistrez‑le immédiatement en JPEG. Ce flux en trois étapes s'exécute en moins d'une seconde pour des images typiques de 10 MP sur un CPU moderne, ce qui le rend idéal pour les travaux par lots à haut débit. En ne traitant que les données d'image nécessaires, la consommation de mémoire reste faible, et le JPEG résultant conserve la fidélité visuelle tout en réduisant la taille du fichier.

### Étape 1 : Charger le fichier PSD

`Image` est la classe principale d'Aspose.PSD qui représente un document PSD unique en mémoire. L'instanciation ne lit que les informations d'en‑tête, maintenant ainsi une faible utilisation de la mémoire.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Étape 2 : Faire pivoter l’image de 270 degrés

`rotateFlip` effectue la rotation spécifiée et le retournement optionnel sur l'image. `RotateFlipType.Rotate270FlipNone` fait pivoter le canevas de 270 degrés dans le sens horaire tout en laissant l'orientation de l'image inchangée.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Astuce pro :** Si vous devez également retourner l'image horizontalement ou verticalement, choisissez un autre `RotateFlipType` tel que `Rotate90FlipX` ou `Rotate180FlipY`.

### Étape 3 : Convertir PSD en JPEG et enregistrer

`JpegOptions` définit les paramètres spécifiques au JPEG tels que la qualité de compression. La méthode `save` écrit l'image transformée sur le disque dans le format souhaité.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

Le fichier `RotatedImage_out.jpg` contient maintenant le contenu PSD original pivoté de 270 degrés et enregistré en JPEG.

## Pourquoi cela importe aux développeurs

Pouvoir **retourner une image** et **faire pivoter les calques PSD** programmatiquement élimine le besoin de licences coûteuses de logiciels de bureau et permet des pipelines entièrement automatisés. Aspose.PSD traite des documents de plusieurs centaines de pages en moins de 2 secondes sur un serveur typique, et sa conception à faible consommation de mémoire vous permet d'exécuter des milliers de conversions en parallèle sans provoquer de pression sur le ramasse‑miettes.

## Problèmes courants et solutions

| Problème | Solution |
|----------|----------|
| **L'image apparaît à l'envers** | Vérifiez que vous avez utilisé `Rotate270FlipNone`. Pour une rotation de 90 degrés dans le sens horaire, utilisez `Rotate90FlipNone`. |
| **Le fichier de sortie est corrompu** | Assurez‑vous que le dossier de destination existe et que vous avez les permissions d'écriture. |
| **Exception de licence** | Installez une licence Aspose.PSD temporaire ou permanente avant de charger l'image en production. |

## Questions fréquemment posées

**Q : Aspose.PSD est‑il compatible avec différents formats d'image ?**  
R : Oui, Aspose.PSD prend en charge PSD, JPEG, PNG, BMP, GIF, TIFF, et de nombreux autres formats raster.

**Q : Puis‑je appliquer des rotations personnalisées, pas seulement les retournements prédéfinis ?**  
R : Absolument ! Bien que `RotateFlipType` propose des angles courants, vous pouvez enchaîner plusieurs appels ou utiliser des matrices de transformation pour des angles arbitraires.

**Q : Comment convertir le PSD pivoté vers un autre format, comme PNG ?**  
R : Remplacez `JpegOptions` par `PngOptions` (ou la classe d'options appropriée) dans la méthode `save`.

**Q : Où puis‑je trouver un support ou une assistance supplémentaires ?**  
R : Pour l'aide communautaire, visitez le [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34). Vous pouvez également parcourir les discussions sur le forum Aspose.PSD pour plus d'exemples.

**Q : Un essai gratuit est‑il disponible ?**  
R : Oui, vous pouvez explorer Aspose.PSD avec un [free trial](https://releases.aspose.com/).

**Q : Comment obtenir une licence temporaire ?**  
R : Si vous avez besoin d'une licence temporaire, vous pouvez en obtenir une via la page **licence temporaire** : [temporary license](https://purchase.aspose.com/temporary-license/).

**Dernière mise à jour :** 2026-12-06  
**Testé avec :** Aspose.PSD for Java 24.12  
**Auteur :** Aspose  

## Tutoriels associés

- [Convertir PSD en formats d'image raster avec Aspose.PSD pour Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Convertir PSD en PNG et faire pivoter les calques dans les fichiers PSD avec Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Comment faire pivoter une image en Java avec Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}