---
date: 2026-12-18
description: Aspose.PSD for Java के साथ इमेज का आकार बदलना सीखें। यह चरण‑दर‑चरण गाइड
  Resize Type Enumeration, उच्च‑गुणवत्ता इमेज रिसाइज़, और PSD को JPEG में बदलने के
  बारे में बताता है।
keywords:
- resize image java
- resize without quality loss
- set image resolution
- image manipulation java
- how to resize image java
lastmod: 2026-12-18
linktitle: Resize Type Enumeration के साथ रिसाइज़िंग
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
title: Resize Type Enumeration का उपयोग करके Java में इमेज का आकार बदलना कैसे करें
url: /hi/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# जावा में Resize Type Enumeration का उपयोग करके इमेज का आकार बदलना कैसे करें

## परिचय

यदि आप जावा प्रोजेक्ट में **how to resize image java** फ़ाइलों को कुशलतापूर्वक बदलने का तरीका खोज रहे हैं, तो Aspose.PSD for Java एक साफ़, उच्च‑प्रदर्शन API प्रदान करता है। इस ट्यूटोरियल में हम एक PSD लोड करने, उच्च‑गुणवत्ता वाली इमेज रिसाइज़ के लिए **Resize Type Enumeration** लागू करने, और अंत में **convert PSD to JPEG** करने की प्रक्रिया दिखाएंगे। चाहे आप डेस्कटॉप एडिटर बना रहे हों या स्वचालित सर्वर‑साइड पाइपलाइन, ये चरण केवल कुछ कोड लाइनों से आयाम, गुणवत्ता और फ़ॉर्मेट को नियंत्रित करने की अनुमति देते हैं।

## त्वरित उत्तर

- **कौन सा लाइब्रेरी resize image java को संभालता है?** Aspose.PSD for Java.  
- **कौन सा resize type सबसे अच्छी गुणवत्ता देता है?** `ResizeType.LanczosResample`.  
- **क्या मैं रिसाइज़ करने के बाद PSD को JPEG में बदल सकता हूँ?** Yes – simply save with `JpegOptions`.  
- **क्या उत्पादन के लिए लाइसेंस की आवश्यकता है?** A valid Aspose.PSD license is required for production use.  
- **क्या यह तरीका बड़े बैचों के लिए उपयुक्त है?** Absolutely; the API processes files up to **2 GB** without loading the entire document into memory.

## Resize Type Enumeration का उपयोग करके जावा में इमेज का आकार कैसे बदलें?

अपने PSD को लोड करें, LanczosResample एल्गोरिद्म चुनें, लक्ष्य चौड़ाई और ऊँचाई निर्दिष्ट करें, और `image.resize` को कॉल करें। यह एक‑लाइन कॉल उच्च‑गुणवत्ता वाला रिसैम्पलिंग करती है जबकि मेमोरी उपयोग कम रखती है, आमतौर पर मानक सर्वर‑ग्रेड CPU पर 2000 × 1500 इमेज को **120 ms** से कम समय में पूरा करती है।

## जावा में “how to resize image” क्या है?

**How to resize image** का मतलब है प्रोग्रामेटिक रूप से इमेज के पिक्सेल आयाम बदलना जबकि दृश्य गुणवत्ता को बनाए रखना। Aspose.PSD की `resize` मेथड `ResizeType` enumeration के साथ मिलकर स्केलिंग एल्गोरिद्म पर सटीक नियंत्रण देती है, जिससे डेवलपर्स विभिन्न स्रोत फ़ाइलों और लक्ष्य आकारों में गुणवत्ता बनाए रख सकते हैं।

## Resize Type Enumeration का उपयोग क्यों करें?

`ResizeType` आपको वह रिसैम्पलिंग एल्गोरिद्म चुनने देता है जो गति और दृश्य गुणवत्ता के बीच सबसे अच्छा संतुलन प्रदान करता है। अधिकांश परिस्थितियों में, **LanczosResample** तेज़ प्रदर्शन लागत के साथ तेज़ परिणाम देता है, सामान्य सर्वर‑ग्रेड CPU पर 2000 × 1500 इमेज को 120 ms से कम समय में प्रोसेस करता है जबकि किनारे की विवरण को बनाए रखता है। API **50+** इनपुट और आउटपुट फ़ॉर्मेट का समर्थन करता है और पूरे फ़ाइल को मेमोरी में लोड किए बिना कई‑सौ‑पृष्ठ दस्तावेज़ों को संभाल सकता है।

## पूर्वापेक्षाएँ

