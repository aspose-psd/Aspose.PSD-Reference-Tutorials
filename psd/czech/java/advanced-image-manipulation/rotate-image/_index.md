---
date: 2026-12-06
description: Naučte se, jak převrátit obrázek a převést PSD na JPEG pomocí Aspose.PSD
  pro Java. Tento podrobný návod také ukazuje, jak otočit vrstvy PSD bez Photoshopu.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Otočit obrázek o 270 stupňů
og_description: Naučte se, jak převrátit obrázek a převést PSD na JPEG pomocí Aspose.PSD
  pro Java. Tento podrobný návod také ukazuje, jak otočit vrstvy PSD bez Photoshopu.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Jak převrátit obrázek a převést PSD na JPEG pomocí Aspose.PSD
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
title: Jak převrátit obrázek a převést PSD na JPEG pomocí Aspose.PSD
url: /cs/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak otočit obrázek a převést PSD na JPEG pomocí Aspose.PSD

## Úvod

V tomto **Java tutoriálu pro zpracování obrázků** se naučíte, jak **otočit obrázek** při převodu souboru PSD na JPEG a otočit plátno o 270 stupňů. Ať už vytváříte dávkový zpracovatelský řetězec, webový editor nebo desktopovou utilitu, knihovna vám umožní manipulovat s vrstvami PSD bez Photoshopu. Také uvidíte, jak **otočit vrstvy PSD** a provést operaci **otočit obrázek v Javě** jedním voláním.

