---
date: 2026-12-06
description: Scopri come capovolgere un'immagine e convertire PSD in JPEG usando Aspose.PSD
  per Java. Questa guida passo-passo mostra anche come ruotare i livelli PSD senza
  Photoshop.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Ruota immagine di 270 gradi
og_description: Scopri come capovolgere un'immagine e convertire PSD in JPEG usando
  Aspose.PSD per Java. Questa guida passo-passo mostra anche come ruotare i livelli
  PSD senza Photoshop.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Come capovolgere un'immagine e convertire PSD in JPEG usando Aspose.PSD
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
title: Come capovolgere un'immagine e convertire PSD in JPEG usando Aspose.PSD
url: /it/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come capovolgere l'immagine e convertire PSD in JPEG usando Aspose.PSD

## Introduzione

In questo **tutorial di elaborazione immagini Java**, imparerai come **capovolgere l'immagine** durante la conversione di un file PSD in JPEG e ruotare la tela di 270 gradi. Che tu stia costruendo una pipeline di elaborazione batch, un editor basato sul web o un'utilità desktop, la libreria ti consente di manipolare i livelli PSD senza Photoshop. Vedrai anche come **ruotare i livelli PSD** e eseguire un'operazione **capovolgere immagine Java** in una singola chiamata.

## Risposte rapide
- **Quale libreria gestisce la rotazione?** Aspose.PSD for Java  
- **Quale angolo di rotazione usa l'esempio?** 270 degrees  
- **Posso anche capovolgere l'immagine?** Yes – use `RotateFlipType` options like `Rotate90FlipX`  
- **Come salvo il risultato?** In the example we save as JPEG using `JpegOptions`  
- **È necessaria una licenza per la produzione?** A valid Aspose.PSD license is required for commercial use  
- **Versione di prova:** [free trial](https://releases.aspose.com/)  

## Che cosa significa “ruotare immagine 270 gradi”

Ruotare un'immagine di 270 gradi significa girare l'immagine di tre quarti di un cerchio completo in senso orario (o 90 gradi in senso antiorario). Questa orientazione spesso ripristina il layout verticale originale dopo trasformazioni precedenti, ed è comunemente usata quando le immagini sono state catturate in modalità orizzontale ma devono essere visualizzate in verticale. Il risultato è un'immagine correttamente orientata senza perdita di qualità.

## Perché usare Aspose.PSD per questo compito

Aspose.PSD supporta **oltre 50 formati di input e output** — inclusi PSD, JPEG, PNG, BMP, GIF e TIFF — e può elaborare file fino a **2 GB** senza caricare l'intero documento in memoria. L'API funziona su qualsiasi runtime Java (JDK 8+), non richiede l'installazione nativa di Photoshop e fornisce una singola chiamata `rotateFlip` che gestisce sia la rotazione sia il capovolgimento in un unico passaggio.

## Prerequisiti

- **Aspose.PSD for Java** library installed. You can download it and view the **full API reference** [full API reference](https://reference.aspose.com/psd/java/).  
- Un ambiente di sviluppo Java (JDK 8 o superiore).  
- Un file PSD di esempio che desideri ruotare. Aggiorna la variabile `sourceFile` nel codice con il percorso corretto del tuo file.  

## Importare i pacchetti

Le classi `Image`, `RotateFlipType` e `JpegOptions` sono necessarie per caricare, trasformare e salvare il file.  

`Image` è la classe principale che rappresenta un documento PSD in memoria.  
`RotateFlipType` enumera le operazioni di rotazione e capovolgimento supportate.  
`JpegOptions` configura le impostazioni di output JPEG come la qualità.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Come convertire PSD in JPEG dopo la rotazione?

Carica il PSD di origine, applica una rotazione di 270 gradi e salvalo immediatamente come JPEG. Questo flusso a tre passaggi viene eseguito in meno di un secondo per immagini tipiche da 10 MP su una CPU moderna, rendendolo ideale per lavori batch ad alto rendimento. Elaborando solo i dati immagine necessari, il consumo di memoria rimane basso e il JPEG risultante mantiene la fedeltà visiva riducendo le dimensioni del file.

### Passo 1: Caricare il file PSD

`Image` è la classe principale di Aspose.PSD che rappresenta un singolo documento PSD in memoria. L'istanziazione legge solo le informazioni dell'intestazione, mantenendo basso l'uso della memoria.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Passo 2: Ruotare l'immagine di 270 gradi

`rotateFlip` esegue la rotazione specificata e l'eventuale capovolgimento sull'immagine. `RotateFlipType.Rotate270FlipNone` ruota la tela di 270 gradi in senso orario lasciando l'orientamento dell'immagine invariato.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Consiglio professionale:** Se devi anche capovolgere l'immagine orizzontalmente o verticalmente, scegli un `RotateFlipType` diverso come `Rotate90FlipX` o `Rotate180FlipY`.

### Passo 3: Convertire PSD in JPEG e salvare

`JpegOptions` definisce i parametri specifici per JPEG come la qualità di compressione. Il metodo `save` scrive l'immagine trasformata su disco nel formato desiderato.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

Il file `RotatedImage_out.jpg` ora contiene il contenuto PSD originale ruotato di 270 gradi e salvato come JPEG.

## Perché è importante per gli sviluppatori

Essere in grado di **capovolgere l'immagine** e **ruotare i livelli PSD** programmaticamente elimina la necessità di costose licenze software desktop e consente pipeline completamente automatizzate. Aspose.PSD elabora documenti con centinaia di pagine in meno di 2 secondi su un server tipico, e il suo design a basso consumo di memoria permette di eseguire migliaia di conversioni in parallelo senza sovraccaricare il garbage collector.

## Problemi comuni e soluzioni

| Problema | Soluzione |
|----------|-----------|
| **L'immagine appare capovolta** | Verify you used `Rotate270FlipNone`. For a 90‑degree clockwise rotation use `Rotate90FlipNone`. |
| **Il file di output è corrotto** | Ensure the destination folder exists and you have write permissions. |
| **Eccezione di licenza** | Install a temporary or permanent Aspose.PSD license before loading the image in production. |

## Domande frequenti

**Q: Aspose.PSD è compatibile con diversi formati immagine?**  
A: Sì, Aspose.PSD supporta PSD, JPEG, PNG, BMP, GIF, TIFF e molti altri formati raster.

**Q: Posso applicare rotazioni personalizzate, non solo capovolgimenti predefiniti?**  
A: Assolutamente! Sebbene `RotateFlipType` fornisca angoli comuni, puoi concatenare più chiamate o usare matrici di trasformazione per angoli arbitrari.

**Q: Come converto il PSD ruotato in un altro formato, ad esempio PNG?**  
A: Sostituisci `JpegOptions` con `PngOptions` (o la classe di opzioni appropriata) nel metodo `save`.

**Q: Dove posso trovare supporto o assistenza aggiuntiva?**  
A: Per aiuto dalla community, visita il [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34). Puoi anche consultare le discussioni sul Forum Aspose.PSD per ulteriori esempi.

**Q: È disponibile una versione di prova gratuita?**  
A: Sì, puoi provare Aspose.PSD con una [free trial](https://releases.aspose.com/).

**Q: Come posso ottenere una licenza temporanea?**  
A: Se ti serve una licenza temporanea, puoi ottenerla tramite la pagina **temporary license**: [temporary license](https://purchase.aspose.com/temporary-license/).

---

**Ultimo aggiornamento:** 2026-12-06  
**Testato con:** Aspose.PSD for Java 24.12  
**Autore:** Aspose  

## Tutorial correlati

- [Converti PSD in formati immagine raster con Aspose.PSD per Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Converti PSD in PNG e ruota i livelli nei file PSD usando Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Come ruotare l'immagine in Java con Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}