---
date: 2026-12-18
description: Aprenda a redimensionar una imagen en Java con Aspose.PSD for Java. Esta
  guía paso a paso cubre Resize Type Enumeration, redimensionamiento de imágenes de
  alta calidad y cómo convertir PSD a JPEG.
keywords:
- resize image java
- resize without quality loss
- set image resolution
- image manipulation java
- how to resize image java
lastmod: 2026-12-18
linktitle: Redimensionar con Resize Type Enumeration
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
title: Cómo redimensionar una imagen en Java usando Resize Type Enumeration
url: /es/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo redimensionar imágenes en Java usando la enumeración Resize Type

## Introducción

Si buscas **how to resize image java** archivos de manera eficiente en un proyecto Java, Aspose.PSD for Java ofrece una API limpia y de alto rendimiento. En este tutorial recorreremos la carga de un PSD, la aplicación de la **Resize Type Enumeration** para redimensionar imágenes con alta calidad, y finalmente **convert PSD to JPEG**. Ya sea que estés construyendo un editor de escritorio o una canalización automatizada del lado del servidor, estos pasos te permiten controlar dimensiones, calidad y formato con solo unas pocas líneas de código.

## Respuestas rápidas
- **¿Qué biblioteca maneja resize image java?** Aspose.PSD for Java.  
- **¿Qué tipo de redimensionado ofrece la mejor calidad?** `ResizeType.LanczosResample`.  
- **¿Puedo convertir PSD a JPEG después de redimensionar?** Yes – simply save with `JpegOptions`.  
- **¿Necesito una licencia para producción?** A valid Aspose.PSD license is required for production use.  
- **¿Es este enfoque adecuado para lotes grandes?** Absolutely; the API processes files up to **2 GB** without loading the entire document into memory.

## Cómo redimensionar imágenes java usando la enumeración Resize Type

Carga tu PSD, elige el algoritmo LanczosResample, especifica el ancho y alto objetivo, y llama a `image.resize`. Esta llamada de una sola línea realiza un remuestreo de alta calidad mientras mantiene bajo el uso de memoria, completando típicamente una imagen de 2000 × 1500 en menos de **120 ms** en una CPU estándar de nivel servidor.

## ¿Qué es “how to resize image” en Java?

**How to resize image** se refiere a cambiar programáticamente las dimensiones de píxeles de una imagen mientras se preserva la fidelidad visual. El método `resize` de Aspose.PSD combinado con la enumeración `ResizeType` brinda control preciso sobre los algoritmos de escalado, permitiendo a los desarrolladores mantener la calidad en una amplia gama de archivos de origen y tamaños de destino.

## ¿Por qué usar la enumeración Resize Type?

`ResizeType` te permite seleccionar el algoritmo de remuestreo que mejor equilibra velocidad y calidad visual. Para la mayoría de los escenarios, **LanczosResample** ofrece resultados nítidos con un costo de rendimiento moderado, procesando una imagen de 2000 × 1500 en menos de 120 ms en una CPU típica de nivel servidor mientras mantiene los detalles de los bordes intactos. La API soporta **50+** formatos de entrada y salida y puede manejar documentos de cientos de páginas sin cargar todo el archivo en memoria.

## Requisitos previos

