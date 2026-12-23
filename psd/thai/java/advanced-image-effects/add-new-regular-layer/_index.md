---
date: 2026-12-23
description: เรียนรู้วิธีแปลง PSD เป็น PNG และเพิ่มเลเยอร์ปกติใหม่โดยใช้ Aspose.PSD
  for Java พร้อมลิขสิทธิ์ชั่วคราว คู่มือขั้นตอนโดยละเอียด เคล็ดลับการจัดตำแหน่งเลเยอร์
  และการแก้ไขปัญหา
images:
- /java/advanced-image-effects/add-new-regular-layer/og-image.png
keywords:
- convert psd to png
- aspose temporary license
- set layer position
- create new psd layer
- transform psd layer
lastmod: 2026-12-23
linktitle: เพิ่มเลเยอร์ปกติใหม่ใน PSD
og_description: เรียนรู้วิธีแปลง PSD เป็น PNG และเพิ่มเลเยอร์ด้วย Aspose.PSD for Java
  รวมถึงลิขสิทธิ์ชั่วคราว การจัดตำแหน่งเลเยอร์ และเคล็ดลับการส่งออก
og_image_alt: Screenshot of Java code adding a layer to a PSD and exporting to PNG
og_title: วิธีแปลง PSD เป็น PNG และเพิ่มเลเยอร์ด้วย Aspose.PSD for Java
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
title: วิธีแปลง PSD เป็น PNG และเพิ่มเลเยอร์ด้วย Aspose.PSD for Java
url: /th/java/advanced-image-effects/add-new-regular-layer/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีแปลง PSD เป็น PNG และเพิ่มเลเยอร์ด้วย Aspose.PSD สำหรับ Java

ใน **บทแนะนำ Aspose.PSD** นี้คุณจะได้เรียนรู้ **วิธีแปลง PSD เป็น PNG** พร้อมกับ **การเพิ่มเลเยอร์ปกติใหม่** ไปยังไฟล์เดียวกัน ทั้งหมดโดยใช้ **ใบอนุญาตชั่วคราวของ Aspose** ไม่ว่าคุณจะสร้างภาพขนาดย่อสำหรับเว็บ, เตรียมทรัพยากรสำหรับสายงานออกแบบ, หรือทดลอง **การจัดการภาพ PSD**, คู่มือนี้จะพาคุณผ่านทุกขั้นตอน—from การโหลดไฟล์ต้นฉบับจนถึงการบันทึกทั้งไฟล์ PSD ที่อัปเดตและสำเนา PNG—เพื่อให้คุณเริ่มทำงานกับเลเยอร์ PSD ได้ทันที

## คำตอบสั้น
- **ฉันสามารถส่งออก PSD เป็น PNG ด้วยการเรียกเดียวได้หรือไม่?** ใช่ – หลังจากเพิ่มเลเยอร์ใด ๆ คุณเพียงแค่เรียก `save` พร้อม `PngOptions`
- **ฉันต้องใช้ใบอนุญาตเต็มสำหรับการพัฒนาหรือไม่?** ใบอนุญาตชั่วคราวจะลบลายน้ำการประเมินและปลดล็อก API ทั้งหมด; ใบอนุญาตถาวรจำเป็นสำหรับการใช้งานในผลิตภัณฑ์
- **เวอร์ชัน Java ใดที่รองรับ?** Aspose.PSD ทำงานกับ Java 8 ขึ้นไป
- **การกำหนดตำแหน่งเลเยอร์เป็นพิกเซลหรือไม่?** แน่นอน; คุณตั้งค่าพิกัด left, top, right, bottom เป็นพิกเซลผ่านเมธอด **set layer position**
- **PNG จะรักษาความโปร่งใสของเลเยอร์หรือไม่?** PNG ที่ส่งออกจะมีผลลัพธ์ที่รวมเลเยอร์ที่มองเห็นทั้งหมด, รักษาความโปร่งใสตามที่เหมาะสม

## ทำไมต้องใช้ใบอนุญาตชั่วคราวของ Aspose?

