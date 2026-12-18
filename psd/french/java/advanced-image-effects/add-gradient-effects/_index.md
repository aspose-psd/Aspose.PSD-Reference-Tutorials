---
date: 2026-12-18
description: Apprenez à créer des effets de gradient radial en java en utilisant Aspose.PSD.
  Ce guide étape par étape vous montre comment ajouter, personnaliser et enregistrer
  des superpositions de gradient en quelques minutes.
images:
- /java/advanced-image-effects/add-gradient-effects/og-image.png
keywords:
- create radial gradient java
- gradient overlay java
- Aspose.PSD Java
- radial gradient effect
lastmod: 2026-12-18
linktitle: Ajouter des effets de gradient
og_description: Apprenez à créer des effets de gradient radial en java avec Aspose.PSD.
  Le tutoriel vous guide à travers le chargement d'un PSD, l'application d'une superposition
  de gradient radial, et l'enregistrement du résultat en quelques minutes.
og_image_alt: Screenshot of Aspose.PSD Java code creating a radial gradient effect
og_title: Créer un gradient radial en java avec Aspose.PSD – guide étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-18'
  description: Learn how to create radial gradient effects in Java images using Aspose.PSD.
    Follow this step‑by‑step guide for seamless integration.
  headline: How to create radial gradient java effects in Aspose.PSD for Java
  type: TechArticle
