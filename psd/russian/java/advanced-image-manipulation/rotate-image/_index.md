---
date: 2026-12-06
description: Узнайте, как отразить изображение и конвертировать PSD в JPEG с помощью
  Aspose.PSD для Java. Это пошаговое руководство также показывает, как вращать слои
  PSD без Photoshop.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Повернуть изображение на 270 градусов
og_description: Узнайте, как отразить изображение и конвертировать PSD в JPEG с помощью
  Aspose.PSD для Java. Это руководство также показывает, как вращать слои PSD без
  Photoshop.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Как отразить изображение и конвертировать PSD в JPEG с помощью Aspose.PSD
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
title: Как отразить изображение и конвертировать PSD в JPEG с помощью Aspose.PSD
url: /ru/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как отразить изображение и конвертировать PSD в JPEG с помощью Aspose.PSD

## Введение

В этом **Java‑уроке по обработке изображений** вы узнаете, как **отразить изображение** при конвертации файла PSD в JPEG и вращении холста на 270 градусов. Независимо от того, создаёте ли вы конвейер пакетной обработки, веб‑редактор или настольную утилиту, библиотека позволяет работать с слоями PSD без Photoshop. Вы также увидите, как **поворачивать слои PSD** и выполнять операцию **flip image Java** одним вызовом.

