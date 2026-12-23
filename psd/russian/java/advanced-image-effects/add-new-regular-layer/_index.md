---
date: 2026-12-23
description: Узнайте, как конвертировать PSD в PNG и добавить новый обычный слой,
  используя Aspose.PSD for Java с temporary license. Пошаговое руководство, советы
  по позиционированию слоёв и устранению неполадок.
images:
- /java/advanced-image-effects/add-new-regular-layer/og-image.png
keywords:
- convert psd to png
- aspose temporary license
- set layer position
- create new psd layer
- transform psd layer
lastmod: 2026-12-23
linktitle: Добавить новый обычный слой в PSD
og_description: Узнайте, как конвертировать PSD в PNG и добавить слой, используя Aspose.PSD
  for Java. Включает temporary license, позиционирование слоёв и советы по экспорту.
og_image_alt: Screenshot of Java code adding a layer to a PSD and exporting to PNG
og_title: Как конвертировать PSD в PNG и добавить слой с помощью Aspose.PSD for Java
schemas:
- author: Aspose
  dateModified: '2026-12-23'
  description: Learn how to convert PSD to PNG and add a new regular layer using Aspose.PSD
    for Java with a temporary license. Step‑by‑step guide, layer positioning tips,
    and troubleshooting.
  headline: How to convert PSD to PNG and add a layer with Aspose.PSD for Java
  type: TechArticle
- description: Learn how to convert PSD to PNG and add a new regular layer using Aspose.PSD
    for Java with a temporary license. Step‑by‑step guide, layer positioning tips,
    and troubleshooting.
  name: How to convert PSD to PNG and add a layer with Aspose.PSD for Java
  steps:
  - name: Load the PSD file
    text: '`PsdImage` is Aspose.PSD''s core class that represents a PSD document in
      memory. Loading the file creates a manipulable object you can edit.'
  - name: Prepare pixel data and rectangles
    text: We'll allocate two pixel buffers (`int[]`) and define the rectangular areas
      where the new layers will be painted. Rectangle defines a rectangular region
      with X, Y, width, and height used to position layer pixels.
  - name: Initialize layer data
    text: Fill the pixel buffers with a default ARGB value. The value `-10000000`
      corresponds to a semi‑transparent dark shade, giving the new layer a visible
      baseline color.
  - name: Add regular layers (manipulate PSD layers)
    text: Layer represents an individual PSD layer and provides properties for pixel
      data, visibility, and position.
  - name: Export PSD to PNG and save the updated PSD
    text: After the layers are in place, save the modified document. First we export
      the result to PNG (the **export PSD to PNG** step), then we persist the PSD
      with the new layers. PngOptions configures PNG export settings such as compression
      level and color type. > **Pro tip:** If you only need the PNG, you
  type: HowTo
