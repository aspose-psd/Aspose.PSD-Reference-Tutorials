---
date: 2026-12-18
description: เรียนรู้วิธีปรับขนาดภาพ Java ด้วย Aspose.PSD for Java คู่มือขั้นตอนต่อขั้นตอนนี้ครอบคลุม
  Resize Type Enumeration การปรับขนาดภาพคุณภาพสูง และวิธีแปลง PSD เป็น JPEG.
keywords:
- resize image java
- resize without quality loss
- set image resolution
- image manipulation java
- how to resize image java
lastmod: 2026-12-18
linktitle: การปรับขนาดด้วย Resize Type Enumeration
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
title: วิธีปรับขนาดภาพ Java ด้วย Resize Type Enumeration
url: /th/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีปรับขนาดภาพ Java ด้วยการใช้ Resize Type Enumeration

## บทนำ

หากคุณกำลังมองหา **how to resize image java** อย่างมีประสิทธิภาพในโครงการ Java, Aspose.PSD for Java ให้ API ที่สะอาดและมีประสิทธิภาพสูง ในบทเรียนนี้เราจะอธิบายการโหลดไฟล์ PSD, การใช้ **Resize Type Enumeration** เพื่อการปรับขนาดภาพคุณภาพสูง, และสุดท้าย **convert PSD to JPEG** ไม่ว่าคุณจะสร้างโปรแกรมแก้ไขบนเดสก์ท็อปหรือสายงานอัตโนมัติบนเซิร์ฟเวอร์ ขั้นตอนเหล่านี้จะช่วยให้คุณควบคุมขนาด, คุณภาพ, และรูปแบบได้ด้วยเพียงไม่กี่บรรทัดของโค้ด

## คำตอบอย่างรวดเร็ว
- **ไลบรารีใดที่จัดการ resize image java?** Aspose.PSD for Java.  
- **ประเภทการปรับขนาดใดให้คุณภาพดีที่สุด?** `ResizeType.LanczosResample`.  
- **ฉันสามารถแปลง PSD เป็น JPEG หลังจากปรับขนาดได้หรือไม่?** ใช่ – เพียงบันทึกด้วย `JpegOptions`.  
- **ฉันต้องการใบอนุญาตสำหรับการใช้งานในผลิตภัณฑ์หรือไม่?** จำเป็นต้องมีใบอนุญาต Aspose.PSD ที่ถูกต้องสำหรับการใช้งานในผลิตภัณฑ์.  
- **วิธีนี้เหมาะกับการประมวลผลเป็นชุดขนาดใหญ่หรือไม่?** แน่นอน; API สามารถประมวลผลไฟล์ได้ถึง **2 GB** โดยไม่ต้องโหลดเอกสารทั้งหมดเข้าสู่หน่วยความจำ.

## วิธีปรับขนาดภาพ Java ด้วยการใช้ Resize Type Enumeration?

โหลดไฟล์ PSD ของคุณ, เลือกอัลกอริทึม LanczosResample, ระบุความกว้างและความสูงที่ต้องการ, แล้วเรียก `image.resize`. การเรียกนี้ในหนึ่งบรรทัดทำการรีแซมปลิงคุณภาพสูงพร้อมการใช้หน่วยความจำน้อย, โดยทั่วไปจะประมวลผลภาพขนาด 2000 × 1500 ภายในเวลาไม่ถึง **120 ms** บน CPU ระดับเซิร์ฟเวอร์มาตรฐาน.

## “how to resize image” คืออะไรใน Java?

**How to resize image** หมายถึงการเปลี่ยนแปลงมิติพิกเซลของภาพโดยโปรแกรมในขณะที่คงความสมบูรณ์ของภาพไว้. เมธอด `resize` ของ Aspose.PSD ที่รวมกับ enumeration `ResizeType` ให้การควบคุมที่แม่นยำต่ออัลกอริทึมการสเกล, ช่วยให้นักพัฒนารักษาคุณภาพได้ในหลายประเภทของไฟล์ต้นฉบับและขนาดเป้าหมาย.