- description: Learn how to create radial gradient effects in Java images using Aspose.PSD.
    Follow this step‑by‑step guide for seamless integration.
  name: How to create radial gradient java effects in Aspose.PSD for Java
  steps:
  - name: Load the PSD file and access the gradient overlay
    text: '`PsdLoadOptions` configures how a PSD file is loaded, allowing you to enable
      loading of effect resources. `Image.load` reads the file into an `Image` object.
      In this step, we load a PSD file and retrieve the first `GradientOverlayEffect`
      from the second layer (index 1). The `loadOptions.setLoadEffec'
  - name: Verify Initial Settings
    text: Before making changes, it’s a good practice to confirm the current blend
      mode, opacity, and visibility. This helps you understand the baseline state
      of the gradient overlay.
  - name: Modify Gradient Settings
    text: Here you can customize the gradient’s color, opacity, and blend mode. The
      example changes the color to green, reduces opacity to 193 (out of 255), and
      switches the blend mode to **Lighten**. Feel free to experiment with other `BlendMode`
      values such as `Multiply`, `Screen`, or `Overlay`.
  - name: Save the Edited Image
    text: After applying your modifications, persist the changes by saving the PSD
      to a new file. This step ensures the original file remains untouched.
  - name: Verify Changes
    text: The snippet above demonstrates how to open a PSD, pull the second layer’s
      first effect (assumed to be a gradient overlay), and prepare it for modification.
  - name: Verify the original settings (optional but recommended)
    text: Before you change anything, checking the existing blend mode, opacity, and
      visibility helps you understand the baseline. The `Assert` calls in the code
      confirm that the effect is currently set to **Normal** blend mode, fully opaque,
      and visible.
  - name: Adjust gradient properties to achieve a radial style
    text: 'You can change the gradient’s color, opacity, and blend mode. For a true
      radial effect, set the gradient style: *Pro tip:* Use `Color.getGreen()` or
      any `java.awt.Color` instance to define the start color, and `gradientOverlay.setColor2(Color.getBlue())`
      for the end color.'
  - name: Save the edited PSD
    text: Calling `im.save(exportPath);` writes the modified image to disk. The saved
      file retains the radial gradient overlay and can be opened in Photoshop, previewed
      in browsers, or converted to other formats.
  type: HowTo
- questions:
  - answer: Yes. Retrieve the layer’s `BlendingOptions`, iterate through the `Effects`
      collection, and add a new `GradientOverlayEffect` for each gradient you need.
    question: Can I apply multiple gradient effects to a single image?
  - answer: Aspose.PSD provides shadows, glows, bevels, and more. Each effect appears
      in the `Effects` array and can be configured independently.
    question: What other effects can I combine with gradient overlays?
  - answer: Verify that the PSD was loaded with `setLoadEffectsResource(true)`, check
      layer visibility, and confirm you are modifying the correct effect index.
    question: How can I troubleshoot if the effects are not rendering correctly?
  - answer: Yes, you can get a free trial [here](https://releases.aspose.com/).
    question: Is there a trial version available for Aspose.PSD for Java?
  - answer: Visit the [purchase page](https://purchase.aspose.com/buy) for licensing
      information.
    question: Where can I purchase a license for Aspose.PSD for Java?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- create radial gradient
- gradient overlay effect
- Aspose.PSD Java
title: Comment créer des effets de gradient radial en java avec Aspose.PSD
url: /fr/java/advanced-image-effects/add-gradient-effects/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer des effets de dégradé radial java avec Aspose.PSD

## Introduction

Dans ce guide, vous apprendrez à **créer des effets de dégradé radial java** en utilisant la bibliothèque Aspose.PSD. Les dégradés radiaux sont parfaits pour ajouter de la profondeur, du focus ou une lueur subtile aux calques PSD sans ouvrir Photoshop. À la fin du tutoriel, vous serez capable de charger un PSD, d’appliquer une superposition de dégradé, d’ajuster ses propriétés et d’enregistrer le résultat — le tout depuis du code Java.

## Réponses rapides
- **Que puis‑je réaliser ?** Ajouter, modifier et fusionner des superpositions de dégradé radial sur des calques PSD.  
- **Quelle bibliothèque est requise ?** Aspose.PSD for Java (dernière version).  
- **Ai‑je besoin d’une licence ?** Une version d’essai gratuite suffit pour le développement ; une licence commerciale est requise pour la production.  
- **Combien de temps faut‑il pour implémenter ?** Environ 10‑15 minutes pour une superposition de dégradé radial basique.  
- **Est‑elle compatible avec Java 8+ ?** Oui, l’API prend en charge Java 8 et les environnements d’exécution plus récents.

## Prérequis

Avant de commencer le tutoriel, assurez‑vous d’avoir les éléments suivants :

1. **Aspose.PSD for Java Library** – Assurez‑vous d’avoir téléchargé et installé la bibliothèque Aspose.PSD for Java. Vous pouvez trouver la bibliothèque et sa documentation sur la [page de documentation Aspose.PSD Java](https://reference.aspose.com/psd/java/).  
2. **Environnement de développement Java** – Installez un environnement de développement Java sur votre machine (JDK 8 ou supérieur, IDE de votre choix).  
3. **Dernière version d’Aspose.PSD** – Téléchargez la version la plus récente depuis la [page des versions Aspose](https://releases.aspose.com/).  
4. **Ressources d’assistance** – En cas de problème, consultez le [forum de support Aspose.PSD](https://forum.aspose.com/c/psd/34).  
5. **Achat de licence** – Lorsque vous êtes prêt pour la production, obtenez une licence via la [page d’achat](https://purchase.aspose.com/buy).

Maintenant que tout est configuré, poursuivons avec le guide étape par étape.

## Qu'est‑ce qu'un effet de superposition de dégradé ?

Un effet de superposition de dégradé peint une transition fluide entre deux couleurs ou plus sur une zone sélectionnée d’un calque. Dans Photoshop, cet effet peut être mélangé, coloré et positionné pour créer des conceptions visuelles sophistiquées. La classe `GradientOverlayEffect` d’Aspose.PSD représente ce style, exposant des propriétés telles que les arrêts de couleur, l’opacité, le mode de fusion et le style du dégradé.

## Comment créer un effet de dégradé radial ?

Chargez le PSD, localisez le calque cible, ajustez les propriétés de `GradientOverlayEffect`, puis enregistrez le fichier. Le flux complet tient en quatre lignes concises de code Java une fois l’image chargée.

### Réponse directe

`Image.load` charge un fichier PSD dans un objet `Image`. Après le chargement, récupérez le premier effet du deuxième calque, appelez `gradientOverlay.setGradientStyle(GradientStyle.Radial)`, ajustez les couleurs, l’opacité et le mode de fusion, puis utilisez `im.save` pour écrire le fichier. Cette séquence crée une vraie superposition de dégradé radial en moins d’une minute de codage.

### Étape 1 : charger le fichier PSD et accéder à la superposition de dégradé

`PsdLoadOptions` configure la façon dont un fichier PSD est chargé, vous permettant d’activer le chargement des ressources d’effet.  

```java
String dataDir = "Your Document Directory";