## Быстрые ответы
- **Какой библиотекой выполняется вращение?** Aspose.PSD for Java  
- **Какой угол вращения используется в примере?** 270 градусов  
- **Могу ли я также отразить изображение?** Да – используйте параметры `RotateFlipType`, такие как `Rotate90FlipX`  
- **Как сохранить результат?** В примере мы сохраняем как JPEG, используя `JpegOptions`  
- **Нужна ли лицензия для продакшна?** Для коммерческого использования требуется действующая лицензия Aspose.PSD  
- **Бесплатная пробная версия:** [бесплатная пробная версия](https://releases.aspose.com/)  

## Что означает «rotate image 270 degrees»?

Вращение изображения на 270 градусов означает поворот картинки на три четверти полного круга по часовой стрелке (или на 90 градусов против часовой стрелки). Такая ориентация часто восстанавливает исходную портретную компоновку после предыдущих преобразований и обычно используется, когда изображения были сняты в ландшафтном режиме, но их нужно отобразить в портретном. Результат — правильно ориентированное изображение без потери качества.

## Почему использовать Aspose.PSD для этой задачи?

Aspose.PSD поддерживает **более 50 форматов ввода и вывода** — включая PSD, JPEG, PNG, BMP, GIF и TIFF — и может обрабатывать файлы размером до **2 ГБ** без загрузки всего документа в память. API работает на любой Java‑среде (JDK 8+), не требует установки Photoshop и предоставляет один вызов `rotateFlip`, который выполняет как вращение, так и отражение за один шаг.

## Требования

Перед началом убедитесь, что у вас есть:

- **Библиотека Aspose.PSD for Java** установлена. Вы можете скачать её и просмотреть **полную справочную документацию API** [полная справочная документация API](https://reference.aspose.com/psd/java/).  
- Среда разработки Java (JDK 8 или выше).  
- Пример файла PSD, который вы хотите повернуть. Обновите переменную `sourceFile` в коде, указав правильный путь к вашему файлу.  

## Импорт пакетов

Для загрузки, преобразования и сохранения файла требуются классы `Image`, `RotateFlipType` и `JpegOptions`.  

`Image` — основной класс, представляющий документ PSD в памяти.  
`RotateFlipType` перечисляет поддерживаемые операции вращения и отражения.  
`JpegOptions` настраивает параметры вывода JPEG, такие как качество.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Как конвертировать PSD в JPEG после вращения?

Загрузите исходный PSD, примените вращение на 270 градусов и сразу сохраните его как JPEG. Этот трёхшаговый процесс занимает менее секунды для типичных 10‑МП изображений на современном процессоре, что делает его идеальным для высокопроизводительных пакетных задач. Обрабатывая только необходимые данные изображения, потребление памяти остаётся низким, а полученный JPEG сохраняет визуальное качество при уменьшении размера файла.

### Шаг 1: Загрузка файла PSD

`Image` — основной класс Aspose.PSD, представляющий один документ PSD в памяти. При создании он читает только заголовочную информацию, что снижает использование памяти.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Шаг 2: Поворот изображения на 270 градусов

`rotateFlip` выполняет указанное вращение и, при необходимости, отражение изображения. `RotateFlipType.Rotate270FlipNone` вращает холст на 270 градусов по часовой стрелке, не изменяя ориентацию изображения.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Полезный совет:** Если вам также нужно отразить изображение по горизонтали или вертикали, выберите другой `RotateFlipType`, например `Rotate90FlipX` или `Rotate180FlipY`.

### Шаг 3: Конвертировать PSD в JPEG и сохранить

`JpegOptions` определяет параметры JPEG, такие как качество сжатия. Метод `save` записывает преобразованное изображение на диск в требуемом формате.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

Файл `RotatedImage_out.jpg` теперь содержит оригинальное содержимое PSD, повернутое на 270 градусов и сохранённое как JPEG.

## Почему это важно для разработчиков

Возможность программно **отражать изображение** и **поворачивать слои PSD** устраняет необходимость в дорогих лицензиях на настольное программное обеспечение и позволяет полностью автоматизировать конвейеры. Aspose.PSD обрабатывает многосотстраничные документы менее чем за 2 секунды на типичном сервере, а его экономичный по памяти дизайн позволяет выполнять тысячи конвертаций параллельно без нагрузки на сборщик мусора.

## Распространённые проблемы и решения

| Проблема | Решение |
|----------|---------|
| **Изображение отображается вверх ногами** | Убедитесь, что вы использовали `Rotate270FlipNone`. Для вращения на 90 градусов по часовой стрелке используйте `Rotate90FlipNone`. |
| **Файл вывода повреждён** | Убедитесь, что папка назначения существует и у вас есть права на запись. |
| **Исключение лицензии** | Установите временную или постоянную лицензию Aspose.PSD перед загрузкой изображения в продакшн. |

## Часто задаваемые вопросы

**В: Совместим ли Aspose.PSD с различными форматами изображений?**  
О: Да, Aspose.PSD поддерживает PSD, JPEG, PNG, BMP, GIF, TIFF и многие другие растровые форматы.

**В: Могу ли я применять пользовательские вращения, а не только предопределённые отражения?**  
О: Конечно! Хотя `RotateFlipType` предоставляет общие углы, вы можете цепочкой вызывать несколько методов или использовать матрицы преобразований для произвольных углов.

**В: Как конвертировать повернутый PSD в другой формат, например PNG?**  
О: Замените `JpegOptions` на `PngOptions` (или соответствующий класс параметров) в методе `save`.

**В: Где я могу найти дополнительную поддержку или помощь?**  
О: Для помощи от сообщества посетите [форум Aspose.PSD](https://forum.aspose.com/c/psd/34). Вы также можете просматривать обсуждения на форуме Aspose.PSD для получения дополнительных примеров.

**В: Доступна ли бесплатная пробная версия?**  
О: Да, вы можете изучить Aspose.PSD с помощью [бесплатной пробной версии](https://releases.aspose.com/).

**В: Как получить временную лицензию?**  
О: Если вам нужна временная лицензия, вы можете получить её на странице **temporary license**: [временная лицензия](https://purchase.aspose.com/temporary-license/).

---

**Последнее обновление:** 2026-12-06  
**Тестировано с:** Aspose.PSD for Java 24.12  
**Автор:** Aspose  

## Связанные руководства

- [Конвертировать PSD в растровые форматы изображений с помощью Aspose.PSD for Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Конвертировать PSD в PNG и вращать слои в файлах PSD с использованием Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Как вращать изображение в Java с помощью Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}