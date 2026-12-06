---
date: 2026-12-06
description: เรียนรู้วิธีพลิกภาพและแปลง PSD เป็น JPEG ด้วย Aspose.PSD สำหรับ Java
  คู่มือแบบขั้นตอนนี้ยังแสดงวิธีการหมุนเลเยอร์ PSD โดยไม่ต้องใช้ Photoshop
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: หมุนภาพ 270 องศา
og_description: เรียนรู้วิธีพลิกภาพและแปลง PSD เป็น JPEG ด้วย Aspose.PSD สำหรับ Java
  คู่มือแบบขั้นตอนนี้ยังแสดงวิธีการหมุนเลเยอร์ PSD โดยไม่ต้องใช้ Photoshop
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: วิธีพลิกภาพและแปลง PSD เป็น JPEG ด้วย Aspose.PSD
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
title: วิธีพลิกภาพและแปลง PSD เป็น JPEG ด้วย Aspose.PSD
url: /th/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีพลิกภาพและแปลง PSD เป็น JPEG ด้วย Aspose.PSD

## คำนำ

ใน **บทเรียนการประมวลผลภาพด้วย Java** นี้ คุณจะได้เรียนรู้วิธี **พลิกภาพ** พร้อมกับแปลงไฟล์ PSD เป็น JPEG และหมุนแคนวาส 270 องศา ไม่ว่าคุณจะสร้าง pipeline การประมวลผลแบบแบตช์, ตัวแก้ไขบนเว็บ, หรือยูทิลิตี้เดสก์ท็อป, ไลบรารีนี้ช่วยให้คุณจัดการเลเยอร์ PSD ได้โดยไม่ต้องใช้ Photoshop คุณยังจะได้เห็นวิธี **หมุนเลเยอร์ PSD** และทำการ **flip image Java** ในคำสั่งเดียว

