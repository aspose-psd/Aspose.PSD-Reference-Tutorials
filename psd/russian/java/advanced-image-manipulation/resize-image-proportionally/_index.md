---
date: 2026-12-12
description: Узнайте, как изменить размер изображения и конвертировать PSD в PNG с
  помощью Aspose.PSD для Java, охватывая caching, proportional scaling и PNG export.
keywords:
- convert psd to png
- save psd as png
- how to cache image
- resize image without distortion
- proportional image scaling
lastmod: 2026-12-12
linktitle: Конвертировать PSD в PNG и изменить размер пропорционально
og_description: Узнайте, как изменить размер изображения и конвертировать PSD в PNG
  с помощью Aspose.PSD для Java, быстрое решение для java конвертации изображений
  с proportional scaling.
og_image_alt: Developer guide showing PSD to PNG conversion and proportional resizing
  using Aspose.PSD in Java
og_title: Как изменить размер изображения и конвертировать PSD в PNG с помощью Aspose.PSD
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
title: Как изменить размер изображения и конвертировать PSD в PNG с помощью Aspose.PSD
url: /ru/java/advanced-image-manipulation/resize-image-proportionally/
weight: 17
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как изменить размер изображения и конвертировать PSD в PNG с помощью Aspose.PSD

## Введение

Если вам нужно **конвертировать PSD в PNG**, сохраняя исходное соотношение сторон, и вы также задаётесь вопросом **как изменить размер изображения** без потери качества, вы попали в нужное место. В этом **Aspose.PSD Java** руководстве мы пройдем полный **java image processing tutorial**, который покажет, **как изменить размер изображения** пропорционально, кэшировать изображение для оптимальной производительности и, наконец, сохранить результат в формате PNG. К концу вы сможете интегрировать этот рабочий процесс в любой Java‑based pipeline обработки изображений.

## Быстрые ответы
- **Может ли Aspose.PSD конвертировать PSD в PNG?** Да — просто загрузите PSD и сохраните его с помощью `PngOptions`.
- **Поддерживает ли библиотека пропорциональное изменение размера?** Абсолютно; используйте `resizeWidthProportionally` и `resizeHeightProportionally`.
- **Нужно ли сначала кэшировать изображение?** Кэширование (`image.cacheData()`) улучшает производительность для больших PSD‑файлов.
- **Какая версия Java требуется?** Полностью поддерживается Java 8 или новее.
- **Требуется ли лицензия для продакшн?** Да, коммерческая лицензия убирает водяные знаки оценки.

## Что означает «конвертировать PSD в PNG» и почему это важно?

**Convert PSD to PNG** означает преобразование многослойного документа Photoshop в однослойный, без потерь PNG‑файл, сохраняющий прозрачность и визуальную точность. Эта конверсия позволяет делиться дизайнами без необходимости в Photoshop, создавать веб‑готовые ресурсы и миниатюры, а также разгружать тяжелые PSD‑файлы из браузеров клиентов, сохраняя качество, необходимое для UI‑компонентов и брендинга.

## Почему стоит пропорционально менять размер изображения в Java?

Изменение размера изображения **без искажений** сохраняет исходное соотношение ширины к высоте, поэтому графика сохраняет задуманную визуализацию на любом экране. Пропорциональные методы масштабирования Aspose.PSD автоматически вычисляют недостающую размерность, устраняя ручные расчёты и риск растянутых или сжатых визуалов.

## Почему это важно для разработчиков

Для разработчиков пропорциональное изменение размера и конверсия PSD‑в‑PNG снижают потребление памяти и ускоряют загрузку, обеспечивая эффективную работу приложений с большими графиками. Масштабируя изображения заранее, вы поддерживаете согласованность рендеринга UI на разных устройствах и избавляетесь от необходимости устанавливать Photoshop на сборочных серверах, что упрощает развертывание и снижает эксплуатационные расходы.

- **Сокращённый размер PSD‑файла** — уменьшение PSD размером 200 МБ до 50 МБ снижает использование памяти до 75 % и ускоряет последующую обработку.  
- **Последовательный рендеринг UI** — пропорциональное изменение размера гарантирует, что иконки и графика сохраняют визуальный баланс на разных устройствах.  
- **Отсутствие зависимости от Photoshop** — вы можете выполнять эти операции на сервере или в CI‑конвейере без установки Photoshop.

## Требования