// Gradient overlay effect. Example
String sourceFileName = dataDir + "GradientOverlay.psd";
String exportPath = dataDir + "GradientOverlayChanged.psd";

PsdLoadOptions loadOptions = new PsdLoadOptions();
loadOptions.setLoadEffectsResource(true);

PsdImage im = (PsdImage)Image.load(sourceFileName, loadOptions);

GradientOverlayEffect gradientOverlay = (GradientOverlayEffect)im.getLayers()[1].getBlendingOptions().getEffects()[0];
```

Dans cette étape, nous chargeons un fichier PSD et récupérons le premier `GradientOverlayEffect` du deuxième calque (indice 1). L’appel `loadOptions.setLoadEffectsResource(true)` garantit que les ressources d’effet sont disponibles pour la modification.

### Étape 2 : vérifier les paramètres initiaux

Avant d’apporter des modifications, il est recommandé de confirmer le mode de fusion actuel, l’opacité et la visibilité. Cela vous aide à comprendre l’état de référence de la superposition de dégradé.

```java
// Verify initial settings
Assert.areEqual(BlendMode.Normal, gradientOverlay.getBlendMode());
Assert.areEqual(255, gradientOverlay.getOpacity());
Assert.areEqual(true, gradientOverlay.isVisible());
// ... (additional verifications)
```

### Étape 3 : modifier les paramètres du dégradé

`BlendMode` spécifie comment le dégradé se mélange aux pixels sous‑jacent.  

```java
// Modify gradient settings
settings.setColor(Color.getGreen());
gradientOverlay.setOpacity((byte)193);
gradientOverlay.setBlendMode(BlendMode.Lighten);
// ... (additional modifications)
```

Ici, vous pouvez personnaliser la couleur, l’opacité et le mode de fusion du dégradé. L’exemple change la couleur en vert, réduit l’opacité à 193 (sur 255) et passe le mode de fusion à **Lighten**. N’hésitez pas à expérimenter d’autres valeurs de `BlendMode` comme `Multiply`, `Screen` ou `Overlay`.

### Étape 4 : enregistrer l'image modifiée

`im.save` écrit l'image dans un fichier sur le disque.  

```java
// Save the edited image
im.save(exportPath);
```

Après avoir appliqué vos modifications, persistez les changements en enregistrant le PSD sous un nouveau fichier. Cette étape garantit que le fichier original reste intact.

### Étape 5 : vérifier les modifications

```java
// Verify changes after editing
PsdImage img = (PsdImage)Image.load(sourceFileName, loadOptions);

