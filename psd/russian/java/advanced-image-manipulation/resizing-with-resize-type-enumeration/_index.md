---
date: 2026-12-18
description: Узнайте, как изменить размер изображения Java с помощью Aspose.PSD for
  Java. Это пошаговое руководство охватывает Resize Type Enumeration, высококачественное
  изменение размера изображения и конвертацию PSD в JPEG.
keywords:
- resize image java
- resize without quality loss
- set image resolution
- image manipulation java
- how to resize image java
lastmod: 2026-12-18
linktitle: Изменение размера с помощью Resize Type Enumeration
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
title: Как изменить размер изображения Java с использованием Resize Type Enumeration
url: /ru/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как изменить размер изображения Java с использованием Resize Type Enumeration

## Введение

Если вы ищете **how to resize image java** файлы эффективно в Java‑проекте, Aspose.PSD for Java предоставляет чистый, высокопроизводительный API. В этом руководстве мы пройдем процесс загрузки PSD, применения **Resize Type Enumeration** для масштабирования изображения высокого качества и, наконец, **convert PSD to JPEG**. Независимо от того, создаете ли вы настольный редактор или автоматизированный серверный конвейер, эти шаги позволяют управлять размерами, качеством и форматом всего несколькими строками кода.

## Краткие ответы

- **Какая библиотека обрабатывает resize image java?** Aspose.PSD for Java.  
- **Какой тип изменения размера дает лучшее качество?** `ResizeType.LanczosResample`.  
- **Могу ли я конвертировать PSD в JPEG после изменения размера?** Yes – simply save with `JpegOptions`.  
- **Нужна ли лицензия для продакшн?** A valid Aspose.PSD license is required for production use.  
- **Подходит ли этот подход для больших пакетов?** Absolutely; the API processes files up to **2 GB** without loading the entire document into memory.

## Как изменить размер изображения java с использованием Resize Type Enumeration?

Загрузите ваш PSD, выберите алгоритм LanczosResample, укажите целевую ширину и высоту и вызовите `image.resize`. Этот однострочный вызов выполняет ресемплирование высокого качества, при этом потребление памяти остаётся низким, обычно обработка изображения 2000 × 1500 занимает менее **120 ms** на стандартном серверном процессоре.

## Что такое “how to resize image” в Java?

**How to resize image** означает программное изменение пиксельных размеров изображения при сохранении визуального качества. Метод `resize` библиотеки Aspose.PSD в сочетании с перечислением `ResizeType` обеспечивает точный контроль над алгоритмами масштабирования, позволяя разработчикам сохранять качество для широкого спектра исходных файлов и целевых размеров.

## Зачем использовать Resize Type Enumeration?

`ResizeType` позволяет выбрать алгоритм ресемплинга, который лучше всего балансирует скорость и визуальное качество. Для большинства сценариев **LanczosResample** обеспечивает чёткие результаты с умеренными затратами производительности, обрабатывая изображение 2000 × 1500 менее чем за 120 ms на типичном серверном процессоре, при этом сохраняет детали краёв. API поддерживает **50+** форматов ввода и вывода и может обрабатывать документы из сотен страниц без загрузки всего файла в память.

## Требования