## Rychlé odpovědi
- **Která knihovna provádí otáčení?** Aspose.PSD for Java  
- **Jaký úhel otáčení příklad používá?** 270 stupňů  
- **Mohu také obrázek otočit?** Ano – použijte možnosti `RotateFlipType` jako `Rotate90FlipX`  
- **Jak uložím výsledek?** V příkladu ukládáme jako JPEG pomocí `JpegOptions`  
- **Potřebuji licenci pro produkci?** Pro komerční použití je vyžadována platná licence Aspose.PSD  
- **Bezplatná zkušební verze:** [bezplatná zkušební verze](https://releases.aspose.com/)  

## Co znamená „otočit obrázek o 270 stupňů“?

Otočení obrázku o 270 stupňů znamená otočit obrázek o tři čtvrtiny plného kruhu po směru hodinových ručiček (nebo o 90 stupňů proti směru hodinových ručiček). Tento orientační směr často obnoví původní portrétní rozložení po předchozích transformacích a běžně se používá, když byly obrázky pořízeny v režimu na šířku, ale mají být zobrazeny v portrétu. Výsledkem je správně orientovaný vizuál bez ztráty kvality.

## Proč použít Aspose.PSD pro tento úkol?

Aspose.PSD podporuje **více než 50 vstupních a výstupních formátů** – včetně PSD, JPEG, PNG, BMP, GIF a TIFF – a dokáže zpracovat soubory až do **2 GB** bez načítání celého dokumentu do paměti. API funguje na jakémkoli Java runtime (JDK 8+), nevyžaduje nativní instalaci Photoshopu a poskytuje jedno volání `rotateFlip`, které zvládne jak otáčení, tak převracení v jednom kroku.

## Předpoklady

Před zahájením se ujistěte, že máte:

- **Aspose.PSD for Java** knihovna nainstalována. Můžete si ji stáhnout a zobrazit **úplnou referenci API** [full API reference](https://reference.aspose.com/psd/java/).  
- Java vývojové prostředí (JDK 8 nebo vyšší).  
- Ukázkový soubor PSD, který chcete otočit. Aktualizujte proměnnou `sourceFile` v kódu na správnou cestu k vašemu souboru.  

## Import balíčků

Třídy `Image`, `RotateFlipType` a `JpegOptions` jsou vyžadovány pro načtení, transformaci a uložení souboru.  

`Image` je základní třída představující PSD dokument v paměti.  
`RotateFlipType` vyjmenovává podporované operace otáčení a převracení.  
`JpegOptions` konfiguruje nastavení výstupu JPEG, jako je kvalita.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Jak převést PSD na JPEG po otočení?

Načtěte zdrojový PSD, aplikujte otáčení o 270 stupňů a okamžitě jej uložte jako JPEG. Tento tříkrokový proces běží za méně než sekundu pro typické 10‑MP obrázky na moderním CPU, což ho činí ideálním pro vysokokapacitní dávkové úlohy. Zpracováním pouze nezbytných dat obrázku zůstává spotřeba paměti nízká a výsledný JPEG zachovává vizuální věrnost při snížení velikosti souboru.

### Krok 1: Načíst soubor PSD

`Image` je základní třída Aspose.PSD, která představuje jeden PSD dokument v paměti. Její vytvoření načte pouze informace v hlavičce, čímž udržuje nízkou spotřebu paměti.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Krok 2: Otočit obrázek o 270 stupňů

`rotateFlip` provádí zadané otáčení a volitelné převrácení obrázku. `RotateFlipType.Rotate270FlipNone` otáčí plátno o 270 stupňů po směru hodinových ručiček, přičemž zachovává orientaci obrázku beze změny.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Tip:** Pokud také potřebujete obrázek převrátit horizontálně nebo vertikálně, vyberte jiný `RotateFlipType`, například `Rotate90FlipX` nebo `Rotate180FlipY`.

### Krok 3: Převést PSD na JPEG a uložit

`JpegOptions` definuje parametry specifické pro JPEG, jako je kvalita komprese. Metoda `save` zapíše transformovaný obrázek na disk v požadovaném formátu.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

Soubor `RotatedImage_out.jpg` nyní obsahuje původní obsah PSD otočený o 270 stupňů a uložený jako JPEG.

## Proč je to důležité pro vývojáře

Možnost programově **otočit obrázek** a **otočit vrstvy PSD** eliminuje potřebu drahých licencí desktopového softwaru a umožňuje plně automatizované pipeline. Aspose.PSD zpracuje dokumenty o stovkách stránek za méně než 2 sekundy na typickém serveru a jeho paměťově efektivní design umožňuje spouštět tisíce konverzí paralelně bez zatížení garbage collectoru.

## Časté problémy a řešení

| Problém | Řešení |
|---------|--------|
| **Obrázek se zobrazuje vzhůru nohama** | Ověřte, že jste použili `Rotate270FlipNone`. Pro otáčení o 90 stupňů po směru hodinových ručiček použijte `Rotate90FlipNone`. |
| **Výstupní soubor je poškozen** | Ujistěte se, že cílová složka existuje a máte oprávnění k zápisu. |
| **Výjimka licence** | Nainstalujte dočasnou nebo trvalou licenci Aspose.PSD před načtením obrázku v produkci. |

## Často kladené otázky

**Q: Je Aspose.PSD kompatibilní s různými formáty obrázků?**  
A: Ano, Aspose.PSD podporuje PSD, JPEG, PNG, BMP, GIF, TIFF a mnoho dalších rastrových formátů.

**Q: Mohu použít vlastní otáčení, ne jen předdefinované převrácení?**  
A: Určitě! Zatímco `RotateFlipType` poskytuje běžné úhly, můžete řetězit více volání nebo použít transformační matice pro libovolné úhly.

**Q: Jak převést otočený PSD do jiného formátu, například PNG?**  
A: V metodě `save` nahraďte `JpegOptions` třídou `PngOptions` (nebo příslušnou třídou možností).

**Q: Kde mohu najít další podporu nebo pomoc?**  
A: Pro komunitní pomoc navštivte [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34). Můžete také procházet diskuse na Aspose.PSD Forum pro další příklady.

**Q: Je k dispozici bezplatná zkušební verze?**  
A: Ano, můžete si vyzkoušet Aspose.PSD pomocí [bezplatné zkušební verze](https://releases.aspose.com/).

**Q: Jak získám dočasnou licenci?**  
A: Pokud potřebujete dočasnou licenci, můžete ji získat na stránce **dočasná licence**: [dočasná licence](https://purchase.aspose.com/temporary-license/).

---

**Poslední aktualizace:** 2026-12-06  
**Testováno s:** Aspose.PSD for Java 24.12  
**Autor:** Aspose  

## Související tutoriály

- [Převést PSD na rastrové formáty obrázků pomocí Aspose.PSD pro Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Převést PSD na PNG a otočit vrstvy v souborech PSD pomocí Javy](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Jak otočit obrázek v Javě pomocí Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}