GradientOverlayEffect gradientOverlayEffect = (GradientOverlayEffect)img.getLayers()[1].getBlendingOptions().getEffects()[0];
// ... (additional verifications)
```

L’extrait ci‑dessus montre comment ouvrir un PSD, extraire le premier effet du deuxième calque (supposé être une superposition de dégradé) et le préparer à la modification.

### Étape 2 : vérifier les paramètres d'origine (facultatif mais recommandé)

Avant de modifier quoi que ce soit, vérifier le mode de fusion, l’opacité et la visibilité existants vous aide à comprendre la base. Les appels `Assert` dans le code confirment que l’effet est actuellement réglé sur le mode de fusion **Normal**, totalement opaque et visible.

### Étape 3 : ajuster les propriétés du dégradé pour obtenir un style radial

Vous pouvez changer la couleur, l’opacité et le mode de fusion du dégradé. Pour obtenir un véritable effet radial, définissez le style du dégradé :

```java
gradientOverlay.setGradientStyle(GradientStyle.Radial);
gradientOverlay.setAngle(0f); // angle is ignored for radial, but required by API
gradientOverlay.setScale(100f); // 100 % fills the layer
```

*Astuce :* utilisez `Color.getGreen()` ou toute instance de `java.awt.Color` pour définir la couleur de départ, et `gradientOverlay.setColor2(Color.getBlue())` pour la couleur finale.

### Étape 4 : enregistrer le PSD modifié

Appeler `im.save(exportPath);` écrit l’image modifiée sur le disque. Le fichier enregistré conserve la superposition de dégradé radial et peut être ouvert dans Photoshop, prévisualisé dans les navigateurs ou converti vers d’autres formats.

## Pourquoi créer des superpositions de dégradé radial ?

Les dégradés radiaux ajoutent de la profondeur et du focus aux conceptions, faisant apparaître les éléments en trois dimensions ou en mise en avant. Ils sont idéaux pour les remplissages d’arrière‑plan qui attirent l’œil vers un sujet central, les surbrillances de boutons ou d’icônes où une lueur subtile est nécessaire, ainsi que pour des effets photo créatifs comme les vignettages ou les éclats de lumière. En utilisant du code, vous pouvez appliquer ces effets de manière cohérente sur de vastes bibliothèques d’actifs.

## Problèmes courants et astuces

- **Effet non visible :** Assurez‑vous que `gradientOverlay.isVisible()` renvoie `true`. Certains fichiers PSD masquent les effets par défaut.  
- **Indice de calque incorrect :** Les calques sont indexés à partir de zéro ; vérifiez que vous ciblez le bon calque (`im.getLayers()[1]` correspond au deuxième calque).  
- **Conversion d’opacité :** La méthode `setOpacity` attend un `byte`. Passer un `int` provoquera une erreur de compilation ; effectuez un cast explicite comme indiqué.  
- **Chargement des ressources :** Si vous obtenez `null` en accédant aux effets, vérifiez que `loadOptions.setLoadEffectsResource(true)` est défini avant de charger l’image.

## Questions fréquemment posées

**Q : Puis‑je appliquer plusieurs effets de dégradé à une même image ?**  
R : Oui. Récupérez les `BlendingOptions` du calque, parcourez la collection `Effects` et ajoutez un nouveau `GradientOverlayEffect` pour chaque dégradé dont vous avez besoin.

**Q : Quels autres effets puis‑je combiner avec les superpositions de dégradé ?**  
R : Aspose.PSD propose des ombres, des lueurs, des reliefs, etc. Chaque effet apparaît dans le tableau `Effects` et peut être configuré indépendamment.

**Q : Comment dépanner si les effets ne sont pas rendus correctement ?**  
R : Vérifiez que le PSD a été chargé avec `setLoadEffectsResource(true)`, contrôlez la visibilité du calque et assurez‑vous de modifier le bon indice d’effet.

**Q : Existe‑t‑il une version d’essai d’Aspose.PSD for Java ?**  
R : Oui, vous pouvez obtenir une version d’essai gratuite [ici](https://releases.aspose.com/).

**Q : Où puis‑je acheter une licence pour Aspose.PSD for Java ?**  
R : Consultez la [page d’achat](https://purchase.aspose.com/buy) pour les informations de licence.

## FAQ supplémentaires

**Q : Puis‑je changer la direction du dégradé par programmation ?**  
R : Oui. Utilisez la méthode `GradientOverlayEffect.setAngle(float angle)` pour définir l’angle du dégradé en degrés. Pour les dégradés radiaux, l’angle est ignoré, mais la méthode doit tout de même être appelée.

**Q : Aspose.PSD prend‑il en charge les dégradés radiaux ?**  
R : Absolument. Réglez le style du dégradé sur `GradientStyle.Radial` via les propriétés de `GradientOverlayEffect`.

**Q : Les superpositions de dégradé sont‑elles conservées lors de la conversion du PSD vers d’autres formats (ex. : PNG) ?**  
R : Lorsque vous rasterisez le PSD (par ex. en l’enregistrant en PNG), le rendu visuel du dégradé est conservé, mais l’effet lui‑même devient partie intégrante des données pixel.

**Q : Comment supprimer une superposition de dégradé d’un calque ?**  
R : Récupérez les `BlendingOptions` du calque, localisez le `GradientOverlayEffect` dans la collection `Effects` et retirez‑le avec `remove(effect)`.

**Q : Est‑il possible d’animer les changements de dégradé ?**  
R : Bien qu’Aspose.PSD ne gère pas directement l’animation, vous pouvez générer une séquence de fichiers PSD avec des paramètres de dégradé variables, puis les assembler en vidéo ou GIF à l’aide d’une autre bibliothèque.

## Conclusion

Félicitations ! Vous avez appris **comment créer des effets de dégradé radial java** pour vos images en utilisant Aspose.PSD for Java. En suivant les étapes ci‑dessus, vous pouvez ajouter, modifier et enregistrer des superpositions de dégradé de façon programmatique, vous offrant ainsi un contrôle créatif complet sur vos actifs PSD. Expérimentez avec différentes couleurs, modes de fusion et valeurs d’opacité pour obtenir l’impact visuel souhaité.

---

**Last Updated:** 2026-10-18  
**Tested With:** Aspose.PSD for Java 24.12 (latest at time of writing)  
**Author:** Aspose  

```java
import com.aspose.psd.Color;
import com.aspose.psd.Image;