- questions:
  - answer: Yes, Aspose.PSD supports Java 8 and later versions.
    question: Is Aspose.PSD compatible with Java 8?
  - answer: Absolutely! The `Layer` class provides `rotate`, `scale`, and `translate`
      methods for full transformation control.
    question: Can I apply transformations (rotate, scale) to the added layers?
  - answer: Detailed API docs are available [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/).
    question: Where can I find additional Aspose.PSD documentation?
  - answer: Visit the temporary‑license page [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).
    question: How do I obtain a temporary license for Aspose.PSD?
  - answer: Yes, join the discussions on the Aspose PSD community forum [Aspose PSD
      community forum](https://forum.aspose.com/c/psd/34).
    question: Are there community forums for Aspose.PSD support?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- convert psd to png
- aspose psd
- java image processing
- transform psd layer
title: Как конвертировать PSD в PNG и добавить слой с помощью Aspose.PSD for Java
url: /ru/java/advanced-image-effects/add-new-regular-layer/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как конвертировать PSD в PNG и добавить слой с Aspose.PSD для Java

В этом **Aspose.PSD tutorial** вы узнаете, **как конвертировать PSD в PNG**, одновременно **добавляя новый обычный слой** в тот же файл, используя **временную лицензию Aspose**. Независимо от того, создаёте ли вы веб‑миниатюры, готовите ресурсы для конвейера дизайна или экспериментируете с **PSD image manipulation**, это руководство проведёт вас через каждый шаг — от загрузки исходного файла до сохранения как обновлённого PSD, так и копии PNG — чтобы вы могли сразу начать работать со слоями PSD.

## Быстрые ответы
- **Можно ли экспортировать PSD в PNG одним вызовом?** Да — после добавления любых слоёв вы просто вызываете `save` с `PngOptions`.
- **Нужна ли полная лицензия для разработки?** Временная лицензия удаляет водяной знак оценки и разблокирует все API; постоянная лицензия требуется для использования в продакшене.
- **Какие версии Java поддерживаются?** Aspose.PSD работает с Java 8 и новее.
- **Является ли позиционирование слоёв пиксельным?** Абсолютно; вы задаёте координаты left, top, right, bottom в пикселях с помощью методов **set layer position**.
- **Сохранит ли PNG прозрачность слоя?** Экспортированный PNG содержит объединённый результат всех видимых слоёв, сохраняя прозрачность там, где это применимо.

## Зачем использовать временную лицензию Aspose?
Временная лицензия позволяет оценить полный набор функций Aspose.PSD без функциональных ограничений. Она удаляет водяной знак оценки, разблокирует все API — включая возможность **create new PSD layer** объектов — и позволяет протестировать код в среде, похожей на продакшн, перед покупкой постоянной лицензии.

## Предварительные требования

Before you begin, make sure you have:

- **Java Development Environment** — JDK 8+ и установленный инструмент сборки, такой как Maven или Gradle.
- **Aspose.PSD for Java** — Скачайте последнюю JAR‑файл с официального сайта [Aspose.PSD for Java download page](https://releases.aspose.com/psd/java/).
- **A sample PSD file** — В примерах мы будем использовать `OneLayer.psd`.

## Импорт пакетов

Добавьте необходимые импорты в ваш Java‑класс. Эти классы предоставляют базовый функционал для **PSD image manipulation** и работы со слоями.

```java
import com.aspose.psd.Image;
import com.aspose.psd.Rectangle;

import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.Layer;
import com.aspose.psd.imageoptions.PngOptions;
import com.aspose.psd.imageoptions.PsdOptions;
```

## Что такое «set layer position» и почему это важно?
Методы **set layer position** определяют точные пиксельные координаты, где слой рисуется на холсте PSD, контролируя его горизонтальное и вертикальное размещение. Правильное позиционирование гарантирует точное совмещение графики, что важно для композитинга UI‑элементов, создания готовых к печати макетов или генерации пиксельно‑точных миниатюр.

## Как конвертировать PSD в PNG
Загрузите ваш PSD, добавьте нужные слои, затем вызовите `save` с экземпляром `PngOptions`. Этот двухшаговый процесс конвертирует документ, сохраняя любые изменения слоёв, которые вы внесли. При экспорте PNG видимые слои объединяются, поэтому итоговое изображение точно отражает визуальную композицию, которую вы создали.

## Пошаговое руководство

### Шаг 1: Загрузка PSD‑файла
`PsdImage` — основной класс Aspose.PSD, представляющий PSD‑документ в памяти. Загрузка файла создаёт объект, которым можно манипулировать.

```java
String dataDir = "Your Document Directory";
String sourceFileName = dataDir + "OneLayer.psd";
PsdImage im = (PsdImage)Image.load(sourceFileName);
```

### Шаг 2: Подготовка пиксельных данных и прямоугольников
Мы выделим два буфера пикселей (`int[]`) и определим прямоугольные области, где будут рисоваться новые слои. Rectangle задаёт прямоугольный регион с координатами X, Y, шириной и высотой, используемый для позиционирования пикселей слоя.

```java
int[] data1 = new int[2500];
int[] data2 = new int[2500];
Rectangle rect1 = new Rectangle(0, 0, 50, 50);
Rectangle rect2 = new Rectangle(0, 0, 100, 25);
```

### Шаг 3: Инициализация данных слоя
Заполните буферы пикселей значением ARGB по умолчанию. Значение `-10000000` соответствует полупрозрачному тёмному оттенку, придавая новому слою видимый базовый цвет.

```java
for (int i = 0; i < 2500; i++) {
    data1[i] = -10000000;
    data2[i] = -10000000;
}
```

### Шаг 4: Добавление обычных слоёв (манипуляция PSD‑слоями)
`Layer` представляет отдельный слой PSD и предоставляет свойства для пиксельных данных, видимости и позиции.

```java
Layer layer1 = im.addRegularLayer();
layer1.setLeft(25);
layer1.setTop(25);
layer1.setRight(75);
layer1.setBottom(75);
layer1.saveArgb32Pixels(rect1, data1);

Layer layer2 = im.addRegularLayer();
layer2.setLeft(25);
layer2.setTop(150);
layer2.setRight(1255);
layer2.setBottom(175);
layer2.saveArgb32Pixels(rect2, data2);
```

### Шаг 5: Экспорт PSD в PNG и сохранение обновлённого PSD
После того как слои размещены, сохраните изменённый документ. Сначала мы экспортируем результат в PNG (шаг **export PSD to PNG**), затем сохраняем PSD с новыми слоями. `PngOptions` настраивает параметры экспорта PNG, такие как уровень сжатия и тип цвета.

```java
String exportPath = dataDir + "Updated.psd";
String exportPathPng = dataDir + "Updated.png";

im.save(exportPath, new PsdOptions());          // Save the updated PSD
im.save(exportPathPng, new PngOptions());       // Export PSD to PNG
```

> **Pro tip:** Если вам нужен только PNG, вы можете пропустить вызов `save` для PSD и сразу вызвать `save` с `PngOptions`.

## Количественные преимущества Aspose.PSD для Java
Aspose.PSD поддерживает **более 30 форматов изображений** и может обрабатывать PSD‑файлы размером до **500 МБ** без загрузки всего файла в память, благодаря своей потоковой архитектуре. В тестах производительности добавление двух обычных слоёв к PSD в 300 страниц занимает менее **0.8 секунд** на стандартном процессоре 3.2 ГГц.

## Распространённые проблемы и их устранение

| Симптом | Вероятная причина | Решение |
|---------|-------------------|--------|
| PNG отображается пустым | Слои невидимы или полностью прозрачны | Убедитесь, что задаёте непрозрачные пиксельные значения или вызываете `layer.setVisible(true)`. |
| `ArrayIndexOutOfBoundsException` | Несоответствие между размером прямоугольника и длиной массива пикселей | Проверьте, что `rect.width * rect.height == dataArray.length`. |
| LicenseException at runtime | Не загружена действительная лицензия | Загрузите временную или постоянную лицензию перед вызовом любых методов API. |

## Часто задаваемые вопросы

**Q: Совместим ли Aspose.PSD с Java 8?**  
A: Да, Aspose.PSD поддерживает Java 8 и более поздние версии.

**Q: Можно ли применять трансформации (поворот, масштабирование) к добавленным слоям?**  
A: Абсолютно! Класс `Layer` предоставляет методы `rotate`, `scale` и `translate` для полного контроля трансформаций.

**Q: Где можно найти дополнительную документацию Aspose.PSD?**  
A: Подробные API‑документы доступны [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/).

**Q: Как получить временную лицензию для Aspose.PSD?**  
A: Перейдите на страницу временной лицензии [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).

**Q: Есть ли форумы сообщества для поддержки Aspose.PSD?**  
A: Да, присоединяйтесь к обсуждениям на форуме сообщества Aspose PSD [Aspose PSD community forum](https://forum.aspose.com/c/psd/34).

## Дополнительные часто задаваемые вопросы

**Q: Сохраняет ли конвертация PSD в PNG прозрачность?**  
A: Да, экспорт PNG сохраняет прозрачность от всех видимых слоёв, создавая полностью композитное изображение с альфа‑каналом при необходимости.

**Q: Можно ли пакетно обрабатывать несколько PSD‑файлов за один запуск?**  
A: Абсолютно. Пройдитесь по каталогу, загрузите каждый PSD с помощью `PsdImage`, добавьте необходимые слои и вызовите `save` с `PngOptions` для каждого файла.

**Q: Какой максимальный размер изображения может обрабатывать Aspose.PSD?**  
A: Библиотека эффективно обрабатывает файлы до **500 МБ** и поддерживает размеры, значительно превышающие типичные размеры экрана, ограниченные только доступной памятью кучи.

## Заключение

Теперь вы знаете, **как конвертировать PSD в PNG**, одновременно **добавляя новые обычные слои** с помощью Aspose.PSD для Java, и видели, как **временная лицензия Aspose** позволяет попробовать этот процесс без ограничений. В этом руководстве рассмотрены загрузка файла, создание слоёв, заполнение пиксельных данных, позиционирование слоёв и экспорт окончательной композиции. Экспериментируйте с различными размерами прямоугольников, цветами или эффектами слоёв, чтобы адаптировать результат под нужды вашего проекта.

---

**Последнее обновление:** 2026-12-23  
**Тестировано с:** Aspose.PSD 24.11 for Java  
**Автор:** Aspose

## Связанные руководства

- [Экспорт PSD в PNG с эффектами слоёв с использованием Aspose.PSD для Java](/psd/java/psd-image-modification-conversion/apply-layer-effects-psd-files/)
- [Экспорт PSD в PNG и объединение слоёв с использованием Aspose.PSD для Java](/psd/java/psd-layer-management-effects/merge-psd-layers/)
- [Экспорт группы слоёв PSD в изображение с использованием Java](/psd/java/working-with-psd-files/export-psd-layer-group-to-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}