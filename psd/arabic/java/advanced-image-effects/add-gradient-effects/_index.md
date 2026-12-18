---
date: 2026-12-18
description: تعلم كيفية إنشاء تأثيرات java لتدرج دائري باستخدام Aspose.PSD. يوضح لك
  هذا الدليل خطوة بخطوة كيفية إضافة وتخصيص وحفظ طبقات التدرج في دقائق.
images:
- /java/advanced-image-effects/add-gradient-effects/og-image.png
keywords:
- create radial gradient java
- gradient overlay java
- Aspose.PSD Java
- radial gradient effect
lastmod: 2026-12-18
linktitle: إضافة تأثيرات gradient
og_description: تعلم إنشاء تأثيرات java لتدرج دائري باستخدام Aspose.PSD. يرشدك البرنامج
  التعليمي إلى تحميل ملف PSD، وتطبيق طبقة تدرج دائري، وحفظ النتيجة في دقائق.
og_image_alt: Screenshot of Aspose.PSD Java code creating a radial gradient effect
og_title: إنشاء java لتدرج دائري باستخدام Aspose.PSD – دليل خطوة بخطوة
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
title: كيفية إنشاء تأثيرات java لتدرج دائري باستخدام Aspose.PSD
url: /ar/java/advanced-image-effects/add-gradient-effects/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إنشاء تأثيرات تدرج دائري java باستخدام Aspose.PSD

## مقدمة

في هذا الدليل ستتعلم كيفية **create radial gradient java** باستخدام مكتبة Aspose.PSD. تُعد التدرجات الدائرية مثالية لإضافة العمق أو التركيز أو توهج خفيف إلى طبقات PSD دون الحاجة لفتح Photoshop. بنهاية البرنامج التعليمي ستكون قادرًا على تحميل ملف PSD، تطبيق تراكب تدرج، تعديل خصائصه، وحفظ النتيجة — كل ذلك من خلال كود Java.

## إجابات سريعة
- **ما الذي يمكنني تحقيقه؟** إضافة، تعديل، ومزج تراكبات التدرج الدائري على طبقات PSD.  
- **ما المكتبة المطلوبة؟** Aspose.PSD for Java (الإصدار الأخير).  
- **هل أحتاج إلى ترخيص؟** النسخة التجريبية المجانية تكفي للتطوير؛ الترخيص التجاري مطلوب للإنتاج.  
- **كم من الوقت يستغرق التنفيذ؟** تقريبًا 10‑15 دقيقة لتراكب تدرج دائري أساسي.  
- **هل هو متوافق مع Java 8+؟** نعم، الـ API يدعم Java 8 والإصدارات الأحدث.

## المتطلبات المسبقة

قبل أن نغوص في البرنامج التعليمي، تأكد من أن لديك المتطلبات المسبقة التالية جاهزة:

1. **Aspose.PSD for Java Library** – تأكد من أنك قمت بتحميل وتثبيت مكتبة Aspose.PSD for Java. يمكنك العثور على المكتبة ووثائقها في صفحة [Aspose.PSD Java documentation page](https://reference.aspose.com/psd/java/).  
2. **Java Development Environment** – قم بإعداد بيئة تطوير Java على جهازك (JDK 8 أو أعلى، IDE من اختيارك).  
3. **Latest Aspose.PSD release** – حمّل أحدث إصدار من صفحة [Aspose releases page](https://releases.aspose.com/).  
4. **Support resources** – إذا واجهت مشاكل، راجع [Aspose.PSD Support forum](https://forum.aspose.com/c/psd/34).  
5. **License purchase** – عندما تكون جاهزًا للإنتاج، احصل على ترخيص عبر [purchase page](https://purchase.aspose.com/buy).

الآن بعد أن أعددت كل شيء، دعنا نتابع دليل الخطوة بخطوة.

## ما هو تأثير تراكب التدرج؟

تأثير تراكب التدرج يرسم انتقالًا سلسًا بين لونين أو أكثر عبر منطقة مختارة من الطبقة. في Photoshop يمكن دمج هذا التأثير، تلوينه، وتحديد موقعه لإنشاء تصاميم بصرية متقنة. تمثل الفئة `GradientOverlayEffect` في Aspose.PSD هذا النمط، وتكشف عن خصائص مثل نقاط اللون، الشفافية، وضع الدمج، ونمط التدرج.

## كيفية إنشاء تأثير تدرج دائري؟

حمّل ملف PSD، حدد الطبقة المستهدفة، عدّل خصائص `GradientOverlayEffect`، وأخيرًا احفظ الملف. يتناسب سير العمل الكامل في أربع أسطر مختصرة من كود Java بمجرد تحميل الصورة.

### إجابة مباشرة

`Image.load` يقوم بتحميل ملف PSD إلى كائن `Image`. بعد التحميل، استرجع أول تأثير للطبقة الثانية، اضبط `gradientOverlay.setGradientStyle(GradientStyle.Radial)`، عدّل الألوان، الشفافية، ووضع الدمج، ثم استدعِ `im.save` لكتابة الملف. هذه السلسلة تنشئ تراكب تدرج دائري حقيقي في أقل من دقيقة من البرمجة.

### الخطوة 1: تحميل ملف PSD والوصول إلى تراكب التدرج

`PsdLoadOptions` يضبط طريقة تحميل ملف PSD، مما يتيح لك تمكين تحميل موارد التأثير.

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

في هذه الخطوة، نقوم بتحميل ملف PSD ونسترجع أول `GradientOverlayEffect` من الطبقة الثانية (الفهرس 1). يضمن استدعاء `loadOptions.setLoadEffectsResource(true)` توفر موارد التأثير للتحرير.

### الخطوة 2: التحقق من الإعدادات الأولية

قبل إجراء أي تغييرات، من الممارسات الجيدة التأكد من وضع الدمج الحالي، الشفافية، والظهور. يساعدك ذلك على فهم الحالة الأساسية لتراكب التدرج.

```java
// Verify initial settings
Assert.areEqual(BlendMode.Normal, gradientOverlay.getBlendMode());
Assert.areEqual(255, gradientOverlay.getOpacity());
Assert.areEqual(true, gradientOverlay.isVisible());
// ... (additional verifications)
```

### الخطوة 3: تعديل إعدادات التدرج

`BlendMode` يحدد كيفية دمج التدرج مع البكسلات الأساسية.

```java
// Modify gradient settings
settings.setColor(Color.getGreen());
gradientOverlay.setOpacity((byte)193);
gradientOverlay.setBlendMode(BlendMode.Lighten);
// ... (additional modifications)
```

هنا يمكنك تخصيص لون التدرج، الشفافية، ووضع الدمج. المثال يغيّر اللون إلى الأخضر، يقلل الشفافية إلى 193 (من 255)، ويحول وضع الدمج إلى **Lighten**. لا تتردد في تجربة قيم `BlendMode` أخرى مثل `Multiply`، `Screen`، أو `Overlay`.

### الخطوة 4: حفظ الصورة المعدلة

`im.save` يكتب الصورة إلى ملف على القرص.

```java
// Save the edited image
im.save(exportPath);
```

بعد تطبيق التعديلات، احفظ التغييرات عن طريق حفظ ملف PSD إلى ملف جديد. تضمن هذه الخطوة بقاء الملف الأصلي دون تعديل.

### الخطوة 5: التحقق من التغييرات

```java
// Verify changes after editing
PsdImage img = (PsdImage)Image.load(sourceFileName, loadOptions);

GradientOverlayEffect gradientOverlayEffect = (GradientOverlayEffect)img.getLayers()[1].getBlendingOptions().getEffects()[0];
// ... (additional verifications)
```

المقتطف أعلاه يوضح كيفية فتح ملف PSD، سحب أول تأثير للطبقة الثانية (المفترض أنه تراكب تدرج)، وتحضيره للتعديل.

### الخطوة 2: التحقق من الإعدادات الأصلية (اختياري لكن موصى به)

قبل أن تقوم بأي تغيير، يساعدك فحص وضع الدمج الحالي، الشفافية، والظهور على فهم الحالة الأساسية. استدعاءات `Assert` في الكود تؤكد أن التأثير مضبوط حاليًا على وضع الدمج **Normal**، شفاف بالكامل، ومرئي.

### الخطوة 3: تعديل خصائص التدرج لتحقيق نمط دائري

يمكنك تغيير لون التدرج، الشفافية، ووضع الدمج. للحصول على تأثير دائري حقيقي، اضبط نمط التدرج:

```java
gradientOverlay.setGradientStyle(GradientStyle.Radial);
gradientOverlay.setAngle(0f); // angle is ignored for radial, but required by API
gradientOverlay.setScale(100f); // 100 % fills the layer
```

*نصيحة احترافية:* استخدم `Color.getGreen()` أو أي كائن `java.awt.Color` لتحديد لون البداية، واستخدم `gradientOverlay.setColor2(Color.getBlue())` للون النهاية.

### الخطوة 4: حفظ ملف PSD المعدل

استدعاء `im.save(exportPath);` يكتب الصورة المعدلة إلى القرص. يحتفظ الملف المحفوظ بتراكب التدرج الدائري ويمكن فتحه في Photoshop، معاينته في المتصفحات، أو تحويله إلى صيغ أخرى.

## لماذا إنشاء تراكبات تدرج دائرية؟

التدرجات الدائرية تضيف عمقًا وتركيزًا إلى التصاميم، مما يجعل العناصر تبدو ثلاثية الأبعاد أو مسلطة الضوء. إنها مثالية لملء الخلفيات التي تجذب الانتباه إلى موضوع مركزي، أو لتسليط الضوء على الأزرار أو الأيقونات حيث يلزم توهج خفيف، وتأثيرات صور إبداعية مثل الفينيت أو انفجارات الضوء. باستخدام الكود يمكنك تطبيق هذه التأثيرات بشكل ثابت عبر مكتبات أصول كبيرة.

## المشكلات الشائعة والنصائح

- **التأثير غير مرئي:** تأكد من أن `gradientOverlay.isVisible()` يُعيد `true`. بعض ملفات PSD تخفي التأثيرات افتراضيًا.  
- **فهرس الطبقة غير صحيح:** الطبقات تبدأ من الصفر؛ تحقق مرة أخرى أنك تستهدف الطبقة الصحيحة (`im.getLayers()[1]` تشير إلى الطبقة الثانية).  
- **تحويل الشفافية:** طريقة `setOpacity` تتوقع قيمة من نوع `byte`. تمرير `int` سيسبب خطأ تجميع؛ قم بالتحويل الصريح كما هو موضح.  
- **تحميل الموارد:** إذا صادفت `null` عند الوصول إلى التأثيرات، تحقق من ضبط `loadOptions.setLoadEffectsResource(true)` قبل تحميل الصورة.

## الأسئلة المتكررة

**س: هل يمكنني تطبيق تأثيرات تدرج متعددة على صورة واحدة؟**  
ج: نعم. استرجع `BlendingOptions` للطبقة، وتكرّر عبر مجموعة `Effects`، وأضف `GradientOverlayEffect` جديد لكل تدرج تحتاجه.

**س: ما هي التأثيرات الأخرى التي يمكنني دمجها مع تراكبات التدرج؟**  
ج: توفر Aspose.PSD الظلال، التوهجات، الحواف، والمزيد. كل تأثير يظهر في مصفوفة `Effects` ويمكن تكوينه بشكل مستقل.

**س: كيف يمكنني استكشاف الأخطاء إذا لم يتم عرض التأثيرات بشكل صحيح؟**  
ج: تأكد من أن PSD تم تحميله باستخدام `setLoadEffectsResource(true)`، تحقق من رؤية الطبقة، وتأكد من تعديل فهرس التأثير الصحيح.

**س: هل توجد نسخة تجريبية متاحة لـ Aspose.PSD for Java؟**  
ج: نعم، يمكنك الحصول على نسخة تجريبية مجانية [هنا](https://releases.aspose.com/).

**س: أين يمكنني شراء ترخيص لـ Aspose.PSD for Java؟**  
ج: زر [purchase page](https://purchase.aspose.com/buy) للحصول على معلومات الترخيص.

## أسئلة متكررة إضافية

**س: هل يمكنني تغيير اتجاه التدرج برمجيًا؟**  
ج: نعم. استخدم طريقة `GradientOverlayEffect.setAngle(float angle)` لتعيين زاوية التدرج بالدرجات. بالنسبة للتدرجات الدائرية تُهمل الزاوية، لكن يجب استدعاء الطريقة على أي حال.

**س: هل يدعم Aspose.PSD التدرجات الدائرية؟**  
ج: بالتأكيد. اضبط نمط التدرج إلى `GradientStyle.Radial` عبر خصائص `GradientOverlayEffect`.

**س: هل يتم الحفاظ على تراكبات التدرج عند تحويل PSD إلى صيغ أخرى (مثل PNG)؟**  
ج: عند تحويل PSD إلى صورة نقطية (مثل حفظ كـ PNG)، يتم الاحتفاظ بالنتيجة البصرية لتراكب التدرج، لكن يصبح التأثير نفسه جزءًا من بيانات البكسل.

**س: كيف يمكنني إزالة تراكب التدرج من طبقة؟**  
ج: استرجع `BlendingOptions` للطبقة، حدد `GradientOverlayEffect` في مجموعة `Effects`، واحذفها باستخدام `remove(effect)`.

**س: هل يمكن تحريك تغييرات التدرج؟**  
ج: رغم أن Aspose.PSD لا يدعم الرسوم المتحركة مباشرة، يمكنك إنشاء سلسلة من ملفات PSD بمعلمات تدرج مختلفة ثم تجميعها في فيديو أو GIF باستخدام مكتبة أخرى.

## الخاتمة

تهانينا! لقد تعلمت **how to create radial gradient java** لتطبيقه على صورك باستخدام Aspose.PSD for Java. باتباع الخطوات أعلاه، يمكنك برمجيًا إضافة، تعديل، وحفظ تراكبات التدرج، مما يمنحك تحكمًا إبداعيًا كاملًا في أصول PSD. جرّب ألوانًا مختلفة، وضعيات دمج، وقيم شفافية لتحقيق التأثير البصري الذي تحتاجه.

---

**آخر تحديث:** 2026-10-18  
**تم الاختبار مع:** Aspose.PSD for Java 24.12 (أحدث نسخة وقت الكتابة)  
**المؤلف:** Aspose  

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

الكود أعلاه يوضح كيفية:

* تحميل ملف PSD مع الحفاظ على موارد التأثير.  
* الوصول إلى أول تأثير للطبقة الثانية (المفترض أنه تراكب تدرج).  
* تحويل نمط التدرج إلى **Radial**، ضبط الألوان، الشفافية، ووضع دمج مثل **Lighten**.  
* حفظ الملف المعدل دون تعديل المصدر الأصلي.

### الخطوة 2: التحقق من التغييرات

بعد الحفظ، أعد تحميل الملف وتفحص `GradientOverlayEffect` للتأكد من تطبيق النمط الدائري، الألوان، والشفافية. خطوة التحقق هذه مفيدة في مجموعات الاختبار الآلية.

## لماذا تستخدم Aspose.PSD for Java؟

يدعم Aspose.PSD **50+** صيغ إدخال وإخراج — بما في ذلك PSD، PSB، TIFF، PNG، JPEG، BMP، GIF، وSVG — مما يتيح لك العمل مع مجموعة واسعة من الأصول دون الحاجة إلى محولات خارجية. تعالج المكتبة مستندات مئات الصفحات في أقل من ثانيتين على جهاز تطوير عادي، ولا تتطلب تثبيت Photoshop أبدًا.

## المشكلات الشائعة واستكشاف الأخطاء

* **التأثير غير مرئي** – تأكد من ضبط `loadOptions.setLoadEffectsResource(true)`؛ وإلا سيتم تخطي بيانات التدرج أثناء التحميل.  
* **الألوان غير صحيحة** – تحقق من أنك تستخدم كائنات `java.awt.Color`؛ تمرير null سيعيد القيم الافتراضية.  
* **تباطؤ الأداء على الملفات الكبيرة** – استخدم `PsdImage.setLoadOnDemand(true)` لتحميل الطبقات بشكل كسول وتقليل استهلاك الذاكرة.

## دروس ذات صلة

- [إنشاء تعبئة تدرج في PSD باستخدام Java و Aspose.PSD – إضافة طبقة تعبئة تدرج](/psd/java/psd-image-modification-conversion/add-gradient-fill-layer-psd-files/)
- [تراكب نمط في PSD: إضافة تأثيرات باستخدام Aspose.PSD for Java](/psd/java/advanced-image-effects/add-pattern-effects/)
- [تطبيق تراكب لون وضبط الشفافية في Java باستخدام Aspose.PSD](/psd/java/image-editing/color-overlay-effect/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}