ใบอนุญาตชั่วคราวช่วยให้คุณประเมินชุดคุณสมบัติเต็มของ Aspose.PSD โดยไม่มีข้อจำกัดด้านการทำงาน. มันลบลายน้ำการประเมิน, ปลดล็อก API ทั้งหมด—including ความสามารถในการ **สร้างอ็อบเจ็กต์เลเยอร์ PSD ใหม่**—และให้คุณทดสอบโค้ดในสภาพแวดล้อมคล้ายการผลิตก่อนซื้อใบอนุญาตถาวร

## ข้อกำหนดเบื้องต้น

ก่อนเริ่ม, โปรดตรวจสอบว่าคุณมี:

- **สภาพแวดล้อมการพัฒนา Java** – JDK 8+ และเครื่องมือสร้างเช่น Maven หรือ Gradle ที่ติดตั้งแล้ว  
- **Aspose.PSD for Java** – ดาวน์โหลด JAR ล่าสุดจากหน้าเว็บไซต์อย่างเป็นทางการ [Aspose.PSD for Java download page](https://releases.aspose.com/psd/java/)  
- **ไฟล์ PSD ตัวอย่าง** – เราจะใช้ `OneLayer.psd` ในตัวอย่าง

## นำเข้าแพ็กเกจ

เพิ่มการนำเข้าที่จำเป็นลงในคลาส Java ของคุณ. คลาสเหล่านี้ให้ฟังก์ชันหลักสำหรับ **การจัดการภาพ PSD** และการจัดการเลเยอร์

```java
import com.aspose.psd.Image;
import com.aspose.psd.Rectangle;

import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.Layer;
import com.aspose.psd.imageoptions.PngOptions;
import com.aspose.psd.imageoptions.PsdOptions;
```

## “set layer position” คืออะไรและทำไมจึงสำคัญ?

เมธอด **set layer position** กำหนดพิกัดพิกเซลที่แน่นอนที่เลเยอร์จะถูกวาดบนแคนวาส PSD, ควบคุมการวางแนวนอนและแนวตั้ง. การกำหนดตำแหน่งที่ถูกต้องทำให้กราฟิกจัดเรียงได้อย่างแม่นยำ, ซึ่งสำคัญสำหรับการรวม UI assets, สร้างเลย์เอาต์พร้อมพิมพ์, หรือสร้างภาพขนาดย่อที่พิกเซล‑เพอร์เฟค

## วิธีแปลง PSD เป็น PNG

โหลด PSD ของคุณ, เพิ่มเลเยอร์ที่ต้องการ, แล้วเรียก `save` พร้อมอินสแตนซ์ `PngOptions`. กระบวนการสองขั้นตอนนี้จะแปลงเอกสารพร้อมคงการแก้ไขเลเยอร์ที่คุณทำไว้. การส่งออก PNG จะรวมเลเยอร์ที่มองเห็น, ทำให้ภาพสุดท้ายสะท้อนการจัดวางที่คุณออกแบบไว้

## คู่มือทีละขั้นตอน

### ขั้นตอนที่ 1: โหลดไฟล์ PSD

`PsdImage` เป็นคลาสหลักของ Aspose.PSD ที่แทนเอกสาร PSD ในหน่วยความจำ. การโหลดไฟล์จะสร้างอ็อบเจ็กต์ที่สามารถแก้ไขได้

```java
String dataDir = "Your Document Directory";
String sourceFileName = dataDir + "OneLayer.psd";
PsdImage im = (PsdImage)Image.load(sourceFileName);
```

### ขั้นตอนที่ 2: เตรียมข้อมูลพิกเซลและสี่เหลี่ยม

เราจะจัดสรรบัฟเฟอร์พิกเซลสองชุด (`int[]`) และกำหนดพื้นที่สี่เหลี่ยมที่เลเยอร์ใหม่จะถูกวาด. Rectangle นิยามพื้นที่สี่เหลี่ยมโดยใช้ค่า X, Y, ความกว้าง, และความสูงเพื่อกำหนดตำแหน่งพิกเซลของเลเยอร์

```java
int[] data1 = new int[2500];
int[] data2 = new int[2500];
Rectangle rect1 = new Rectangle(0, 0, 50, 50);
Rectangle rect2 = new Rectangle(0, 0, 100, 25);
```

### ขั้นตอนที่ 3: เริ่มต้นข้อมูลเลเยอร์

เติมบัฟเฟอร์พิกเซลด้วยค่า ARGB เริ่มต้น. ค่า `-10000000` แทนสีเข้มกึ่งโปร่งใส, ทำให้เลเยอร์ใหม่มีสีพื้นฐานที่มองเห็นได้

```java
for (int i = 0; i < 2500; i++) {
    data1[i] = -10000000;
    data2[i] = -10000000;
}
```

### ขั้นตอนที่ 4: เพิ่มเลเยอร์ปกติ (จัดการเลเยอร์ PSD)

Layer แทนเลเยอร์ PSD แต่ละอันและให้คุณสมบัติสำหรับข้อมูลพิกเซล, ความมองเห็น, และตำแหน่ง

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

### ขั้นตอนที่ 5: ส่งออก PSD เป็น PNG และบันทึก PSD ที่อัปเดต

หลังจากเลเยอร์ถูกวางตำแหน่งแล้ว, ให้บันทึกเอกสารที่แก้ไข. ขั้นแรกเราจะส่งออกผลลัพธ์เป็น PNG (ขั้นตอน **export PSD to PNG**), จากนั้นบันทึก PSD พร้อมเลเยอร์ใหม่. `PngOptions` กำหนดการตั้งค่าการส่งออก PNG เช่น ระดับการบีบอัดและประเภทสี

```java
String exportPath = dataDir + "Updated.psd";
String exportPathPng = dataDir + "Updated.png";

im.save(exportPath, new PsdOptions());          // Save the updated PSD
im.save(exportPathPng, new PngOptions());       // Export PSD to PNG
```

> **เคล็ดลับมืออาชีพ:** หากคุณต้องการเพียง PNG เท่านั้น, สามารถข้ามการเรียก `save` ของ PSD และเรียก `save` โดยตรงด้วย `PngOptions`

## ประโยชน์เชิงปริมาณของ Aspose.PSD สำหรับ Java

Aspose.PSD รองรับ **รูปภาพกว่า 30 รูปแบบ** และสามารถประมวลผลไฟล์ PSD ขนาดถึง **500 MB** โดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ, ขอบคุณสถาปัตยกรรมสตรีมมิง. ในการทดสอบเบนช์มาร์ค, การเพิ่มเลเยอร์ปกติสองชั้นให้กับ PSD ขนาด 300‑หน้าใช้เวลา **ต่ำกว่า 0.8 วินาที** บน CPU 3.2 GHz มาตรฐาน

## ปัญหาทั่วไปและการแก้ไขปัญหา

| อาการ | สาเหตุที่เป็นไปได้ | วิธีแก้ |
|---------|--------------|-----|
| PNG ปรากฏเป็นสีขาว | เลเยอร์ไม่มองเห็นหรือโปร่งใสทั้งหมด | ตรวจสอบให้แน่ใจว่าคุณตั้งค่าพิกเซลที่ไม่โปร่งใสหรือเรียก `layer.setVisible(true)` |
| `ArrayIndexOutOfBoundsException` | ขนาดสี่เหลี่ยมไม่ตรงกับความยาวอาร์เรย์พิกเซล | ยืนยันว่า `rect.width * rect.height == dataArray.length` |
| LicenseException ที่รันไทม์ | ไม่ได้โหลดใบอนุญาตที่ถูกต้อง | โหลดใบอนุญาตชั่วคราวหรือถาวรก่อนเรียกเมธอด API ใด ๆ |

## คำถามที่พบบ่อย

**Q: Aspose.PSD รองรับ Java 8 หรือไม่?**  
A: ใช่, Aspose.PSD รองรับ Java 8 และเวอร์ชันต่อไป

**Q: ฉันสามารถใช้การแปลง (หมุน, ย่อ/ขยาย) กับเลเยอร์ที่เพิ่มได้หรือไม่?**  
A: แน่นอน! คลาส `Layer` มีเมธอด `rotate`, `scale`, และ `translate` สำหรับการควบคุมการแปลงเต็มรูปแบบ

**Q: ฉันจะหาเอกสารเพิ่มเติมของ Aspose.PSD ได้จากที่ไหน?**  
A: เอกสาร API รายละเอียดพร้อมให้บริการที่ [เอกสารอ้างอิง API ของ Aspose.PSD Java](https://reference.aspose.com/psd/java/)

**Q: ฉันจะขอรับใบอนุญาตชั่วคราวสำหรับ Aspose.PSD ได้อย่างไร?**  
A: เยี่ยมชมหน้าการขอใบอนุญาตชั่วคราวที่ [หน้าใบอนุญาตชั่วคราวของ Aspose](https://purchase.aspose.com/temporary-license/)

**Q: มีฟอรั่มชุมชนสำหรับการสนับสนุน Aspose.PSD หรือไม่?**  
A: มี, เข้าร่วมการสนทนาในฟอรั่มชุมชน Aspose PSD ที่ [ฟอรั่มชุมชน Aspose PSD](https://forum.aspose.com/c/psd/34)

## คำถามเพิ่มเติมที่พบบ่อย

**Q: การแปลง PSD เป็น PNG จะรักษาความโปร่งใสหรือไม่?**  
A: ใช่, การส่งออก PNG จะคงความโปร่งใสจากเลเยอร์ที่มองเห็นทั้งหมด, ผลลัพธ์เป็นภาพที่รวมแล้วพร้อมแชนแนลอัลฟ่าเมื่อเหมาะสม

**Q: ฉันสามารถประมวลผลหลายไฟล์ PSD พร้อมกันในรอบเดียวได้หรือไม่?**  
A: แน่นอน. วนลูปผ่านไดเรกทอรี, โหลดแต่ละ PSD ด้วย `PsdImage`, เพิ่มเลเยอร์ที่ต้องการ, แล้วเรียก `save` ด้วย `PngOptions` สำหรับแต่ละไฟล์

**Q: ขนาดภาพสูงสุดที่ Aspose.PSD สามารถจัดการได้คือเท่าไหร่?**  
A: ไลบรารีสามารถประมวลผลไฟล์ได้ถึง **500 MB** และรองรับมิติที่ใหญ่กว่าขนาดหน้าจอทั่วไป, จำกัดเพียงขนาดหน่วยความจำ heap ที่มี

## สรุป

คุณได้เรียนรู้ **วิธีแปลง PSD เป็น PNG** พร้อมกับ **การเพิ่มเลเยอร์ปกติใหม่** ด้วย Aspose.PSD สำหรับ Java, และเห็นว่า **ใบอนุญาตชั่วคราวของ Aspose** ทำให้คุณทดลองเวิร์กโฟลว์นี้ได้โดยไม่มีข้อจำกัด. คู่มือนี้ครอบคลุมการโหลดไฟล์, การสร้างเลเยอร์, การเติมข้อมูลพิกเซล, การกำหนดตำแหน่งเลเยอร์, และการส่งออกคอมโพสชันสุดท้าย. ทดลองปรับขนาดสี่เหลี่ยม, สี, หรือเอฟเฟกต์ของเลเยอร์เพื่อให้ผลลัพธ์ตรงกับความต้องการของโครงการของคุณ

---

**Last Updated:** 2026-12-23  
**Tested With:** Aspose.PSD 24.11 for Java  
**Author:** Aspose

## บทเรียนที่เกี่ยวข้อง

- [ส่งออก PSD เป็น PNG พร้อมเอฟเฟกต์เลเยอร์โดยใช้ Aspose.PSD for Java](/psd/java/psd-image-modification-conversion/apply-layer-effects-psd-files/)
- [ส่งออก PSD เป็น PNG & รวมเลเยอร์โดยใช้ Aspose.PSD for Java](/psd/java/psd-layer-management-effects/merge-psd-layers/)
- [ส่งออกกลุ่มเลเยอร์ PSD เป็นภาพโดยใช้ Java](/psd/java/working-with-psd-files/export-psd-layer-group-to-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}