1. **Java Development Environment** – установленный и настроенный JDK 8 или новее.  
2. **Aspose.PSD Library** – загрузите последнюю JAR с [website](https://releases.aspose.com/psd/java/).  
3. **Sample PSD File** – используйте файл [sample.psd](Your Document Directory/sample.psd), включённый в SDK для практического тестирования.

## Импорт пакетов

`Image` — базовый класс для всех типов изображений в Aspose.PSD. Добавьте необходимые импорты в ваш Java‑файл:

```java
import com.aspose.psd.Image;
import com.aspose.psd.ResizeType;

import com.aspose.psd.imageoptions.JpegOptions;
```

Вы также можете поэкспериментировать с файлом [sample.psd](Your Document Directory/sample.psd), поставляемым вместе с SDK.

## Шаг 1: Загрузить изображение

### Определение якоря

Класс `RasterImage` является основным объектом Aspose.PSD, представляющим растровое изображение, загруженное из файла PSD.

Загрузите ваш PSD в экземпляр `RasterImage`, чтобы иметь возможность манипулировать его пикселями:

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

// Load an existing image into an instance of RasterImage class
Image image = Image.load(sourceFile);
```

## Шаг 2: Изменить размер изображения

`image.resize(width, height, resizeType)` изменяет размер изображения до указанных размеров, используя выбранный алгоритм.

Теперь измените размер загруженного изображения, используя **Resize Type Enumeration**. В этом примере мы применяем метод Lanczos Resample, который идеален, когда вы **how to resize image** с высоким качеством:

```java
image.resize(300, 300, ResizeType.LanczosResample);
```

## Шаг 3: Сохранить изменённое изображение

`image.save(path, options)` записывает изображение на диск в формате, определённом переданными параметрами.

После изменения размера сохраните изображение с указанными размерами и выбранным типом изменения размера. Здесь мы также демонстрируем **convert psd to jpeg**, сохранив результат в файле JPEG:

```java
String destName = dataDir + "ResizingwithResizeTypeEnumeration_out.jpg";
image.save(destName, new JpegOptions());
```

## Распространённые проблемы и решения

- **Image appears blurry after resize** – Попробуйте другой `ResizeType`, например `Bicubic` или `NearestNeighbour`, чтобы увидеть, какой даёт лучший визуальный результат для вашего конкретного изображения.  
- **OutOfMemoryError on large PSD files** – Обрабатывайте изображение небольшими частями или увеличьте размер кучи JVM (флаг `-Xmx`). Aspose.PSD может работать с файлами до **2 GB**, не загружая весь документ в память.

## Вопросы и ответы

### Q1: Подходит ли Aspose.PSD for Java как для небольших, так и для крупномасштабных проектов?

A1: Конечно! Aspose.PSD for Java разработан для проектов любого размера, обеспечивая масштабируемость и эффективность.

### Q2: Могу ли я использовать другой тип изменения размера, отличный от Lanczos Resample?

A2: Да, Aspose.PSD for Java предлагает различные типы изменения размера, такие как **NearestNeighbour**, **Bicubic** и другие. Обратитесь к документации API для полного списка.

### Q3: Где я могу найти дополнительную поддержку Aspose.PSD for Java?

A3: По любым вопросам или для получения помощи посетите [Aspose.PSD forum](https://forum.aspose.com/c/psd/34).

### Q4: Доступна ли бесплатная пробная версия Aspose.PSD for Java?

A4: Да, вы можете получить **free trial version** [free trial version](https://releases.aspose.com/).

### Q5: Как я могу получить временную лицензию для Aspose.PSD for Java?

A5: Чтобы получить временную лицензию, посетите **temporary license page** [temporary license page](https://purchase.aspose.com/temporary-license/).

## Часто задаваемые вопросы

**Q: Как программно конвертировать файл PSD в JPEG без изменения размера?**  
A: Загрузите PSD с помощью `Image.load`, затем вызовите `image.save("output.jpg", new JpegOptions());`.

**Q: Можно ли сохранить оригинальное DPI при изменении размера?**  
A: Да, вы можете установить свойство `Resolution` у объекта `Image` перед сохранением.

**Q: Можно ли последовательно выполнять несколько операций изменения размера?**  
A: Хотя вы можете вызывать `resize` несколько раз, более эффективно вычислить конечные размеры и выполнить изменение размера один раз.

---

**Последнее обновление:** 2026-12-18  
**Тестировано с:** Aspose.PSD for Java 24.12  
**Автор:** Aspose  

## Связанные руководства

- [Простое изменение размера с Aspose.PSD – библиотека Java для обработки изображений](/psd/java/basic-image-operations/simple-resizing/)
- [Масштабирование изображения высокого качества с Bicubic Resampler в Aspose.PSD for Java](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)
- [Как конвертировать PSD в PNG и пропорционально изменить размер с Aspose.PSD for Java](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}