## ทำไมต้องใช้ Resize Type Enumeration?

`ResizeType` ให้คุณเลือกอัลกอริทึมการรีแซมปลิงที่สมดุลระหว่างความเร็วและคุณภาพภาพดีที่สุด. ในหลายกรณี, **LanczosResample** ให้ผลลัพธ์ที่คมชัดด้วยค่าใช้จ่ายด้านประสิทธิภาพที่พอเหมาะ, ประมวลผลภาพ 2000 × 1500 ภายในเวลาไม่ถึง 120 ms บน CPU ระดับเซิร์ฟเวอร์ทั่วไป พร้อมคงรายละเอียดขอบไว้. API รองรับ **50+** รูปแบบไฟล์เข้าและออก และสามารถจัดการเอกสารหลายร้อยหน้าโดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ.

## ข้อกำหนดเบื้องต้น

1. **Java Development Environment** – ติดตั้งและกำหนดค่า JDK 8 หรือใหม่กว่า.  
2. **Aspose.PSD Library** – ดาวน์โหลด JAR ล่าสุดจาก [website](https://releases.aspose.com/psd/java/).  
3. **Sample PSD File** – ใช้ไฟล์ [sample.psd](Your Document Directory/sample.psd) ที่รวมอยู่ใน SDK สำหรับการทดสอบ.

## นำเข้าแพ็กเกจ

`Image` คือคลาสฐานสำหรับประเภทภาพทั้งหมดใน Aspose.PSD. เพิ่มการนำเข้าที่จำเป็นในไฟล์ซอร์ส Java ของคุณ:

```java
import com.aspose.psd.Image;
import com.aspose.psd.ResizeType;

import com.aspose.psd.imageoptions.JpegOptions;
```

คุณยังสามารถทดลองกับไฟล์ [sample.psd](Your Document Directory/sample.psd) ที่มาพร้อมกับ SDK ได้เช่นกัน.

## ขั้นตอนที่ 1: โหลดภาพ

### ตัวกำหนดการอ้างอิง
คลาส `RasterImage` เป็นอ็อบเจ็กต์หลักของ Aspose.PSD ที่แสดงภาพแบบแรสเตอร์ที่โหลดจากไฟล์ PSD.

โหลดไฟล์ PSD ของคุณเข้าสู่อินสแตนซ์ `RasterImage` เพื่อที่คุณจะได้จัดการพิกเซลของมัน:

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

// Load an existing image into an instance of RasterImage class
Image image = Image.load(sourceFile);
```

## ขั้นตอนที่ 2: ปรับขนาดภาพ

`image.resize(width, height, resizeType)` ปรับขนาดภาพตามมิติที่ระบุโดยใช้อัลกอริทึมที่เลือก.

ตอนนี้ปรับขนาดภาพที่โหลดโดยใช้ **Resize Type Enumeration**. ในตัวอย่างนี้เราใช้วิธี Lanczos Resample ซึ่งเหมาะเมื่อคุณ **how to resize image** ด้วยคุณภาพสูง:

```java
image.resize(300, 300, ResizeType.LanczosResample);
```

## ขั้นตอนที่ 3: บันทึกภาพที่ปรับขนาดแล้ว

`image.save(path, options)` เขียนภาพลง **disk** ในรูปแบบที่กำหนดโดย options ที่ให้.

หลังจากปรับขนาด, บันทึกภาพด้วยมิติที่ระบุและประเภทการปรับขนาดที่เลือก. ที่นี่เรายังแสดง **convert psd to jpeg** โดยบันทึกผลลัพธ์เป็นไฟล์ JPEG:

```java
String destName = dataDir + "ResizingwithResizeTypeEnumeration_out.jpg";
image.save(destName, new JpegOptions());
```

## ปัญหาทั่วไปและวิธีแก้

- **ภาพดูเบลอหลังการปรับขนาด** – ลอง `ResizeType` อื่นเช่น `Bicubic` หรือ `NearestNeighbour` เพื่อดูว่าอันไหนให้ผลลัพธ์ภาพที่ดีที่สุดสำหรับภาพของคุณ.  
- **OutOfMemoryError บนไฟล์ PSD ขนาดใหญ่** – ประมวลผลภาพเป็น **chunks** เล็กลงหรือเพิ่มขนาด **heap** ของ JVM (`-Xmx` flag). Aspose.PSD สามารถจัดการไฟล์ **2 GB** ได้โดยไม่ต้องโหลดเอกสารทั้งหมดเข้าสู่หน่วยความจำ.

## คำถามที่พบบ่อย

### Q1: Aspose.PSD for Java เหมาะกับโครงการขนาดเล็กและขนาดใหญ่หรือไม่?

A1: แน่นอน! Aspose.PSD for Java ถูกออกแบบมาเพื่อรองรับโครงการทุกขนาด, ให้ความสามารถในการขยายและประสิทธิภาพ.

### Q2: ฉันสามารถใช้ประเภทการปรับขนาดอื่นนอกจาก Lanczos Resample ได้หรือไม่?

A2: ใช่, Aspose.PSD for Java มีประเภทการปรับขนาดหลายแบบ, เช่น **NearestNeighbour**, **Bicubic**, และอื่น ๆ. ดูเอกสาร API เพื่อรายการเต็ม.

### Q3: ฉันจะหาแหล่งสนับสนุนเพิ่มเติมสำหรับ Aspose.PSD for Java ได้จากที่ไหน?

A3: หากมีคำถามหรือขอความช่วยเหลือ, เยี่ยมชม [Aspose.PSD forum](https://forum.aspose.com/c/psd/34).

### Q4: มีรุ่นทดลองฟรีสำหรับ Aspose.PSD for Java หรือไม่?

A4: ใช่, คุณสามารถเข้าถึง **free trial version** [free trial version](https://releases.aspose.com/).

### Q5: ฉันจะขอรับใบอนุญาตชั่วคราวสำหรับ Aspose.PSD for Java ได้อย่างไร?

A5: เพื่อขอรับใบอนุญาตชั่วคราว, เยี่ยมชม **temporary license page** [temporary license page](https://purchase.aspose.com/temporary-license/).

## คำถามที่พบบ่อยเพิ่มเติม

**Q: ฉันจะโปรแกรมแปลงไฟล์ PSD เป็น JPEG โดยไม่ปรับขนาดได้อย่างไร?**  
A: โหลด PSD ด้วย `Image.load`, แล้วเรียก `image.save("output.jpg", new JpegOptions());`.

**Q: สามารถรักษา DPI ดั้งเดิมเมื่อปรับขนาดได้หรือไม่?**  
A: ได้, คุณสามารถตั้งค่า `Resolution` บนวัตถุ `Image` ก่อนบันทึก.

**Q: ฉันสามารถเรียกใช้การปรับขนาดหลายครั้งต่อเนื่องได้หรือไม่?**  
A: แม้คุณจะเรียก `resize` หลายครั้ง, แต่การคำนวณมิติสุดท้ายและปรับขนาดครั้งเดียวจะมีประสิทธิภาพมากกว่า.

---

**อัปเดตล่าสุด:** 2026-12-18  
**ทดสอบด้วย:** Aspose.PSD for Java 24.12  
**ผู้เขียน:** Aspose  

## บทเรียนที่เกี่ยวข้อง

- [การปรับขนาดอย่างง่ายด้วย Aspose.PSD – ไลบรารีการจัดการภาพ Java](/psd/java/basic-image-operations/simple-resizing/)
- [การสเกลภาพคุณภาพสูงด้วย Bicubic Resampler ใน Aspose.PSD for Java](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)
- [วิธีแปลง PSD เป็น PNG และปรับขนาดอย่างสัดส่วนด้วย Aspose.PSD for Java](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}