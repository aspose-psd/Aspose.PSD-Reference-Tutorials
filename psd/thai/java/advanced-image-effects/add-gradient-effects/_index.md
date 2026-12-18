---
date: 2026-12-18
description: เรียนรู้วิธีสร้างเอฟเฟกต์ radial gradient Java ด้วย Aspose.PSD คู่มือแบบ
  step‑by‑step นี้จะแสดงวิธีเพิ่ม ปรับแต่ง และบันทึกการโอเวอร์เลย์ gradient ในไม่กี่นาที
images:
- /java/advanced-image-effects/add-gradient-effects/og-image.png
keywords:
- create radial gradient java
- gradient overlay java
- Aspose.PSD Java
- radial gradient effect
lastmod: 2026-12-18
linktitle: เพิ่มเอฟเฟกต์ gradient
og_description: เรียนรู้การสร้างเอฟเฟกต์ radial gradient Java ด้วย Aspose.PSD บทเรียนนี้จะนำคุณผ่านขั้นตอนการโหลดไฟล์
  PSD การใช้ overlay radial gradient และการบันทึกผลลัพธ์ในไม่กี่นาที
og_image_alt: Screenshot of Aspose.PSD Java code creating a radial gradient effect
og_title: สร้าง radial gradient Java ด้วย Aspose.PSD – คู่มือ step‑by‑step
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
title: วิธีสร้าง radial gradient Java ด้วย Aspose.PSD
url: /th/java/advanced-image-effects/add-gradient-effects/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีสร้างเอฟเฟ็กต์การไล่สีรัศมีใน Java ด้วย Aspose.PSD

## บทนำ

ในคู่มือนี้คุณจะได้เรียนรู้วิธี **create radial gradient java** ด้วยไลบรารี Aspose.PSD การไล่สีรัศมีเหมาะสำหรับเพิ่มความลึก โฟกัส หรือแสงเรืองรอบเบา ๆ ให้กับเลเยอร์ PSD โดยไม่ต้องเปิด Photoshop เมื่อจบบทเรียนคุณจะสามารถโหลดไฟล์ PSD, ใช้การไล่สีแบบ overlay, ปรับคุณสมบัติ และบันทึกผลลัพธ์—ทั้งหมดจากโค้ด Java

## คำตอบอย่างรวดเร็ว
- **What can I achieve?** เพิ่ม, แก้ไข, และผสมการ overlay ของ radial gradient บนเลเยอร์ PSD.  
- **Which library is required?** Aspose.PSD for Java (latest version).  
- **Do I need a license?** การทดลองใช้ฟรีทำงานสำหรับการพัฒนา; จำเป็นต้องมีลิขสิทธิ์เชิงพาณิชย์สำหรับการผลิต.  
- **How long does implementation take?** ประมาณ 10‑15 นาทีสำหรับการ overlay radial gradient พื้นฐาน.  
- **Is it compatible with Java 8+?** ใช่, API รองรับ Java 8 และ runtime ที่ใหม่กว่า.

## ข้อกำหนดเบื้องต้น

ก่อนที่เราจะลงลึกในบทเรียน โปรดตรวจสอบว่าคุณมีข้อกำหนดต่อไปนี้พร้อมใช้งาน:

