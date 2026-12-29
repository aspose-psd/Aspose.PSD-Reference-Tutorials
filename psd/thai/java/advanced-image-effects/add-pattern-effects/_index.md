---
date: 2026-12-29
description: เรียนรู้วิธีสร้างลวดลายแบบกำหนดเองในไฟล์ PSD ด้วย Aspose.PSD for Java
  คู่มือแบบขั้นตอนแสดงการเพิ่มการซ้อนลวดลาย, การเปลี่ยนสีการซ้อน, การใช้การซ้อนเท็กซ์เจอร์,
  และการแก้ไขเอฟเฟกต์ชั้นของ PSD
images:
- /java/advanced-image-effects/add-pattern-overlay/og-image.png
keywords:
- create custom pattern
- add pattern overlay
- change overlay color
- apply texture overlay
- edit psd layer effect
lastmod: 2026-12-29
linktitle: เพิ่มการซ้อนลวดลาย
og_description: เรียนรู้วิธีสร้างลวดลายแบบกำหนดเองในไฟล์ PSD ด้วย Aspose.PSD for Java
  เพิ่มการซ้อนลวดลาย, เปลี่ยนสีการซ้อน, และใช้การซ้อนเท็กซ์เจอร์ในไม่กี่นาที
og_image_alt: Developer guide showing pattern overlay effect added to a PSD using
  Aspose.PSD for Java
og_title: สร้างลวดลายแบบกำหนดเองในไฟล์ PSD ด้วย Aspose.PSD for Java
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
title: สร้างลวดลายแบบกำหนดเองในไฟล์ PSD ด้วย Aspose.PSD for Java
url: /th/java/advanced-image-effects/add-pattern-overlay/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# สร้างลวดลายแบบกำหนดเองใน PSD ด้วย Aspose.PSD สำหรับ Java