## คำตอบสั้น
- **ไลบรารีใดรับหน้าที่การหมุน?** Aspose.PSD for Java  
- **มุมการหมุนที่ใช้ในตัวอย่างคืออะไร?** 270 องศา  
- **ฉันสามารถพลิกภาพได้หรือไม่?** ได้ – ใช้ตัวเลือก `RotateFlipType` เช่น `Rotate90FlipX`  
- **ฉันบันทึกผลลัพธ์อย่างไร?** ในตัวอย่างบันทึกเป็น JPEG ด้วย `JpegOptions`  
- **ต้องมีลิขสิทธิ์สำหรับการใช้งานในผลิตภัณฑ์หรือไม่?** ต้องมีลิขสิทธิ์ Aspose.PSD ที่ถูกต้องสำหรับการใช้งานเชิงพาณิชย์  
- **ทดลองใช้ฟรี:** [free trial](https://releases.aspose.com/)  

## “rotate image 270 degrees” คืออะไร?

การหมุนภาพ 270 องศาหมายถึงการหมุนภาพสามในสี่ของวงกลมเต็มตามเข็มนาฬิกา (หรือ 90 องศาตรงข้ามเข็มนาฬิกา) การจัดแนวนี้มักใช้เพื่อคืนสภาพการจัดวางแนวตั้งเดิมหลังจากการแปลงก่อนหน้า และมักใช้เมื่อภาพถูกถ่ายในโหมดแนวนอนแต่ต้องแสดงในแนวตั้ง ผลลัพธ์คือภาพที่มีการจัดแนวที่ถูกต้องโดยไม่สูญเสียคุณภาพ

## ทำไมต้องใช้ Aspose.PSD สำหรับงานนี้?

Aspose.PSD รองรับ **รูปแบบไฟล์เข้าและออกกว่า 50 รูปแบบ**—รวมถึง PSD, JPEG, PNG, BMP, GIF, และ TIFF—และสามารถประมวลผลไฟล์ขนาดถึง **2 GB** โดยไม่ต้องโหลดเอกสารทั้งหมดเข้าสู่หน่วยความจำ API ทำงานบน Java runtime ใดก็ได้ (JDK 8+) ไม่ต้องติดตั้ง Photoshop และให้คำสั่ง `rotateFlip` เพียงครั้งเดียวที่จัดการการหมุนและการพลิกพร้อมกัน

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำงาน ให้ตรวจสอบว่าคุณมี:

- ไลบรารี **Aspose.PSD for Java** ติดตั้งแล้ว คุณสามารถดาวน์โหลดและดู **เอกสารอ้างอิง API เต็มรูปแบบ** ได้ที่ [full API reference](https://reference.aspose.com/psd/java/)  
- สภาพแวดล้อมการพัฒนา Java (JDK 8 หรือสูงกว่า)  
- ไฟล์ PSD ตัวอย่างที่ต้องการหมุน ให้อัปเดตตัวแปร `sourceFile` ในโค้ดให้ชี้ไปยังพาธที่ถูกต้องของไฟล์ของคุณ  

## นำเข้าแพ็กเกจ

คลาส `Image`, `RotateFlipType`, และ `JpegOptions` จำเป็นสำหรับการโหลด, แปลง, และบันทึกไฟล์  

`Image` คือคลาสหลักที่แทนเอกสาร PSD ในหน่วยความจำ  
`RotateFlipType` ระบุการหมุนและการพลิกที่รองรับ  
`JjpegOptions` กำหนดค่าการส่งออก JPEG เช่น คุณภาพ  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## วิธีแปลง PSD เป็น JPEG หลังจากหมุน?

โหลด PSD ต้นฉบับ, ใช้การหมุน 270 องศา, แล้วบันทึกเป็น JPEG ทันที กระบวนการสามขั้นตอนนี้ใช้เวลาน้อยกว่าสักวินาทีสำหรับภาพ 10 MP ปกติบน CPU สมัยใหม่ ทำให้เหมาะกับงานแบตช์ที่ต้องการความเร็วสูง โดยประมวลผลเฉพาะข้อมูลภาพที่จำเป็น ทำให้การใช้หน่วยความจำต่ำและ JPEG ที่ได้ยังคงคุณภาพภาพไว้พร้อมลดขนาดไฟล์

### ขั้นตอน 1: โหลดไฟล์ PSD

`Image` เป็นคลาสหลักของ Aspose.PSD ที่แทนเอกสาร PSD หนึ่งไฟล์ในหน่วยความจำ การสร้างอินสแตนซ์จะอ่านเฉพาะข้อมูลส่วนหัวเท่านั้น ทำให้การใช้หน่วยความจำต่ำ

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### ขั้นตอน 2: หมุนภาพ 270 องศา

`rotateFlip` ทำการหมุนตามที่ระบุและอาจพลิกภาพเพิ่มเติม `RotateFlipType.Rotate270FlipNone` หมุนแคนวาส 270 องศาตามเข็มนาฬิกาโดยไม่เปลี่ยนการจัดแนวของภาพ

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **เคล็ดลับ:** หากต้องการพลิกภาพแนวนอนหรือแนวตั้งเพิ่มเติม ให้เลือก `RotateFlipType` อื่น เช่น `Rotate90FlipX` หรือ `Rotate180FlipY`

### ขั้นตอน 3: แปลง PSD เป็น JPEG และบันทึก

`JpegOptions` กำหนดพารามิเตอร์เฉพาะของ JPEG เช่น คุณภาพ การเรียกเมธอด `save` จะเขียนภาพที่แปลงแล้วลงดิสก์ในรูปแบบที่ต้องการ

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

ไฟล์ `RotatedImage_out.jpg` ตอนนี้มีเนื้อหา PSD ดั้งเดิมที่หมุน 270 องศาและบันทึกเป็น JPEG แล้ว

## ทำไมเรื่องนี้ถึงสำคัญสำหรับนักพัฒนา

การสามารถ **พลิกภาพ** และ **หมุนเลเยอร์ PSD** ผ่านโค้ดช่วยลดความจำเป็นในการใช้ซอฟต์แวร์เดสก์ท็อปที่มีค่าใช้จ่ายสูงและทำให้สร้าง pipeline อัตโนมัติได้อย่างเต็มรูปแบบ Aspose.PSD ประมวลผลเอกสารหลายร้อยหน้าในเวลาไม่ถึง 2 วินาทีบนเซิร์ฟเวอร์ทั่วไป และการออกแบบที่ใช้หน่วยความจำน้อยทำให้คุณรันการแปลงหลายพันครั้งพร้อมกันโดยไม่ทำให้ GC ทำงานหนัก

## ปัญหาที่พบบ่อยและวิธีแก้

| Issue | Solution |
|-------|----------|
| **Image appears upside‑down** | ตรวจสอบว่าคุณใช้ `Rotate270FlipNone` หากต้องการหมุน 90 องศาตามเข็มนาฬิกาให้ใช้ `Rotate90FlipNone` |
| **Output file is corrupted** | ตรวจสอบว่ามีโฟลเดอร์ปลายทางและคุณมีสิทธิ์เขียนไฟล์ |
| **License exception** | ติดตั้งลิขสิทธิ์ Aspose.PSD ชั่วคราวหรือถาวรก่อนโหลดภาพในสภาพการผลิต |

## คำถามที่พบบ่อย

**Q: Aspose.PSD รองรับรูปแบบภาพต่าง ๆ หรือไม่?**  
A: รองรับ PSD, JPEG, PNG, BMP, GIF, TIFF และรูปแบบ raster อื่น ๆ อีกหลายประเภท

**Q: สามารถกำหนดการหมุนแบบกำหนดเองได้หรือไม่?**  
A: ได้! แม้ `RotateFlipType` จะมีมุมที่กำหนดไว้ล่วงหน้า คุณสามารถเรียกหลายครั้งหรือใช้เมทริกซ์การแปลงเพื่อกำหนดมุมใดก็ได้

**Q: จะเปลี่ยน PSD ที่หมุนแล้วเป็นรูปแบบอื่น เช่น PNG ได้อย่างไร?**  
A: แทนที่ `JpegOptions` ด้วย `PngOptions` (หรือคลาสตัวเลือกที่เหมาะสม) ในเมธอด `save`

**Q: จะหาแหล่งสนับสนุนหรือความช่วยเหลือเพิ่มเติมได้จากที่ไหน?**  
A: เยี่ยมชม [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34) เพื่อรับความช่วยเหลือจากชุมชน คุณยังสามารถค้นหาการสนทนาเพิ่มเติมในฟอรั่มเดียวกัน

**Q: มีการทดลองใช้ฟรีหรือไม่?**  
A: มี คุณสามารถทดลองใช้ Aspose.PSD ผ่าน [free trial](https://releases.aspose.com/)

**Q: จะขอรับลิขสิทธิ์ชั่วคราวได้อย่างไร?**  
A: หากต้องการลิขสิทธิ์ชั่วคราว สามารถขอได้จากหน้า **temporary license** ที่นี่: [temporary license](https://purchase.aspose.com/temporary-license/)

---

**Last Updated:** 2026-12-06  
**Tested With:** Aspose.PSD for Java 24.12  
**Author:** Aspose  

## บทเรียนที่เกี่ยวข้อง

- [Convert PSD to Raster Image Formats with Aspose.PSD for Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Convert PSD to PNG and Rotate Layers in PSD Files using Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [How to Rotate Image in Java with Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}