1. **Java Development Kit (JDK)** — установлен Java 8 или новее.  
2. **Aspose.PSD for Java** — скачайте последнюю JAR‑файл с официального сайта [Aspose.PSD for Java download page](https://releases.aspose.com/psd/java/).  
3. Пример PSD‑файла (`sample.psd`), размещённый в каталоге, к которому ваш проект может обращаться.

## Импорт пакетов

Класс `PsdImage` — основной объект Aspose.PSD, представляющий один PSD‑файл в памяти. Импортируйте необходимые пространства имён для загрузки, кэширования, изменения размера и экспорта в PNG.

```java
import com.aspose.psd.Image;
import com.aspose.psd.imageoptions.PngOptions;
```

## Шаг 1: загрузить PSD‑изображение

**Прямой ответ:** Загрузите исходный файл с помощью `new PsdImage("sample.psd")`; затем вызовите `image.cacheData()`, чтобы предварительно загрузить данные изображения, что предотвращает повторные чтения с диска во время последующих операций.

`cacheData()` загружает весь PSD в память, обеспечивая более быструю последующую обработку. Метод `cacheData()` читает весь документ в память, ускоряя последующую обработку больших файлов. Сначала загрузите исходный PSD‑файл. Если файл большой, кэширование данных изображения уменьшает нагрузку памяти при выполнении последующих операций.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

Image image = Image.load(sourceFile);

if (!image.isCached()) {
    // Image caching java – improves performance for large files
    image.cacheData();
}
```

## Шаг 2: пропорционально изменить размер изображения (java)

**Прямой ответ:** Вызовите `image.resizeWidthProportionally(targetWidth)` (или `resizeHeightProportionally`), чтобы уменьшить изображение, автоматически сохраняя исходное соотношение сторон.

`resizeWidthProportionally(int targetWidth)` масштабирует ширину изображения и автоматически вычисляет соответствующую высоту для сохранения исходного соотношения сторон. Теперь определите новые размеры. В этом примере мы уменьшаем изображение до **половины** его оригинального размера, сохраняя соотношение сторон. При необходимости можно изменить целевую ширину или высоту.

Метод `resizeWidthProportionally` вычисляет соответствующую высоту на основе оригинального соотношения, поэтому изображение изменяется **без искажений**. Используйте любой из методов — Aspose.PSD автоматически рассчитывает другую размерность за вас.

```java
int newWidth = image.getWidth() / 2;
image.resizeWidthProportionally(newWidth);

int newHeight = image.getHeight() / 2;
image.resizeHeightProportionally(newHeight);
```

> **Pro tip:** Используйте либо `resizeWidthProportionally`, *либо* `resizeHeightProportionally` — библиотека автоматически вычисляет другую размерность, чтобы сохранить пропорции изображения.

## Шаг 3: сохранить изменённое изображение как PNG

**Прямой ответ:** Создайте экземпляр `PngOptions`, присвойте его изображению и вызовите `image.save("output.png", pngOptions)`, чтобы записать изменённый файл в формате PNG.

`PngOptions` задаёт параметры экспорта PNG, такие как уровень сжатия и глубина цвета. В конце экспортируйте изменённое изображение в формат PNG. Этот шаг завершает рабочий процесс **convert PSD to PNG**.

При выполнении кода вы получите PNG‑файл, размер которого вдвое меньше оригинального PSD, с тем же визуальным качеством и без искажений.

```java
String destName = dataDir + "SimpleResizeImageProportionally_out.png";
image.save(destName, new PngOptions());
```

При выполнении кода вы получите PNG‑файл, размер которого вдвое меньше оригинального PSD, с тем же визуальным качеством и без искажений.

## Изменение размера изображения без искажений с помощью Aspose.PSD

Aspose.PSD поддерживает более 30 форматов ввода и вывода — включая PSD, PNG, JPEG, BMP, GIF и TIFF — поэтому вы можете полагаться на одну библиотеку для **java image conversion** задач. Его алгоритмы пропорционального масштабирования гарантируют, что выходное изображение сохраняет исходное соотношение сторон, устраняя любые искажения, которые могли бы возникнуть при ручных расчётах ширины‑высоты.

## Распространённые проблемы и решения

| Проблема | Причина | Решение |
|----------|---------|---------|
| **OutOfMemoryError** | Большой PSD не кэширован | Вызов `image.cacheData()` перед изменением размера |
| **Blank PNG output** | Неправильный путь к файлу | Проверьте `dataDir` и права записи |
| **Aspect ratio looks off** | Использование ширины и высоты вручную | Используйте пропорциональные методы, предоставленные Aspose.PSD |

## Советы по уменьшению размера PSD‑файла

- **Обрезать ненужные слои** перед загрузкой файла.  
- **Пропорционально изменить размер** как показано выше, чтобы уменьшить размеры заранее.  
- **Сохранить как PNG с подходящей глубиной цвета** чтобы избежать лишних данных.

## Часто задаваемые вопросы

**Q: Совместим ли Aspose.PSD со всеми форматами изображений?**  
A: Aspose.PSD поддерживает PSD, PNG, JPEG, BMP, GIF и многие другие. Полный список см. в [documentation](https://reference.aspose.com/psd/java/). Для полной справки по API смотрите руководство **here**.

**Q: Могу ли я использовать Aspose.PSD в коммерческих проектах?**  
A: Да. Приобретите коммерческую лицензию в [Aspose store](https://purchase.aspose.com/buy).

**Q: Доступны ли временные лицензии для тестирования?**  
A: Абсолютно — запросите [temporary license request page](https://purchase.aspose.com/temporary-license/) для целей оценки.

**Q: Где я могу найти поддержку сообщества?**  
A: Форум [Aspose.PSD forum](https://forum.aspose.com/c/psd/34) — отличное место для вопросов и обмена решениями.

**Q: Как получить доступ к полной справке по API?**  
A: Подробная документация доступна в [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/).

## Заключение

Теперь вы знаете, как **конвертировать PSD в PNG**, **пропорционально изменить размер изображения** и эффективно кэшировать с помощью Aspose.PSD для Java. Внедрите эти шаги в свои приложения, чтобы обеспечить быструю, высококачественную обработку изображений без необходимости установки Photoshop. Этот **aspose psd java** подход является надёжной частью любого **java image processing tutorial** и помогает контролировать размер PSD‑файлов, сохраняя визуальную точность.

---

**Last Updated:** 2026-12-12  
**Tested With:** Aspose.PSD 24.12 for Java  
**Author:** Aspose

## Связанные руководства

- [Простое изменение размера с Aspose.PSD – библиотека Java для манипуляций изображениями](/psd/java/basic-image-operations/simple-resizing/)
- [Изменение размера изображения Java — использование перечисления Resize Type в Aspose.PSD for Java](/psd/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/)
- [Масштабирование изображений высокого качества с Bicubic Resampler в Aspose.PSD for Java](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}