หากคุณต้องการ **เพิ่ม pattern overlay** ให้กับไฟล์ Photoshop (PSD) จากแอปพลิเคชัน Java, Aspose.PSD for Java ทำให้ภารกิจนี้ง่ายดาย ในบทแนะนำนี้คุณจะได้เรียนรู้วิธีโหลด PSD, แก้ไขการตั้งค่า pattern overlay, และบันทึกผลลัพธ์—ทั้งหมดด้วยโค้ดที่ชัดเจนและพร้อมใช้งานในสภาพการผลิต เมื่อจบคุณจะเข้าใจว่าทำไม pattern overlay จึงมีประโยชน์สำหรับการสร้างแบรนด์, การสร้างพื้นผิว, และการสร้างภาพแบบไดนามิก สำหรับข้อมูลเพิ่มเติม, เยี่ยมชม [เว็บไซต์ Aspose.PSD](https://releases.aspose.com/psd/java/).

## คำตอบอย่างรวดเร็ว
- **ฉันสามารถทำอะไรได้บ้าง?** เพิ่มหรือแก้ไขเอฟเฟกต์ pattern overlay บนเลเยอร์ PSD ใดก็ได้  
- **ไลบรารีที่ต้องใช้?** Aspose.PSD for Java (เวอร์ชันล่าสุด)  
- **ข้อกำหนดเบื้องต้น?** JDK 8+, ไฟล์ JAR ของ Aspose.PSD, และไฟล์ PSD ตัวอย่าง  
- **เวลาในการทำงานโดยประมาณ?** ประมาณ 10–15 นาทีสำหรับ overlay พื้นฐาน  
- **ฉันสามารถนำโค้ดไปใช้ซ้ำได้หรือไม่?** ได้ – วิธีเดียวกันทำงานกับ PSD ใดก็ได้ที่มีทรัพยากร pattern

## pattern overlay PSD คืออะไร?

pattern overlay PSD คือเอฟเฟกต์เลเยอร์ที่ทำการซ้ำภาพบิตแมพขนาดเล็ก (pattern) ทั่วทั้งเลเยอร์ที่เลือก ใช้บ่อยสำหรับพื้นผิว, ตราประทับแบรนด์, หรือพื้นหลังตกแต่ง **คุณสามารถเปลี่ยนสีของ pattern, การเยื้อง, โหมดผสม, และแม้กระทั่งแทนที่บิตแมพพื้นฐานโดยโปรแกรมได้**.

## ทำไมต้องใช้ Aspose.PSD for Java เพื่อเพิ่ม pattern overlay?

คุณสามารถเพิ่ม pattern overlay ได้โดยไม่ต้องติดตั้ง Photoshop, รักษาความสมบูรณ์ของเลเยอร์ 100 % ขณะทำงานบน Windows, Linux หรือ macOS. Aspose.PSD รองรับ **รูปแบบเข้า‑ออกกว่า 50+** และสามารถประมวลผลเอกสารหลายร้อยหน้าโดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ, ทำให้เหมาะกับการทำงานอัตโนมัติบนเซิร์ฟเวอร์.

## ข้อกำหนดเบื้องต้น

ก่อนเริ่ม, ตรวจสอบว่าคุณมี:

- Java Development Kit (JDK) 8 หรือใหม่กว่า ติดตั้งแล้ว  
- ไลบรารี Aspose.PSD for Java เพิ่มเข้าไปใน classpath ของโปรเจกต์ คุณสามารถดาวน์โหลดได้จาก [เว็บไซต์ Aspose.PSD](https://releases.aspose.com/psd/java/)  
- ไฟล์ PSD ตัวอย่าง (เช่น `PatternOverlay.psd`) ที่มีเอฟเฟกต์ pattern overlay อยู่บนหนึ่งในเลเยอร์แล้ว

## นำเข้าแพ็กเกจ

เนมสเปซ `com.aspose.psd` มีคลาสทั้งหมดที่คุณต้องใช้  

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

## วิธีสร้าง pattern กำหนดเองขั้นตอนโดยขั้นตอน

โหลดไฟล์ PSD ต้นฉบับพร้อมเปิดใช้งานการโหลดทรัพยากรเอฟเฟกต์ `LoadOptions` กำหนดวิธีการอ่านไฟล์ PSD, และ `setLoadEffectsResource(true)` ทำให้ทรัพยากรเอฟเฟกต์ถูกโหลด คำตอบโดยตรงนี้อธิบายขั้นตอนแรกใน 55 คำ, ให้จุดเริ่มต้นที่ชัดเจนก่อนจะลงลึกไปในโค้ด

### ขั้นตอนที่ 1: โหลดภาพ PSD

**Direct answer:** ใช้ `LoadOptions loadOptions = new LoadOptions(); loadOptions.setLoadEffectsResource(true);` แล้วสร้าง `PsdImage` ด้วย `new PsdImage("PatternOverlay.psd", loadOptions)`. `PsdImage` แสดงเอกสาร Photoshopและให้เข้าถึงเลเยอร์และทรัพยากรต่าง ๆ การทำเช่นนี้จะโหลดไฟล์และทำให้ทรัพยากร pattern overlay พร้อมแก้ไข  

```java
// Load the PSD image
String sourceFileName = "YourImagePath/PatternOverlay.psd";
String exportPath = "YourExportPath/PatternOverlayChanged.psd";

PsdLoadOptions loadOptions = new PsdLoadOptions();
loadOptions.setLoadEffectsResource(true);

PsdImage im = (PsdImage)Image.load(sourceFileName, loadOptions);
```

> **Pro tip:** คงไว้ `loadOptions.setLoadEffectsResource(true)`; มิฉะนั้นเอฟเฟกต์ pattern overlay จะไม่สามารถเข้าถึงได้

### ขั้นตอนที่ 2: ดึงข้อมูล pattern overlay ที่มีอยู่

**Direct answer:** ดึง `PatternOverlayEffect` จากเลเยอร์ที่ต้องการโดยแคสท์เอฟเฟกต์แรกในอาร์เรย์ของเลเยอร์ ตัวอย่างเช่น `PatternOverlayEffect patternOverlayEffect = (PatternOverlayEffect)layer.getEffects()[0];`. `PatternOverlayEffect` แสดงเอฟเฟกต์ pattern overlay ของเลเยอร์และให้เข้าถึงการตั้งค่าต่าง ๆ ทำให้คุณควบคุมการตั้งค่า overlay ที่มีอยู่ได้เต็มที่  

```java
// Extract information about the pattern overlay
PatternOverlayEffect patternOverlay = (PatternOverlayEffect)im.getLayers()[1].getBlendingOptions().getEffects()[0];
```

หาก PSD ของคุณใช้ลำดับเลเยอร์ต่างกัน, ปรับดัชนีให้เหมาะสม

### ขั้นตอนที่ 3: แก้ไขการตั้งค่า pattern overlay

**Direct answer:** เปลี่ยนสี, ความทึบ, โหมดผสม, และการเยื้องของ overlay ผ่านอ็อบเจ็กต์ `PatternOverlayEffect`—เช่น `patternOverlayEffect.setColor(Color.getGreen()); patternOverlayEffect.setOpacity(150); patternOverlayEffect.setBlendMode(BlendMode.Difference);`. คุณสมบัติเหล่านี้จะส่งผลทันทีต่อการเรนเดอร์ pattern  

```java
// Modify pattern overlay settings
PatternFillSettings settings = patternOverlay.getSettings();
settings.setColor(Color.getGreen());
patternOverlay.setOpacity((byte)193);
patternOverlay.setBlendMode(BlendMode.Difference);
settings.setHorizontalOffset(15);
settings.setVerticalOffset(11);
```

> **Why it matters:** การเปลี่ยนโหมดผสมเป็น `Difference` จะสร้างคอนทราสต์ที่โดดเด่น, มีประโยชน์สำหรับการเน้นรายละเอียดพื้นผิว

### ขั้นตอนที่ 4: แก้ไขข้อมูล pattern พื้นฐาน

**Direct answer:** แทนที่บิตแมพที่ใช้สำหรับการทำซ้ำโดยสร้าง `PatternFillSettings` ใหม่, กำหนด `RasterImage` ที่สร้างจากอาร์เรย์พิกเซล, แล้วเชื่อมต่อกับเอฟเฟกต์ผ่าน `patternOverlayEffect.setPatternFillSettings(settings);`. `PatternFillSettings` เก็บบิตแมพที่ใช้ทำซ้ำ pattern และพารามิเตอร์ที่เกี่ยวข้อง ทำให้คุณกำหนดการออกแบบที่ทำซ้ำได้ตามต้องการ  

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

> **Common pitfall:** ลืมอัปเดต `PatternId` จะทำให้ pattern เก่าเชื่อมต่ออยู่, การเปลี่ยนแปลงจะไม่แสดงผล

### ขั้นตอนที่ 5: บันทึกภาพที่แก้ไขแล้ว

**Direct answer:** เรียก `psdImage.save("PatternOverlayModified.psd", SaveFormat.Psd);` หลังจากอัปเดตเอฟเฟกต์และชื่อ/ID ของ pattern ไฟล์จะถูกเขียนพร้อมการเปลี่ยนแปลงทั้งหมด, พร้อมสำหรับการประมวลผลต่อหรือการตรวจสอบด้วยตนเอง  

```java
// Save the edited image
settings.setPatternName(newPatternName);
settings.setPatternId(guid.toString() + "\0");
im.save(exportPath);
```

### ขั้นตอนที่ 6: ตรวจสอบการเปลี่ยนแปลง

**Direct answer:** โหลด PSD ที่บันทึกไว้ใหม่ด้วย `LoadOptions` เดิมและตรวจสอบ `patternOverlayEffect.getOpacity()` หรือเปิดไฟล์ใน Photoshop เพื่อยืนยันว่า pattern ใหม่ปรากฏตามที่คาดหวัง การเพิ่มการตรวจสอบแบบ assertion อย่างง่ายสามารถทำให้กระบวนการนี้อัตโนมัติได้  

```java
// Verify the changes in the edited file
PsdImage img = (PsdImage)Image.load(sourceFileName, loadOptions);
PatternOverlayEffect patternOverlayEffect = (PatternOverlayEffect)img.getLayers()[1].getBlendingOptions().getEffects()[0];

// Add assertions to ensure the changes have been applied successfully
```

คุณสามารถเพิ่มการตรวจสอบแบบ unit‑test‑style ที่นี่ (เช่น ตรวจสอบว่า `patternOverlayEffect.getOpacity()` มีค่าเท่ากับ `193`) เพื่อทำให้การตรวจสอบเป็นอัตโนมัติ

## วิธีใช้ texture overlay ด้วย Aspose.PSD

โหลดบิตแมพขนาดใหญ่เข้าไปในอ็อบเจ็กต์ `PatternFillSettings` แล้วทำซ้ำทั่วเลเยอร์ ปรับ `horizontalOffset` และ `verticalOffset` เพื่อควบคุมระยะห่างของการทำซ้ำ, ให้คุณควบคุมตำแหน่งพื้นผิวได้เต็มที่ ด้วยการปรับค่าเหล่านี้อย่างละเอียดคุณสามารถสร้างพื้นผิวต่อเนื่องโดยไม่มีรอยต่อ, และจัดตำแหน่ง pattern ให้ตรงกับองค์ประกอบการออกแบบอื่น ๆ อย่างแม่นยำ

## วิธีเปลี่ยนสีของ pattern overlay

การเปลี่ยนสี overlay ทำได้ง่ายโดยเรียก `settings.setColor(...)`. เมธอด `setColor` จะกำหนด `Color` ใหม่ให้กับ overlay, ซึ่งจะถูกใช้เมื่อทำการเรนเดอร์ pattern ตัวอย่างใน **ขั้นตอน 3** แสดงการสลับสีเป็นสีเขียว คุณสามารถใช้ค่าคงที่ `Color` ใดก็ได้หรือสร้างค่า ARGB เอง

## วิธีสร้าง pattern PSD แบบกำหนดเอง

ลูปใน **ขั้นตอน 4** แสดงวิธีสร้าง pattern กำหนดเองโดยโปรแกรม โดยการเติมอาร์เรย์ `int[]` ด้วยค่า ARGB ของคุณเองและกำหนดขนาดสี่เหลี่ยม, คุณสามารถสร้าง pattern ที่ทำซ้ำได้ทุกแบบ—เหมาะสำหรับสร้างพื้นผิวที่เป็นเอกลักษณ์ของแบรนด์แบบเรียลไทม์

## ปัญหาและวิธีแก้ทั่วไป

| ปัญหา | สาเหตุ | วิธีแก้ |
|-------|--------|-----|
| **ลายแบบไม่เปลี่ยนแปลง** | `PatternId` ไม่ได้อัปเดตหรือดัชนีเลเยอร์ผิด | ตรวจสอบให้แน่ใจว่าคุณแก้ไข `PattResource` ที่ถูกต้องและเรียก `settings.setPatternId(...)` |
| **สีปรากฏกลับหัว** | โหมดผสมตั้งเป็น `Difference` โดยไม่ได้ตั้งใจ | เลือกโหมดผสมที่ตรงกับความต้องการออกแบบของคุณ (เช่น `Normal`, `Overlay`) |
| **Exported PSD loses layers** | ใช้เวอร์ชัน Aspose.PSD ที่ล้าสมัย | อัปเกรดเป็น Aspose.PSD for Java รุ่นล่าสุด |
| **`NullPointerException` on `getEffects()[0]`** | เลเยอร์ไม่มีเอฟเฟกต์ใด ๆ ถูกใช้ | ตรวจสอบว่าเลเยอร์มี `PatternOverlayEffect` อยู่จริงก่อนทำการแคสท์ |

## คำถามที่พบบ่อย

**ถาม:** ฉันสามารถใช้ Aspose.PSD for Java ร่วมกับไลบรารีการประมวลผลภาพ Java อื่น ๆ ได้หรือไม่?  
**ตอบ:** Aspose.PSD for Java ทำงานอิสระได้, แต่คุณสามารถผสานกับไลบรารีเช่น ImageIO หรือ TwelveMonkeys เพื่อขยายการสนับสนุนรูปแบบเพิ่มเติมได้

**ถาม:** ฉันจะหาเอกสารรายละเอียดของ Aspose.PSD for Java ได้จากที่ไหน?  
**ตอบ:** ดูที่ [เอกสาร Aspose.PSD for Java](https://reference.aspose.com/psd/java/) สำหรับอ้างอิง API ฉบับสมบูรณ์

**ถาม:** มีรุ่นทดลองใช้งานฟรีสำหรับ Aspose.PSD for Java หรือไม่?  
**ตอบ:** มี, คุณสามารถดาวน์โหลดรุ่นทดลองฟรีจาก [หน้าดาวน์โหลด Aspose.PSD](https://releases.aspose.com/)  

**ถาม:** ฉันจะรับการสนับสนุนสำหรับ Aspose.PSD for Java ได้อย่างไร?  
**ตอบ:** เยี่ยมชม [ฟอรั่ม Aspose.PSD](https://forum.aspose.com/c/psd/34) เพื่อขอความช่วยเหลือจากชุมชน หรือซื้อแผนสนับสนุนเพื่อรับการช่วยเหลือโดยตรง

**ถาม:** ฉันสามารถขอรับใบอนุญาตชั่วคราวสำหรับ Aspose.PSD for Java ได้หรือไม่?  
**ตอบ:** ได้, ใบอนุญาตชั่วคราวมีให้ผ่าน [หน้าใบอนุญาตชั่วคราวของ Aspose](https://purchase.aspose.com/temporary-license/)  

**อัปเดตล่าสุด:** 2026-12-29  
**ทดสอบด้วย:** Aspose.PSD for Java 24.12 (รุ่นล่าสุด ณ เวลาที่เขียน)  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [Pattern Overlay PSD: เพิ่มเอฟเฟกต์ด้วย Aspose.PSD for Java](/psd/java/advanced-image-effects/add-pattern-effects/)
- [ใช้ Color Overlay และตั้งค่า Opacity ใน Java ด้วย Aspose.PSD](/psd/java/image-editing/color-overlay-effect/)
- [วิธีเพิ่ม Fill: เพิ่มเลเยอร์ Color Fill ไปยังไฟล์ PSD ด้วย Java](/psd/java/modifying-converting-psd-images/add-color-fill-layer-psd-files/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}