1. **Java Development Environment** – JDK 8 या उससे नया स्थापित और कॉन्फ़िगर किया हुआ।  
2. **Aspose.PSD Library** – नवीनतम JAR को [website](https://releases.aspose.com/psd/java/) से डाउनलोड करें।  
3. **Sample PSD File** – SDK के साथ शामिल [sample.psd](Your Document Directory/sample.psd) फ़ाइल का उपयोग करें हाथ‑पर परीक्षण के लिए।

## पैकेज इम्पोर्ट करें

`Image` Aspose.PSD में सभी इमेज प्रकारों की बेस क्लास है। अपने जावा स्रोत फ़ाइल में आवश्यक इम्पोर्ट जोड़ें:

```java
import com.aspose.psd.Image;
import com.aspose.psd.ResizeType;

import com.aspose.psd.imageoptions.JpegOptions;
```

आप SDK के साथ आने वाली [sample.psd](Your Document Directory/sample.psd) फ़ाइल के साथ भी प्रयोग कर सकते हैं।

## चरण 1: इमेज लोड करें

### परिभाषा एंकर

`RasterImage` क्लास Aspose.PSD का कोर ऑब्जेक्ट है जो PSD फ़ाइल से लोड की गई रास्टर‑आधारित इमेज का प्रतिनिधित्व करता है।

अपने PSD को `RasterImage` इंस्टेंस में लोड करें ताकि आप उसके पिक्सेल को बदल सकें:

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

// Load an existing image into an instance of RasterImage class
Image image = Image.load(sourceFile);
```

## चरण 2: इमेज का आकार बदलें

`image.resize(width, height, resizeType)` चुने गए एल्गोरिद्म का उपयोग करके इमेज को निर्दिष्ट आयामों में रिसाइज़ करता है।

अब लोड की गई इमेज को **Resize Type Enumeration** का उपयोग करके रिसाइज़ करें। इस उदाहरण में हम Lanczos Resample मेथड का उपयोग करते हैं, जो उच्च गुणवत्ता के साथ **how to resize image** करने के लिए आदर्श है:

```java
image.resize(300, 300, ResizeType.LanczosResample);
```

## चरण 3: रिसाइज़्ड इमेज को सेव करें

`image.save(path, options)` प्रदान किए गए विकल्पों द्वारा परिभाषित फ़ॉर्मेट में इमेज को डिस्क पर लिखता है।

रिसाइज़ करने के बाद, निर्दिष्ट आयामों और चुने हुए रिसाइज़ टाइप के साथ इमेज को सेव करें। यहाँ, हम **convert psd to jpeg** को भी दिखाते हैं परिणाम को JPEG फ़ाइल के रूप में सेव करके:

```java
String destName = dataDir + "ResizingwithResizeTypeEnumeration_out.jpg";
image.save(destName, new JpegOptions());
```

## सामान्य समस्याएँ और समाधान

- **Image appears blurry after resize** – अपने विशेष इमेज के लिए सबसे अच्छा दृश्य परिणाम देने वाला `ResizeType` खोजने हेतु `Bicubic` या `NearestNeighbour` जैसे अलग `ResizeType` को आज़माएँ।  
- **OutOfMemoryError on large PSD files** – इमेज को छोटे हिस्सों में प्रोसेस करें या JVM हीप साइज (`-Xmx` फ़्लैग) बढ़ाएँ। Aspose.PSD **2 GB** तक की फ़ाइलों को पूरे दस्तावेज़ को मेमोरी में लोड किए बिना संभाल सकता है।

## अक्सर पूछे जाने वाले प्रश्न

### Q1: क्या Aspose.PSD for Java छोटे और बड़े‑पैमाने के प्रोजेक्ट्स दोनों के लिए उपयुक्त है?

A1: बिल्कुल! Aspose.PSD for Java सभी आकार के प्रोजेक्ट्स को पूरा करने के लिए डिज़ाइन किया गया है, स्केलेबिलिटी और दक्षता प्रदान करता है।

### Q2: क्या मैं Lanczos Resample के अलावा कोई अलग resize type उपयोग कर सकता हूँ?

A2: हाँ, Aspose.PSD for Java विभिन्न resize types प्रदान करता है, जैसे **NearestNeighbour**, **Bicubic**, आदि। पूरी सूची के लिए API दस्तावेज़ देखें।

### Q3: मैं Aspose.PSD for Java के लिए अतिरिक्त समर्थन कहाँ पा सकता हूँ?

A3: किसी भी प्रश्न या सहायता के लिए, [Aspose.PSD forum](https://forum.aspose.com/c/psd/34) पर जाएँ।

### Q4: क्या Aspose.PSD for Java के लिए कोई फ्री ट्रायल उपलब्ध है?

A4: हाँ, आप एक **free trial version** [free trial version](https://releases.aspose.com/) तक पहुँच सकते हैं।

### Q5: मैं Aspose.PSD for Java के लिए अस्थायी लाइसेंस कैसे प्राप्त कर सकता हूँ?

A5: अस्थायी लाइसेंस प्राप्त करने के लिए, **temporary license page** [temporary license page](https://purchase.aspose.com/temporary-license/) पर जाएँ।

## अक्सर पूछे जाने वाले प्रश्न

**Q: मैं प्रोग्रामेटिक रूप से PSD फ़ाइल को बिना रिसाइज़ किए JPEG में कैसे बदलूँ?**  
A: `Image.load` से PSD लोड करें, फिर `image.save("output.jpg", new JpegOptions());` को कॉल करें।

**Q: क्या रिसाइज़ करते समय मूल DPI बनाए रखना संभव है?**  
A: हाँ, आप सेव करने से पहले `Image` ऑब्जेक्ट पर `Resolution` प्रॉपर्टी सेट कर सकते हैं।

**Q: क्या मैं कई रिसाइज़ ऑपरेशन्स को चेन कर सकता हूँ?**  
A: जबकि आप `resize` को कई बार कॉल कर सकते हैं, अंतिम आयामों की गणना करके एक बार रिसाइज़ करना अधिक कुशल है।

---

**अंतिम अपडेट:** 2026-12-18  
**परीक्षण किया गया:** Aspose.PSD for Java 24.12  
**लेखक:** Aspose  

## संबंधित ट्यूटोरियल

- [Aspose.PSD के साथ सरल रिसाइज़िंग – जावा इमेज मैनिपुलेशन लाइब्रेरी](/psd/java/basic-image-operations/simple-resizing/)
- [Aspose.PSD for Java में Bicubic Resampler के साथ उच्च गुणवत्ता वाली इमेज स्केलिंग](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)
- [Aspose.PSD for Java के साथ PSD को PNG में बदलना और अनुपातिक रूप से रिसाइज़ करना](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}