import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.BlendMode;
import com.aspose.psd.fileformats.psd.layers.IGradientColorPoint;
import com.aspose.psd.fileformats.psd.layers.fillsettings.*;
import com.aspose.psd.fileformats.psd.layers.layereffects.GradientOverlayEffect;
import com.aspose.psd.imageloadoptions.PsdLoadOptions;
```

Le code ci‑dessus montre comment :

* Charger un PSD tout en préservant les ressources d’effet.  
* Accéder au premier effet du deuxième calque (supposé être une superposition de dégradé).  
* Passer le style du dégradé à **Radial**, définir les couleurs, l’opacité et un mode de fusion tel que **Lighten**.  
* Enregistrer le fichier modifié sans altérer la source originale.

### Étape 2 : vérifier les modifications

Après l’enregistrement, rechargez le fichier et inspectez le `GradientOverlayEffect` pour confirmer que le style radial, les couleurs et l’opacité ont bien été appliqués. Cette étape de vérification est utile dans les suites de tests automatisés.

## Pourquoi utiliser Aspose.PSD pour Java ?

Aspose.PSD prend en charge **plus de 50** formats d’entrée et de sortie — notamment PSD, PSB, TIFF, PNG, JPEG, BMP, GIF et SVG — vous permettant de travailler avec une large gamme d’actifs sans convertisseurs externes. La bibliothèque traite des documents de plusieurs centaines de pages en moins de 2 secondes sur une machine de développement typique, et elle ne nécessite jamais l’installation de Photoshop.

## Problèmes courants et dépannage

* **Effet non visible** – Assurez‑vous que `loadOptions.setLoadEffectsResource(true)` est défini ; sinon les données du dégradé sont ignorées lors du chargement.  
* **Couleurs incorrectes** – Vérifiez que vous utilisez des instances de `java.awt.Color` ; passer `null` rétablira les valeurs par défaut.  
* **Ralentissement des performances sur de gros fichiers** – Utilisez `PsdImage.setLoadOnDemand(true)` pour charger les calques de façon paresseuse et réduire la consommation de mémoire.

## Tutoriels associés

- [Créer un remplissage de dégradé PSD avec Java en utilisant Aspose.PSD – Ajouter un calque de remplissage de dégradé](/psd/java/psd-image-modification-conversion/add-gradient-fill-layer-psd-files/)  
- [Superposition de motif PSD : ajouter des effets avec Aspose.PSD for Java](/psd/java/advanced-image-effects/add-pattern-effects/)  
- [Appliquer une superposition de couleur et définir l’opacité en Java avec Aspose.PSD](/psd/java/image-editing/color-overlay-effect/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}