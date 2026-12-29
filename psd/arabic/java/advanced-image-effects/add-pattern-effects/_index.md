---
date: 2026-12-29
description: تعلم كيفية إنشاء نمط مخصص في ملفات PSD باستخدام Aspose.PSD for Java.
  دليل خطوة بخطوة يوضح إضافة تغطية النمط، تغيير لون التغطية، تطبيق تغطية النسيج، وتعديل
  تأثيرات طبقات PSD.
images:
- /java/advanced-image-effects/add-pattern-overlay/og-image.png
keywords:
- create custom pattern
- add pattern overlay
- change overlay color
- apply texture overlay
- edit psd layer effect
lastmod: 2026-12-29
linktitle: إضافة تغطية النمط
og_description: تعلم كيفية إنشاء نمط مخصص في ملفات PSD باستخدام Aspose.PSD for Java.
  أضف تغطية النمط، غير لون التغطية، وطبق تغطية النسيج في دقائق.
og_image_alt: Developer guide showing pattern overlay effect added to a PSD using
  Aspose.PSD for Java
og_title: إنشاء نمط مخصص في PSD باستخدام Aspose.PSD for Java
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to create custom pattern in PSD files using Aspose.PSD for
    Java. Step‑by‑step guide shows adding pattern overlay, changing overlay color,
    applying texture overlay, and editing PSD layer effects.
  headline: Create custom pattern in PSD with Aspose.PSD for Java
  type: TechArticle
- description: Learn how to create custom pattern in PSD files using Aspose.PSD for
    Java. Step‑by‑step guide shows adding pattern overlay, changing overlay color,
    applying texture overlay, and editing PSD layer effects.
  name: Create custom pattern in PSD with Aspose.PSD for Java
  steps:
  - name: Load the PSD image
    text: Load the source PSD file while enabling the loading of effect resources.
      `LoadOptions` configures how a PSD file is read, and `setLoadEffectsResource(true)`
      ensures effect resources are loaded. > **Pro tip:** Keep `loadOptions.setLoadEffectsResource(true)`;
      otherwise the pattern overlay effect won’t be accessible.
  - name: Extract existing pattern overlay information
    text: '`PatternOverlayEffect` represents the pattern overlay layer effect and
      provides access to its settings. Retrieve the `PatternOverlayEffect` from the
      target layer (here we assume it’s the second layer, index 1). If your PSD uses
      a different layer order, adjust the index accordingly.'
  - name: Modify pattern overlay settings
    text: Now you can change color, opacity, blend mode, and offsets. These changes
      directly affect how the pattern is rendered on the layer. > **Why it matters:**
      Changing the blend mode to `Difference` creates a striking visual contrast,
      useful for highlighting texture details.
  - name: Edit the underlying pattern data
    text: '`PatternFillSettings` holds the bitmap that is tiled as the pattern. Replace
      the original pattern bitmap with a custom one. The example below builds a tiny
      4 × 2 pattern using a few basic colors. > **Common pitfall:** Forgetting to
      update the `PatternId` will leave the old pattern attached, causing '
  - name: Save the edited image
    text: Persist the changes to a new file. We also update the pattern name and ID
      in the settings before saving.
  - name: Verify the changes
    text: Reload the saved file and confirm that the overlay reflects the new settings.
      You can add unit‑test‑style assertions here (e.g., checking `patternOverlayEffect.getOpacity()`
      equals `193`) to automate verification.
    type: HowTo