1. **Entorno de desarrollo Java** – JDK 8 o posterior instalado y configurado.  
2. **Biblioteca Aspose.PSD** – Descarga el JAR más reciente desde el [sitio web](https://releases.aspose.com/psd/java/).  
3. **Archivo PSD de muestra** – Usa el archivo [sample.psd](Your Document Directory/sample.psd) incluido con el SDK para pruebas prácticas.

## Importar paquetes

`Image` es la clase base para todos los tipos de imagen en Aspose.PSD. Añade las importaciones necesarias a tu archivo fuente Java:

```java
import com.aspose.psd.Image;
import com.aspose.psd.ResizeType;

import com.aspose.psd.imageoptions.JpegOptions;
```

También puedes experimentar con el archivo [sample.psd](Your Document Directory/sample.psd) que viene con el SDK.

## Paso 1: Cargar la imagen

### Ancla de definición
La clase `RasterImage` es el objeto central de Aspose.PSD que representa una imagen basada en raster cargada desde un archivo PSD.

Carga tu PSD en una instancia de `RasterImage` para que puedas manipular sus píxeles:

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

// Load an existing image into an instance of RasterImage class
Image image = Image.load(sourceFile);
```

## Paso 2: Redimensionar la imagen

`image.resize(width, height, resizeType)` redimensiona la imagen a las dimensiones especificadas usando el algoritmo elegido.

Ahora redimensiona la imagen cargada usando la **Resize Type Enumeration**. En este ejemplo usamos el método Lanczos Resample, que es ideal cuando **how to resize image** con alta calidad:

```java
image.resize(300, 300, ResizeType.LanczosResample);
```

## Paso 3: Guardar la imagen redimensionada

`image.save(path, options)` escribe la imagen en disco en el formato definido por las opciones proporcionadas.

Después de redimensionar, guarda la imagen con las dimensiones especificadas y el tipo de redimensionado elegido. Aquí también demostramos **convert psd to jpeg** guardando el resultado como un archivo JPEG:

```java
String destName = dataDir + "ResizingwithResizeTypeEnumeration_out.jpg";
image.save(destName, new JpegOptions());
```

## Problemas comunes y soluciones

- **Image appears blurry after resize** – Try a different `ResizeType` such as `Bicubic` or `NearestNeighbour` to see which yields the best visual result for your specific image.  
- **OutOfMemoryError on large PSD files** – Process the image in smaller chunks or increase the JVM heap size (`-Xmx` flag). Aspose.PSD can handle files up to **2 GB** without loading the entire document into memory.

## Preguntas frecuentes

### P1: ¿Es Aspose.PSD para Java adecuado tanto para proyectos pequeños como a gran escala?

A1: Absolutely! Aspose.PSD for Java is designed to cater to projects of all sizes, providing scalability and efficiency.

### P2: ¿Puedo usar un tipo de redimensionado diferente a Lanczos Resample?

A2: Yes, Aspose.PSD for Java offers various resize types, such as **NearestNeighbour**, **Bicubic**, and more. Consult the API docs for the full list.

### P3: ¿Dónde puedo encontrar soporte adicional para Aspose.PSD para Java?

A3: For any queries or assistance, visit the [foro de Aspose.PSD](https://forum.aspose.com/c/psd/34).

### P4: ¿Hay una versión de prueba gratuita disponible para Aspose.PSD para Java?

A4: Yes, you can access a **versión de prueba gratuita** [versión de prueba gratuita](https://releases.aspose.com/).

### P5: ¿Cómo puedo obtener una licencia temporal para Aspose.PSD para Java?

A5: To obtain a temporary license, visit the **página de licencia temporal** [página de licencia temporal](https://purchase.aspose.com/temporary-license/).

## Preguntas frecuentes

**Q: How do I programmatically convert a PSD file to JPEG without resizing?**  
A: Load the PSD with `Image.load`, then call `image.save("output.jpg", new JpegOptions());`.

**Q: Is it possible to maintain the original DPI when resizing?**  
A: Yes, you can set the `Resolution` property on the `Image` object before saving.

**Q: Can I chain multiple resize operations?**  
A: While you can call `resize` multiple times, it’s more efficient to calculate the final dimensions and resize once.

---

**Last Updated:** 2026-12-18  
**Tested With:** Aspose.PSD for Java 24.12  
**Author:** Aspose  

## Tutoriales relacionados

- [Redimensionamiento simple con Aspose.PSD – Biblioteca de manipulación de imágenes Java](/psd/java/basic-image-operations/simple-resizing/)
- [Escalado de imágenes de alta calidad con Bicubic Resampler en Aspose.PSD para Java](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)
- [Cómo convertir PSD a PNG y redimensionar proporcionalmente con Aspose.PSD para Java](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}