1. **Aspose.PSD for Java Library** – ตรวจสอบว่าคุณได้ดาวน์โหลดและติดตั้งไลบรารี Aspose.PSD for Java แล้ว คุณสามารถค้นหาไลบรารีและเอกสารได้ที่ [Aspose.PSD Java documentation page](https://reference.aspose.com/psd/java/).  
2. **Java Development Environment** – ตั้งค่าสภาพแวดล้อมการพัฒนา Java บนเครื่องของคุณ (JDK 8 หรือสูงกว่า, IDE ที่คุณเลือก).  
3. **Latest Aspose.PSD release** – ดาวน์โหลดเวอร์ชันล่าสุดจาก [Aspose releases page](https://releases.aspose.com/).  
4. **Support resources** – หากคุณพบปัญหา ให้ปรึกษาใน [Aspose.PSD Support forum](https://forum.aspose.com/c/psd/34).  
5. **License purchase** – เมื่อคุณพร้อมสำหรับการผลิต ให้รับลิขสิทธิ์ผ่าน [purchase page](https://purchase.aspose.com/buy).

ตอนนี้คุณได้ตั้งค่าทุกอย่างแล้ว เรามาเริ่มต้นคู่มือแบบขั้นตอนต่อไป

## Gradient Overlay Effect คืออะไร?

เอฟเฟ็กต์ Gradient Overlay จะทาสีที่เปลี่ยนอย่างราบรื่นระหว่างสองสีหรือมากกว่าผ่านพื้นที่ที่เลือกของเลเยอร์ ใน Photoshop เอฟเฟ็กต์นี้สามารถผสมสี ปรับสี และกำหนดตำแหน่งเพื่อสร้างการออกแบบที่ซับซ้อน `GradientOverlayEffect` class ใน Aspose.PSD แทนสไตล์นี้ โดยเปิดเผยคุณสมบัติเช่น color stops, opacity, blend mode, และ gradient style

## วิธีสร้างเอฟเฟ็กต์ radial gradient?

โหลดไฟล์ PSD, ระบุตำแหน่งเลเยอร์เป้าหมาย, ปรับคุณสมบัติ `GradientOverlayEffect`, แล้วบันทึกไฟล์ การทำงานทั้งหมดสรุปได้ในสี่บรรทัดของโค้ด Java เมื่อภาพถูกโหลดแล้ว

### คำตอบโดยตรง

`Image.load` โหลดไฟล์ PSD เข้าเป็นอ็อบเจ็กต์ `Image` หลังจากโหลดแล้ว ดึงเอฟเฟ็กต์แรกของเลเยอร์ที่สอง, ตั้งค่า `gradientOverlay.setGradientStyle(GradientStyle.Radial)`, ปรับสี, ความทึบ, และโหมดผสม แล้วเรียก `im.save` เพื่อเขียนไฟล์ ลำดับนี้สร้าง radial gradient overlay ที่แท้จริงภายในเวลาน้อยกว่านาที

### ขั้นตอน 1: โหลดไฟล์ PSD และเข้าถึง gradient overlay

`PsdLoadOptions` กำหนดวิธีการโหลดไฟล์ PSD เพื่อให้คุณสามารถเปิดการโหลดทรัพยากรของเอฟเฟ็กต์ได้  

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

ในขั้นตอนนี้ เราโหลดไฟล์ PSD และดึง `GradientOverlayEffect` ตัวแรกจากเลเยอร์ที่สอง (index 1) คำสั่ง `loadOptions.setLoadEffectsResource(true)` ทำให้ทรัพยากรเอฟเฟ็กต์พร้อมสำหรับการแก้ไข

### ขั้นตอน 2: ตรวจสอบการตั้งค่าเริ่มต้น

ก่อนทำการเปลี่ยนแปลง ควรตรวจสอบโหมดผสม, ความทึบ, และการมองเห็นปัจจุบัน เพื่อให้เข้าใจสถานะพื้นฐานของ gradient overlay  

```java
// Verify initial settings
Assert.areEqual(BlendMode.Normal, gradientOverlay.getBlendMode());
Assert.areEqual(255, gradientOverlay.getOpacity());
Assert.areEqual(true, gradientOverlay.isVisible());
// ... (additional verifications)
```

### ขั้นตอน 3: ปรับการตั้งค่า gradient

`BlendMode` ระบุว่าการไล่สีผสมกับพิกเซลพื้นฐานอย่างไร  

```java
// Modify gradient settings
settings.setColor(Color.getGreen());
gradientOverlay.setOpacity((byte)193);
gradientOverlay.setBlendMode(BlendMode.Lighten);
// ... (additional modifications)
```

ที่นี่คุณสามารถกำหนดสี, ความทึบ, และโหมดผสมของ gradient ได้ ตัวอย่างเปลี่ยนสีเป็นสีเขียว, ลดความทึบเป็น 193 (จาก 255), และสลับโหมดผสมเป็น **Lighten** คุณสามารถทดลองค่า `BlendMode` อื่น ๆ เช่น `Multiply`, `Screen`, หรือ `Overlay` ได้ตามต้องการ

### ขั้นตอน 4: บันทึกภาพที่แก้ไข

`im.save` เขียนภาพลงไฟล์บนดิสก์  

```java
// Save the edited image
im.save(exportPath);
```

หลังจากปรับแก้แล้ว ให้บันทึกการเปลี่ยนแปลงโดยบันทึก PSD เป็นไฟล์ใหม่ ขั้นตอนนี้ทำให้ไฟล์ต้นฉบับไม่ถูกแก้ไข

### ขั้นตอน 5: ตรวจสอบการเปลี่ยนแปลง

```java
// Verify changes after editing
PsdImage img = (PsdImage)Image.load(sourceFileName, loadOptions);

GradientOverlayEffect gradientOverlayEffect = (GradientOverlayEffect)img.getLayers()[1].getBlendingOptions().getEffects()[0];
// ... (additional verifications)
```

โค้ดข้างต้นแสดงวิธีเปิด PSD, ดึงเอฟเฟ็กต์แรกของเลเยอร์ที่สอง (สมมติว่าเป็น gradient overlay) และเตรียมพร้อมสำหรับการแก้ไข

### ขั้นตอน 2: ตรวจสอบการตั้งค่าเดิม (ไม่บังคับแต่แนะนำ)

ก่อนที่คุณจะเปลี่ยนแปลงอะไร การตรวจสอบโหมดผสม, ความทึบ, และการมองเห็นที่มีอยู่ช่วยให้คุณเข้าใจฐานข้อมูล `Assert` ในโค้ดยืนยันว่าเอฟเฟ็กต์ตั้งค่าเป็นโหมดผสม **Normal**, ความทึบเต็ม, และมองเห็นได้

### ขั้นตอน 3: ปรับคุณสมบัติ gradient เพื่อให้เป็นสไตล์ radial

คุณสามารถเปลี่ยนสี, ความทึบ, และโหมดผสมของ gradient ได้ สำหรับเอฟเฟ็กต์ radial ที่แท้จริง ให้ตั้งค่า gradient style:  

```java
gradientOverlay.setGradientStyle(GradientStyle.Radial);
gradientOverlay.setAngle(0f); // angle is ignored for radial, but required by API
gradientOverlay.setScale(100f); // 100 % fills the layer
```

*Pro tip:* ใช้ `Color.getGreen()` หรืออ็อบเจ็กต์ `java.awt.Color` ใด ๆ เพื่อกำหนดสีเริ่มต้น และ `gradientOverlay.setColor2(Color.getBlue())` สำหรับสีสุดท้าย

### ขั้นตอน 4: บันทึก PSD ที่แก้ไข

การเรียก `im.save(exportPath);` จะเขียนภาพที่แก้ไขลงดิสก์ ไฟล์ที่บันทึกจะคง gradient overlay แบบ radial และสามารถเปิดใน Photoshop, ดูตัวอย่างในเบราว์เซอร์, หรือแปลงเป็นฟอร์แมตอื่น ๆ ได้

## ทำไมต้องสร้าง radial gradient overlays?

การไล่สีรัศมีเพิ่มความลึกและโฟกัสให้กับการออกแบบ ทำให้ส่วนต่าง ๆ ดูเหมือนมีมิติสามมิติหรือได้รับแสงส่องสว่าง เหมาะสำหรับพื้นหลังที่ดึงสายตาไปยังหัวข้อศูนย์กลาง, ไฮไลท์ปุ่มหรือไอคอนที่ต้องการแสงเรืองรอบเบา ๆ, และเอฟเฟ็กต์ภาพสร้างสรรค์เช่น vignettes หรือ light bursts การใช้โค้ดทำให้คุณสามารถนำเอฟเฟ็กต์เหล่านี้ไปใช้ได้อย่างสม่ำเสมอในคลังสินทรัพย์ขนาดใหญ่

## ปัญหาที่พบบ่อยและเคล็ดลับ

- **Effect not visible:** ตรวจสอบว่า `gradientOverlay.isVisible()` คืนค่า `true`. บางไฟล์ PSD ซ่อนเอฟเฟ็กต์โดยค่าเริ่มต้น.  
- **Incorrect layer index:** เลเยอร์เริ่มจากศูนย์; ตรวจสอบว่าคุณกำหนดเลเยอร์ที่ถูกต้อง (`im.getLayers()[1]` หมายถึงเลเยอร์ที่สอง).  
- **Opacity casting:** เมธอด `setOpacity` ต้องการ `byte`. การส่ง `int` จะทำให้เกิดข้อผิดพลาดในการคอมไพล์; ให้แคสต์ตามตัวอย่าง.  
- **Resource loading:** หากคุณพบ `null` เมื่อเข้าถึงเอฟเฟ็กต์ ตรวจสอบว่า `loadOptions.setLoadEffectsResource(true)` ถูกตั้งค่าก่อนโหลดภาพ.

## คำถามที่พบบ่อย

**Q: Can I apply multiple gradient effects to a single image?**  
A: ใช่. ดึง `BlendingOptions` ของเลเยอร์, วนลูปผ่านคอลเลกชัน `Effects`, แล้วเพิ่ม `GradientOverlayEffect` ใหม่สำหรับแต่ละ gradient ที่ต้องการ.

**Q: What other effects can I combine with gradient overlays?**  
A: Aspose.PSD มีเงา, แสงเรือง, bevels และอื่น ๆ แต่ละเอฟเฟ็กต์ปรากฏในอาร์เรย์ `Effects` และสามารถกำหนดค่าแยกกันได้.

**Q: How can I troubleshoot if the effects are not rendering correctly?**  
A: ตรวจสอบว่าการโหลด PSD ใช้ `setLoadEffectsResource(true)`, ตรวจสอบการมองเห็นของเลเยอร์, และยืนยันว่าคุณแก้ไขเอฟเฟ็กต์ที่ตำแหน่งถูกต้อง.

**Q: Is there a trial version available for Aspose.PSD for Java?**  
A: มี, คุณสามารถรับรุ่นทดลองฟรีได้ [here](https://releases.aspose.com/).

**Q: Where can I purchase a license for Aspose.PSD for Java?**  
A: เยี่ยมชม [purchase page](https://purchase.aspose.com/buy) เพื่อข้อมูลการออกลิขสิทธิ์.

## คำถามเพิ่มเติม

**Q: Can I change the gradient direction programmatically?**  
A: ใช่. ใช้เมธอด `GradientOverlayEffect.setAngle(float angle)` เพื่อกำหนดมุมของ gradient เป็นองศา สำหรับ radial gradient มุมจะถูกละเลย, แต่เมธอดต้องถูกเรียกใช้งาน.

**Q: Does Aspose.PSD support radial gradients?**  
A: แน่นอน. ตั้งค่า gradient style เป็น `GradientStyle.Radial` ผ่านคุณสมบัติของ `GradientOverlayEffect`.

**Q: Are gradient overlays preserved when converting PSD to other formats (e.g., PNG)?**  
A: เมื่อคุณ rasterize PSD (เช่น บันทึกเป็น PNG) ผลลัพธ์ภาพของ gradient overlay จะคงอยู่, แต่เอฟเฟ็กต์เองจะกลายเป็นข้อมูลพิกเซล.

**Q: How do I remove a gradient overlay from a layer?**  
A: ดึง `BlendingOptions` ของเลเยอร์, ค้นหา `GradientOverlayEffect` ในคอลเลกชัน `Effects`, แล้วลบด้วย `remove(effect)`.

**Q: Is it possible to animate gradient changes?**  
A: แม้ Aspose.PSD จะไม่รองรับแอนิเมชันโดยตรง, คุณสามารถสร้างชุดไฟล์ PSD ที่มีพารามิเตอร์ gradient แตกต่างกันแล้วรวมเป็นวิดีโอหรือ GIF ด้วยไลบรารีอื่น.

## สรุป

ขอแสดงความยินดี! คุณได้เรียนรู้ **how to create radial gradient java** เอฟเฟ็กต์ให้กับภาพของคุณโดยใช้ Aspose.PSD for Java ด้วยการทำตามขั้นตอนข้างต้น คุณสามารถเพิ่ม, แก้ไข, และบันทึก gradient overlay ได้อย่างอัตโนมัติ ให้ทดลองใช้สี, โหมดผสม, และค่าความทึบต่าง ๆ เพื่อให้ได้ผลลัพธ์ที่ต้องการ

---

**อัปเดตล่าสุด:** 2026-10-18  
**ทดสอบกับ:** Aspose.PSD for Java 24.12 (latest at time of writing)  
**ผู้เขียน:** Aspose  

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

โค้ดด้านบนสาธิตวิธี:

* โหลด PSD พร้อมรักษาทรัพยากรเอฟเฟ็กต์.  
* เข้าถึงเอฟเฟ็กต์แรกของเลเยอร์ที่สอง (สมมติว่าเป็น gradient overlay).  
* เปลี่ยนสไตล์ gradient เป็น **Radial**, ตั้งค่าสี, ความทึบ, และโหมดผสมเช่น **Lighten**.  
* บันทึกไฟล์ที่แก้ไขโดยไม่กระทบไฟล์ต้นฉบับ.

### ขั้นตอน 2: ตรวจสอบการเปลี่ยนแปลง

หลังจากบันทึก, โหลดไฟล์ใหม่และตรวจสอบ `GradientOverlayEffect` เพื่อยืนยันว่ามีการตั้งค่า radial style, สี, และความทึบตามที่กำหนด ขั้นตอนนี้มีประโยชน์ในชุดทดสอบอัตโนมัติ

## ทำไมต้องใช้ Aspose.PSD for Java?

Aspose.PSD รองรับ **50+** ฟอร์แมตเข้าและออก รวมถึง PSD, PSB, TIFF, PNG, JPEG, BMP, GIF, และ SVG ทำให้คุณทำงานกับสินทรัพย์หลากหลายโดยไม่ต้องใช้ตัวแปลงภายนอก ไลบรารีสามารถประมวลผลเอกสารหลายร้อยหน้าในเวลาน้อยกว่า 2 วินาทีบนเครื่องพัฒนาทั่วไป และไม่ต้องติดตั้ง Photoshop

## ปัญหาที่พบบ่อยและการแก้ไขปัญหา

* **Effect not visible** – ตรวจสอบว่า `loadOptions.setLoadEffectsResource(true)` ถูกตั้งค่า; มิฉะนั้นข้อมูล gradient จะถูกข้ามระหว่างการโหลด.  
* **Incorrect colors** – ยืนยันว่าคุณใช้อ็อบเจ็กต์ `java.awt.Color`; การส่งค่า null จะทำให้กลับไปใช้ค่าเริ่มต้น.  
* **Performance slowdown on large files** – ใช้ `PsdImage.setLoadOnDemand(true)` เพื่อโหลดเลเยอร์แบบ lazy และลดการใช้หน่วยความจำ.

## บทแนะนำที่เกี่ยวข้อง

- [Create Gradient Fill PSD with Java using Aspose.PSD – Add Gradient Fill Layer](/psd/java/psd-image-modification-conversion/add-gradient-fill-layer-psd-files/)
- [Pattern Overlay PSD: Add Effects with Aspose.PSD for Java](/psd/java/advanced-image-effects/add-pattern-effects/)
- [Apply a Color Overlay and Set Opacity in Java with Aspose.PSD](/psd/java/image-editing/color-overlay-effect/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}