- questions:
  - answer: Aspose.PSD for Java works independently, but you can combine it with libraries
      like ImageIO or TwelveMonkeys for additional format support.
    question: Can I use Aspose.PSD for Java with other Java image processing libraries?
  - answer: Refer to the [Aspose.PSD for Java documentation](https://reference.aspose.com/psd/java/)
      for a complete API reference.
    question: Where can I find detailed documentation for Aspose.PSD for Java?
  - answer: Yes, you can download a free trial from the [Aspose.PSD download page](https://releases.aspose.com/).
    question: Is there a free trial available for Aspose.PSD for Java?
  - answer: Visit the [Aspose.PSD forum](https://forum.aspose.com/c/psd/34) for community
      help or purchase a support plan for direct assistance.
    question: How can I get support for Aspose.PSD for Java?
  - answer: Yes, a temporary license is available through the [Aspose temporary license
      page](https://purchase.aspose.com/temporary-license/).
    question: Can I obtain a temporary license for Aspose.PSD for Java?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- pattern overlay
- Aspose.PSD
- Java image processing
- PSD effects
title: إنشاء نمط مخصص في PSD باستخدام Aspose.PSD for Java
url: /ar/java/advanced-image-effects/add-pattern-overlay/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إنشاء نمط مخصص في PSD باستخدام Aspose.PSD للـ Java

إذا كنت بحاجة إلى **إضافة تغطية نمط** إلى ملفات Photoshop (PSD) من تطبيق Java، فإن Aspose.PSD للـ Java يجعل المهمة بسيطة. في هذا البرنامج التعليمي ستتعلم كيفية تحميل ملف PSD، تعديل إعدادات تغطية النمط، وحفظ النتيجة — كل ذلك باستخدام شفرة واضحة وجاهزة للإنتاج. في النهاية ستفهم لماذا تُعد تغطية الأنماط مفيدة للعلامات التجارية، إنشاء القوام، وتوليد الصور الديناميكية. لمزيد من المعلومات، زر [موقع Aspose.PSD](https://releases.aspose.com/psd/java/).

## إجابات سريعة
- **ما الذي يمكنني تحقيقه؟** إضافة أو تعديل تأثيرات تغطية النمط على أي طبقة PSD.  
- **المكتبة المطلوبة؟** Aspose.PSD للـ Java (أحدث إصدار).  
- **المتطلبات المسبقة؟** JDK 8+، ملف JAR الخاص بـ Aspose.PSD، وعينة ملف PSD.  
- **الوقت النموذجي للتنفيذ؟** حوالي 10–15 دقيقة لتغطية أساسية.  
- **هل يمكنني إعادة استخدام الشفرة؟** نعم – نفس النهج يعمل مع أي PSD يحتوي على موارد نمط.

## ما هو تغطية النمط في PSD؟

تغطية النمط في PSD هي تأثير طبقة يقوم بتكرار صورة نقطية صغيرة (النمط) عبر الطبقة المحددة. يُستخدم عادةً للقوام، طوابع العلامة التجارية، أو الخلفيات الزخرفية. **يمكنك تغيير ألوان النمط، الإزاحات، وضع الدمج، وحتى استبدال الصورة النقطية الأساسية برمجياً.**

## لماذا تستخدم Aspose.PSD للـ Java لإضافة تغطية نمط؟

يمكنك إضافة تغطية نمط دون تثبيت Photoshop، مع الحفاظ على 100 % من دقة الطبقات أثناء التشغيل على Windows أو Linux أو macOS. يدعم Aspose.PSD **أكثر من 50 تنسيق إدخال وإخراج** ويمكنه معالجة مستندات مئات الصفحات دون تحميل الملف بالكامل إلى الذاكرة، مما يجعله مثالياً لأتمتة الخوادم.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

- Java Development Kit (JDK) 8 أو أحدث مثبت.  
- مكتبة Aspose.PSD للـ Java مضافة إلى مسار الفئة (classpath) في مشروعك. يمكنك تنزيلها من [موقع Aspose.PSD](https://releases.aspose.com/psd/java/).  
- عينة ملف PSD (مثال: `PatternOverlay.psd`) يحتوي بالفعل على تأثير تغطية نمط على إحدى طبقاته.

## استيراد الحزم

مساحة الأسماء `com.aspose.psd` تحتوي على جميع الفئات التي ستحتاجها.

```java
import com.aspose.psd.Color;
import com.aspose.psd.Image;
import com.aspose.psd.Rectangle;


import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.BlendMode;
import com.aspose.psd.fileformats.psd.layers.fillsettings.FillType;
import com.aspose.psd.fileformats.psd.layers.fillsettings.PatternFillSettings;
import com.aspose.psd.fileformats.psd.layers.layereffects.PatternOverlayEffect;
import com.aspose.psd.fileformats.psd.layers.layerresources.PattResource;
import com.aspose.psd.imageloadoptions.PsdLoadOptions;

import java.util.UUID;
```

## كيفية إنشاء نمط مخصص خطوة بخطوة

حمّل ملف PSD المصدر مع تمكين تحميل موارد التأثير. تقوم `LoadOptions` بتكوين طريقة قراءة ملف PSD، وتضمن `setLoadEffectsResource(true)` تحميل موارد التأثير. يوضح هذا الجواب المباشر الخطوة الأولى في 55 كلمة، ليمنحك نقطة بداية واضحة قبل الغوص في الشفرة.

### الخطوة 1: تحميل صورة PSD

**الإجابة المباشرة:** استخدم `LoadOptions loadOptions = new LoadOptions(); loadOptions.setLoadEffectsResource(true);` ثم أنشئ `PsdImage` باستخدام `new PsdImage("PatternOverlay.psd", loadOptions)`. تمثل `PsdImage` مستند Photoshop وتوفر الوصول إلى طبقاته وموارده. هذا يقوم بتحميل الملف ويجعل موارد تغطية النمط متاحة للتعديل.  

```java
// Load the PSD image
String sourceFileName = "YourImagePath/PatternOverlay.psd";
String exportPath = "YourExportPath/PatternOverlayChanged.psd";

PsdLoadOptions loadOptions = new PsdLoadOptions();
loadOptions.setLoadEffectsResource(true);

PsdImage im = (PsdImage)Image.load(sourceFileName, loadOptions);
```

> **نصيحة احترافية:** احتفظ بـ `loadOptions.setLoadEffectsResource(true)`؛ وإلا لن يكون تأثير تغطية النمط قابلًا للوصول.

### الخطوة 2: استخراج معلومات تغطية النمط الحالية

**الإجابة المباشرة:** استخرج `PatternOverlayEffect` من الطبقة المطلوبة عن طريق تحويل أول تأثير في مصفوفة تأثيرات الطبقة. على سبيل المثال، `PatternOverlayEffect patternOverlayEffect = (PatternOverlayEffect)layer.getEffects()[0];`. تمثل `PatternOverlayEffect` تأثير تغطية النمط وتوفر الوصول إلى إعداداته. يمنحك هذا التحكم الكامل في إعدادات التغطية الحالية.  

```java
// Extract information about the pattern overlay
PatternOverlayEffect patternOverlay = (PatternOverlayEffect)im.getLayers()[1].getBlendingOptions().getEffects()[0];
```

إذا كان ملف PSD الخاص بك يستخدم ترتيب طبقات مختلف، عدّل الفهرس وفقًا لذلك.

### الخطوة 3: تعديل إعدادات تغطية النمط

**الإجابة المباشرة:** غيّر لون التغطية، الشفافية، وضع الدمج، والإزاحات عبر كائن `PatternOverlayEffect` — على سبيل المثال، `patternOverlayEffect.setColor(Color.getGreen()); patternOverlayEffect.setOpacity(150); patternOverlayEffect.setBlendMode(BlendMode.Difference);`. هذه الخصائص تؤثر فورًا على طريقة عرض النمط.  

```java
// Modify pattern overlay settings
PatternFillSettings settings = patternOverlay.getSettings();
settings.setColor(Color.getGreen());
patternOverlay.setOpacity((byte)193);
patternOverlay.setBlendMode(BlendMode.Difference);
settings.setHorizontalOffset(15);
settings.setVerticalOffset(11);
```

> **لماذا هذا مهم:** تغيير وضع الدمج إلى `Difference` يخلق تباينًا بصريًا قويًا، مفيدًا لتسليط الضوء على تفاصيل القوام.

### الخطوة 4: تعديل بيانات النمط الأساسية

**الإجابة المباشرة:** استبدل الصورة النقطية المستخدمة للتكرار بإنشاء `PatternFillSettings` جديد، وتعيين `RasterImage` مخصص مبني من مصفوفة بكسلات، ثم ربطه بالتأثير عبر `patternOverlayEffect.setPatternFillSettings(settings);`. تخزن `PatternFillSettings` الصورة النقطية المستخدمة لتكرار النمط ومعاملاته ذات الصلة. يتيح لك ذلك تعريف أي تصميم قابل للتكرار تحتاجه.  

```java
// Edit the pattern data
PattResource resource;
UUID guid = UUID.randomUUID();
String newPatternName = "$$/Presets/Patterns/Pattern=Some new pattern name\0";

for (int i = 0; i < im.getGlobalLayerResources().length; i++) {
    if (im.getGlobalLayerResources()[i] instanceof PattResource) {
        resource = (PattResource)im.getGlobalLayerResources()[i];
        resource.setPatternId(guid.toString());
        resource.setName(newPatternName);
        resource.setPattern(new int[]{Color.getAqua().toArgb(), Color.getRed().toArgb(),
                        Color.getRed().toArgb(), Color.getAqua().toArgb(),
                        Color.getAqua().toArgb(), Color.getWhite().toArgb(),
                        Color.getWhite().toArgb(), Color.getAqua().toArgb()}, new Rectangle(0, 0, 4, 2));
    }
}
```

> **مشكلة شائعة:** نسيان تحديث `PatternId` سيترك النمط القديم مرفقًا، مما يجعل التغيير البصري غير مُطبق.

### الخطوة 5: حفظ الصورة المعدلة

**الإجابة المباشرة:** استدعِ `psdImage.save("PatternOverlayModified.psd", SaveFormat.Psd);` بعد تحديث التأثير واسم/معرف النمط. يتم كتابة الملف مع جميع التغييرات محفوظة، جاهزًا لمزيد من المعالجة أو الفحص اليدوي.  

```java
// Save the edited image
settings.setPatternName(newPatternName);
settings.setPatternId(guid.toString() + "\0");
im.save(exportPath);
```

### الخطوة 6: التحقق من التغييرات

**الإجابة المباشرة:** أعد تحميل ملف PSD المحفوظ باستخدام نفس `LoadOptions` وتفقد `patternOverlayEffect.getOpacity()` أو افتح الملف بصريًا في Photoshop لتأكيد ظهور النمط الجديد كما هو متوقع. يمكن إضافة تأكيدات بسيطة لأتمتة هذه العملية.  

```java
// Verify the changes in the edited file
PsdImage img = (PsdImage)Image.load(sourceFileName, loadOptions);
PatternOverlayEffect patternOverlayEffect = (PatternOverlayEffect)img.getLayers()[1].getBlendingOptions().getEffects()[0];

// Add assertions to ensure the changes have been applied successfully
```

يمكنك إضافة تأكيدات على نمط اختبار الوحدة هنا (مثلاً، التحقق من أن `patternOverlayEffect.getOpacity()` يساوي `193`) لأتمتة التحقق.

## كيفية تطبيق تغطية القوام باستخدام Aspose.PSD

حمّل صورة نقطية أكبر في كائن `PatternFillSettings` وقم بتكرارها عبر الطبقة. اضبط `horizontalOffset` و `verticalOffset` للتحكم في مسافة التكرار، مما يمنحك سيطرة كاملة على وضع القوام. من خلال ضبط هذه الإزاحات بدقة يمكنك إنشاء قوام سلس، تجنب الفواصل الظاهرة، ومحاذاة النمط بدقة مع عناصر التصميم الأخرى.

## كيفية تغيير لون تغطية النمط

تغيير لون التغطية سهل كما استدعاء `settings.setColor(...)`. تقوم طريقة `setColor` بتعيين `Color` جديد للتغطية، والذي يُستخدم عند عرض النمط. يوضح المثال في **الخطوة 3** تحويل اللون إلى الأخضر. يمكنك استخدام أي ثابت `Color` أو إنشاء قيمة ARGB مخصصة.

## كيفية إنشاء نمط PSD مخصص

الحلقة في **الخطوة 4** توضح كيفية إنشاء نمط مخصص برمجيًا. من خلال ملء مصفوفة `int[]` بقيم ARGB الخاصة بك وتحديد حجم المستطيل، يمكنك توليد أي نمط قابل للتكرار — مثالي لإنشاء قوام مخصص للعلامة التجارية بسرعة.

## المشكلات الشائعة والحلول

| المشكلة | السبب | الحل |
|-------|--------|-----|
| **النمط لا يتغير** | `PatternId` لم يتم تحديثه أو فهرس الطبقة غير صحيح | تأكد من تعديل `PattResource` الصحيح واستدعاء `settings.setPatternId(...)`. |
| **الألوان تظهر مقلوبة** | وضع الدمج تم تعيينه إلى `Difference` عن غير قصد | اختر وضع دمج يتطابق مع هدف التصميم (مثال: `Normal`، `Overlay`). |
| **PSD المُصدّر يفقد الطبقات** | استخدام نسخة قديمة من Aspose.PSD | قم بالترقية إلى أحدث إصدار من Aspose.PSD للـ Java. |
| `NullPointerException` على `getEffects()[0]` | الطبقة لا تحتوي على أي تأثيرات مطبقة | تحقق من أن الطبقة تحتوي فعليًا على `PatternOverlayEffect` قبل التحويل. |

## الأسئلة المتكررة

**س: هل يمكنني استخدام Aspose.PSD للـ Java مع مكتبات معالجة الصور الأخرى في Java؟**  
**ج:** يعمل Aspose.PSD للـ Java بشكل مستقل، لكن يمكنك دمجه مع مكتبات مثل ImageIO أو TwelveMonkeys للحصول على دعم إضافي للملفات.

**س: أين يمكنني العثور على وثائق مفصلة لـ Aspose.PSD للـ Java؟**  
**ج:** راجع [وثائق Aspose.PSD للـ Java](https://reference.aspose.com/psd/java/) للحصول على مرجع API كامل.

**س: هل هناك نسخة تجريبية مجانية متاحة لـ Aspose.PSD للـ Java؟**  
**ج:** نعم، يمكنك تنزيل نسخة تجريبية مجانية من [صفحة تنزيل Aspose.PSD](https://releases.aspose.com/).

**س: كيف يمكنني الحصول على دعم لـ Aspose.PSD للـ Java؟**  
**ج:** زر [منتدى Aspose.PSD](https://forum.aspose.com/c/psd/34) للحصول على مساعدة المجتمع أو اشترِ خطة دعم للحصول على مساعدة مباشرة.

**س: هل يمكنني الحصول على ترخيص مؤقت لـ Aspose.PSD للـ Java؟**  
**ج:** نعم، يتوفر ترخيص مؤقت عبر [صفحة الترخيص المؤقت لـ Aspose](https://purchase.aspose.com/temporary-license/).

---

**آخر تحديث:** 2026-12-29  
**تم الاختبار مع:** Aspose.PSD للـ Java 24.12 (أحدث إصدار وقت الكتابة)  
**المؤلف:** Aspose

## دروس ذات صلة

- [تغطية نمط PSD: إضافة تأثيرات باستخدام Aspose.PSD للـ Java](/psd/java/advanced-image-effects/add-pattern-effects/)
- [تطبيق تغطية لون وتعيين الشفافية في Java باستخدام Aspose.PSD](/psd/java/image-editing/color-overlay-effect/)
- [كيفية إضافة تعبئة: إضافة طبقة تعبئة لون إلى ملفات PSD باستخدام Java](/psd/java/modifying-converting-psd-images/add-color-fill-layer-psd-files/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}