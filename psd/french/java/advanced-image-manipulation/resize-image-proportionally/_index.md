---
date: 2026-12-12
description: Apprenez à redimensionner une image et à convertir un PSD en PNG avec
  Aspose.PSD pour Java, en abordant la mise en cache, la mise à l'échelle proportionnelle
  et l'export PNG.
keywords:
- convert psd to png
- save psd as png
- how to cache image
- resize image without distortion
- proportional image scaling
lastmod: 2026-12-12
linktitle: Convertir PSD en PNG et redimensionner proportionnellement
og_description: Apprenez à redimensionner une image et à convertir un PSD en PNG avec
  Aspose.PSD pour Java, une solution rapide de conversion d'images java avec mise
  à l'échelle proportionnelle.
og_image_alt: Developer guide showing PSD to PNG conversion and proportional resizing
  using Aspose.PSD in Java
og_title: Comment redimensionner une image et convertir un PSD en PNG avec Aspose.PSD
schemas:
- author: Aspose
  dateModified: '2026-12-12'
  description: Learn how to resize image and convert PSD to PNG with Aspose.PSD for
    Java, covering caching, resizing, and PNG export.
  headline: How to resize image and convert PSD to PNG with Aspose.PSD
  type: TechArticle
- description: Learn how to resize image and convert PSD to PNG with Aspose.PSD for
    Java, covering caching, resizing, and PNG export.
  name: How to resize image and convert PSD to PNG with Aspose.PSD for Java
  steps:
  - name: '**Java Development Kit (JDK)** – Java 8 or later installed.'
    text: '**Java Development Kit (JDK)** – Java 8 or later installed.'
  - name: '**Aspose.PSD for Java** – download the latest JAR from the official site [Aspose.PSD
      for Java download page](https://releases.aspose.com/psd/java/).'
    text: '**Aspose.PSD for Java** – download the latest JAR from the official site [Aspose.PSD
      for Java download page](https://releases.aspose.com/psd/java/).'
  - name: A sample PSD file (`sample.psd`) placed in a directory you can reference
      from your project.
    text: A sample PSD file (`sample.psd`) placed in a directory you can reference
      from your project.
  type: HowTo
- questions:
  - answer: Aspose.PSD supports PSD, PNG, JPEG, BMP, GIF, and many more. See the full
      list in the [documentation](https://reference.aspose.com/psd/java/). For the
      full API reference, see the guide **here**.
    question: Is Aspose.PSD compatible with all image formats?
  - answer: Yes. Purchase a commercial license on the [Aspose store](https://purchase.aspose.com/buy).
    question: Can I use Aspose.PSD for commercial projects?
  - answer: Absolutely – request a [temporary license request page](https://purchase.aspose.com/temporary-license/)
      for evaluation purposes.
    question: Are temporary licenses available for testing?
  - answer: The [Aspose.PSD forum](https://forum.aspose.com/c/psd/34) is a great place
      to ask questions and share solutions.
    question: Where can I find community support?
  - answer: Detailed API docs are available [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/).
    question: How do I access the full API reference?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- convert PSD
- Aspose.PSD
- Java image processing
- image resizing
- PSD to PNG
title: Comment redimensionner une image et convertir un PSD en PNG avec Aspose.PSD
url: /fr/java/advanced-image-manipulation/resize-image-proportionally/
weight: 17
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment redimensionner une image et convertir PSD en PNG avec Aspose.PSD

## Introduction

Si vous devez **convert PSD to PNG** tout en conservant le rapport d'aspect d'origine, et que vous vous demandez également **how to resize image** sans perdre en qualité, vous êtes au bon endroit. Dans ce **Aspose.PSD Java** tutoriel nous parcourrons un **java image processing tutorial** complet qui vous montre **how to resize image** proportionnellement, mettez en cache l'image pour des performances optimales, et enfin enregistrez le résultat au format PNG. À la fin, vous serez capable d'intégrer ce flux de travail dans n'importe quel pipeline de traitement d'images basé sur Java.

## Réponses rapides

- **Aspose.PSD peut‑il convertir PSD en PNG ?** Oui – chargez simplement le PSD et enregistrez‑le avec `PngOptions`.
- **La bibliothèque prend‑elle en charge le redimensionnement proportionnel ?** Absolument ; utilisez `resizeWidthProportionally` et `resizeHeightProportionally`.
- **Dois‑je mettre en cache l'image d'abord ?** Le cache (`image.cacheData()`) améliore les performances pour les gros fichiers PSD.
- **Quelle version de Java est requise ?** Java 8 ou version ultérieure est entièrement prise en charge.
- **Une licence est‑elle nécessaire pour la production ?** Oui, une licence commerciale supprime les filigranes d'évaluation.

## Qu’est‑ce que « convert PSD to PNG » et pourquoi est‑ce important ?

**Convert PSD to PNG** signifie transformer un document Photoshop à calques en un fichier PNG à couche unique, sans perte, qui préserve la transparence et la fidélité visuelle. Cette conversion vous permet de partager des conceptions sans nécessiter Photoshop, de créer des actifs prêts pour le web et des vignettes, et de décharger les gros fichiers PSD des navigateurs clients tout en maintenant la qualité requise pour les composants UI et le branding.

## Pourquoi redimensionner une image proportionnellement en Java ?

Redimensionner une image **sans distorsion** conserve le rapport largeur‑hauteur d'origine, de sorte que les graphiques conservent leur apparence prévue sur n'importe quelle taille d'écran. Les méthodes de mise à l'échelle proportionnelle d'Aspose.PSD calculent automatiquement la dimension manquante, éliminant les calculs manuels et le risque d'images étirées ou écrasées.

## Pourquoi cela importe‑t‑il pour les développeurs

Pour les développeurs, le redimensionnement proportionnel et la conversion PSD‑vers‑PNG réduisent la consommation de mémoire et améliorent les temps de chargement, garantissant que les applications gèrent efficacement les gros graphiques. En redimensionnant les images tôt, vous maintenez une cohérence de rendu UI sur tous les appareils et éliminez le besoin de Photoshop sur les serveurs de build, ce qui simplifie le déploiement et réduit les coûts opérationnels.

- **Réduction de la taille du fichier PSD** – Réduire un PSD de 200 Mo à 50 Mo diminue l'utilisation de la mémoire jusqu'à 75 % et accélère le traitement en aval.  
- **Rendu UI cohérent** – Le redimensionnement proportionnel garantit que les icônes et graphiques conservent leur équilibre visuel sur tous les appareils.  
- **Pas de dépendance à Photoshop** – Vous pouvez exécuter ces opérations sur un serveur ou dans un pipeline CI sans installer Photoshop.

## Prérequis

1. **Java Development Kit (JDK)** – Java 8 ou version ultérieure installé.  
2. **Aspose.PSD for Java** – téléchargez le dernier JAR depuis la page officielle [Aspose.PSD for Java download page](https://releases.aspose.com/psd/java/).  
3. Un fichier PSD d'exemple (`sample.psd`) placé dans un répertoire que vous pouvez référencer depuis votre projet.

## Importer les packages

La classe `PsdImage` est l'objet de haut niveau d'Aspose.PSD qui représente un fichier PSD unique en mémoire. Importez les espaces de noms nécessaires pour travailler avec le chargement, le cache, le redimensionnement et l'export PNG.

```java
import com.aspose.psd.Image;
import com.aspose.psd.imageoptions.PngOptions;
```

## Étape 1 : charger l’image PSD

**Réponse directe :** Chargez le fichier source avec `new PsdImage("sample.psd")` ; puis appelez `image.cacheData()` pour pré‑charger les données de l'image, ce qui évite les lectures disque répétées lors des opérations ultérieures.

`cacheData()` charge l'intégralité du PSD en mémoire, permettant un traitement ultérieur plus rapide. La méthode `cacheData()` lit le document complet en mémoire, accélérant le traitement ultérieur pour les gros fichiers. Commencez par charger le PSD source. Si le fichier est volumineux, mettre en cache les données de l'image réduit la charge mémoire lors des opérations suivantes.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

Image image = Image.load(sourceFile);

if (!image.isCached()) {
    // Image caching java – improves performance for large files
    image.cacheData();
}
```

## Étape 2 : redimensionner l’image proportionnellement (java)

**Réponse directe :** Appelez `image.resizeWidthProportionally(targetWidth)` (ou `resizeHeightProportionally`) pour réduire l'image tout en préservant automatiquement le rapport d'aspect d'origine.

`resizeWidthProportionally(int targetWidth)` met à l'échelle la largeur de l'image et calcule automatiquement la hauteur correspondante pour conserver le rapport d'aspect original. Décidez maintenant des nouvelles dimensions. Dans cet exemple nous réduisons l'image à **la moitié** de sa taille originale tout en conservant le rapport d'aspect. Vous pouvez ajuster la largeur ou la hauteur cible selon vos besoins.

La méthode `resizeWidthProportionally` calcule la hauteur correspondante en fonction du ratio original, de sorte que l'image est redimensionnée **sans distorsion**. Utilisez l'une ou l'autre méthode — Aspose.PSD gère la dimension complémentaire pour vous.

```java
int newWidth = image.getWidth() / 2;
image.resizeWidthProportionally(newWidth);

int newHeight = image.getHeight() / 2;
image.resizeHeightProportionally(newHeight);
```

> **Astuce :** Utilisez soit `resizeWidthProportionally` *soit* `resizeHeightProportionally` — la bibliothèque calcule automatiquement l'autre dimension pour garder l'image proportionnelle.

## Étape 3 : enregistrer l’image redimensionnée au format PNG

**Réponse directe :** Créez une instance `PngOptions`, assignez‑la à l'image, puis invoquez `image.save("output.png", pngOptions)` pour écrire le fichier redimensionné au format PNG.

`PngOptions` spécifie les paramètres d'export PNG tels que le niveau de compression et la profondeur de couleur. Enfin, exportez l'image redimensionnée au format PNG. Cette étape finalise le flux de travail **convert PSD to PNG**.

Lorsque le code s'exécute, vous trouverez un fichier PNG qui fait moitié moins que le PSD original, avec la même qualité visuelle et aucune distorsion.

```java
String destName = dataDir + "SimpleResizeImageProportionally_out.png";
image.save(destName, new PngOptions());
```

Lorsque le code s'exécute, vous trouverez un fichier PNG qui fait moitié moins que le PSD original, avec la même qualité visuelle et aucune distorsion.

## Redimensionner une image sans distorsion avec Aspose.PSD

Aspose.PSD prend en charge plus de 30 formats d’entrée et de sortie—y compris PSD, PNG, JPEG, BMP, GIF et TIFF—vous permettant de vous appuyer sur une seule bibliothèque pour les tâches de **java image conversion**. Ses algorithmes de mise à l'échelle proportionnelle garantissent que l'image de sortie conserve le rapport d'aspect original, éliminant toute distorsion qui surviendrait autrement avec des calculs manuels de largeur‑hauteur.

## Problèmes courants et solutions

| Problème | Cause | Solution |
|----------|-------|----------|
| **OutOfMemoryError** | Grand PSD non mis en cache | Appelez `image.cacheData()` avant le redimensionnement |
| **Blank PNG output** | Chemin de fichier incorrect | Vérifiez `dataDir` et les permissions d'écriture |
| **Aspect ratio looks off** | Utilisation manuelle simultanée de la largeur et de la hauteur | Utilisez les méthodes proportionnelles fournies par Aspose.PSD |

## Conseils pour réduire la taille d’un fichier PSD

- **Supprimez les calques inutiles** avant de charger le fichier.  
- **Redimensionnez proportionnellement** comme montré ci‑dessus pour réduire les dimensions tôt.  
- **Enregistrez en PNG avec une profondeur de couleur appropriée** afin d'éviter les données superflues.

## Questions fréquentes

**Q : Aspose.PSD est‑il compatible avec tous les formats d’image ?**  
R : Aspose.PSD prend en charge PSD, PNG, JPEG, BMP, GIF et bien d’autres. Consultez la liste complète dans la [documentation](https://reference.aspose.com/psd/java/). Pour la référence API complète, voir le guide **ici**.

**Q : Puis‑je utiliser Aspose.PSD pour des projets commerciaux ?**  
R : Oui. Achetez une licence commerciale sur la [boutique Aspose](https://purchase.aspose.com/buy).

**Q : Des licences temporaires sont‑elles disponibles pour les tests ?**  
R : Absolument — demandez une [page de licence temporaire](https://purchase.aspose.com/temporary-license/) pour les évaluations.

**Q : Où puis‑je trouver du support communautaire ?**  
R : Le [forum Aspose.PSD](https://forum.aspose.com/c/psd/34) est un excellent endroit pour poser des questions et partager des solutions.

**Q : Comment accéder à la référence API complète ?**  
R : La documentation détaillée est disponible sur la [référence API Java Aspose.PSD](https://reference.aspose.com/psd/java/).

## Conclusion

Vous savez maintenant comment **convert PSD to PNG**, **redimensionner une image proportionnellement**, et gérer le cache efficacement avec Aspose.PSD pour Java. Intégrez ces étapes dans vos propres applications pour offrir un traitement d'image rapide et de haute qualité sans dépendre d'installations Photoshop natives. Cette approche **aspose psd java** constitue une partie fiable de tout **java image processing tutorial** et vous aide à garder la taille des fichiers PSD sous contrôle tout en préservant la fidélité visuelle.

---

**Last Updated:** 2026-12-12  
**Tested With:** Aspose.PSD 24.12 for Java  
**Author:** Aspose



## Tutoriels associés

- [Redimensionnement simple avec Aspose.PSD – Bibliothèque de manipulation d'images Java](/psd/java/basic-image-operations/simple-resizing/)
- [Redimensionner une image Java - Utilisation de l'énumération Resize Type dans Aspose.PSD pour Java](/psd/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/)
- [Mise à l'échelle d'image haute qualité avec le Bicubic Resampler dans Aspose.PSD pour Java](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}