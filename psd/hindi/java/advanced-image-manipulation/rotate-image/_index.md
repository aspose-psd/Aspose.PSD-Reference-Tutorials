---
date: 2026-12-06
description: Aspose.PSD for Java का उपयोग करके इमेज को फ़्लिप करने और PSD को JPEG
  में कनवर्ट करने का तरीका जानें। यह चरण‑दर‑चरण गाइड यह भी दिखाता है कि Photoshop
  के बिना PSD लेयर्स को कैसे रोटेट किया जाए।
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: इमेज को 270 डिग्री घुमाएँ
og_description: Aspose.PSD for Java का उपयोग करके इमेज को फ़्लिप करने और PSD को JPEG
  में कनवर्ट करने का तरीका जानें। यह चरण‑दर‑चरण गाइड यह भी दिखाता है कि Photoshop
  के बिना PSD लेयर्स को कैसे रोटेट किया जाए।
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Aspose.PSD का उपयोग करके इमेज को फ़्लिप करने और PSD को JPEG में कनवर्ट करने
  का तरीका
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
title: Aspose.PSD का उपयोग करके इमेज को फ़्लिप करने और PSD को JPEG में कनवर्ट करने
  का तरीका
url: /hi/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# कैसे इमेज को फ्लिप करें और Aspose.PSD का उपयोग करके PSD को JPEG में बदलें

## परिचय

इस **Java image‑processing tutorial** में, आप सीखेंगे कि कैसे **इमेज को फ्लिप** किया जाए जबकि PSD फ़ाइल को JPEG में बदलते हुए और कैनवास को 270 डिग्री घुमाते हुए। चाहे आप बैच‑प्रोसेसिंग पाइपलाइन, वेब‑आधारित एडिटर, या डेस्कटॉप यूटिलिटी बना रहे हों, यह लाइब्रेरी आपको Photoshop के बिना PSD लेयर्स को मैनीपुलेट करने देती है। आप यह भी देखेंगे कि कैसे **PSD लेयर्स को घुमाया** जाए और एक ही कॉल में **flip image Java** ऑपरेशन किया जाए।

## त्वरित उत्तर

- **रोटेशन को संभालने वाली लाइब्रेरी कौन सी है?** Aspose.PSD for Java  
- **उदाहरण में कौन सा रोटेशन एंगल उपयोग किया गया है?** 270 degrees  
- **क्या मैं इमेज को भी फ्लिप कर सकता हूँ?** हाँ – use `RotateFlipType` options like `Rotate90FlipX`  
- **परिणाम को कैसे सहेजें?** In the example we save as JPEG using `JpegOptions`  
- **क्या उत्पादन के लिए लाइसेंस की आवश्यकता है?** A valid Aspose.PSD license is required for commercial use  
- **फ़्री ट्रायल:** [फ़्री ट्रायल](https://releases.aspose.com/)  

## “rotate image 270 degrees” क्या है?

एक इमेज को 270 डिग्री घुमाना मतलब है चित्र को पूरी सर्कल का तीन‑चौथाई भाग घड़ी की दिशा में (या 90 डिग्री विपरीत दिशा में) घुमाना। यह अभिविन्यास अक्सर पहले किए गए ट्रांसफ़ॉर्मेशन के बाद मूल पोर्ट्रेट लेआउट को पुनर्स्थापित करता है, और यह आमतौर पर तब उपयोग किया जाता है जब इमेज लैंडस्केप मोड में कैप्चर की गई हों लेकिन पोर्ट्रेट में दिखाने की आवश्यकता हो। परिणाम एक सही अभिविन्यस्त दृश्य होता है बिना गुणवत्ता की हानि के।

## इस कार्य के लिए Aspose.PSD क्यों उपयोग करें?

Aspose.PSD **50+ इनपुट और आउटपुट फ़ॉर्मैट**—जैसे PSD, JPEG, PNG, BMP, GIF, और TIFF—को सपोर्ट करता है और **2 GB** तक की फ़ाइलों को पूरी डॉक्यूमेंट को मेमोरी में लोड किए बिना प्रोसेस कर सकता है। API किसी भी Java runtime (JDK 8+) पर काम करता है, किसी भी नेटीव Photoshop इंस्टॉलेशन की आवश्यकता नहीं होती, और एक ही `rotateFlip` कॉल प्रदान करता है जो रोटेशन और फ्लिप दोनों को एक कदम में संभालता है।

## आवश्यकताएँ

- **Aspose.PSD for Java** लाइब्रेरी स्थापित हो। आप इसे डाउनलोड कर सकते हैं और **पूर्ण API रेफ़रेंस** देख सकते हैं [पूर्ण API रेफ़रेंस](https://reference.aspose.com/psd/java/).  
- एक Java विकास वातावरण (JDK 8 या उससे ऊपर)।  
- एक सैंपल PSD फ़ाइल जिसे आप घुमाना चाहते हैं। कोड में `sourceFile` वेरिएबल को अपनी फ़ाइल के सही पाथ से अपडेट करें।  

## पैकेज इम्पोर्ट करें

`Image`, `RotateFlipType`, और `JpegOptions` क्लासेज़ फ़ाइल को लोड, ट्रांसफ़ॉर्म और सेव करने के लिए आवश्यक हैं।  

`Image` वह कोर क्लास है जो मेमोरी में PSD डॉक्यूमेंट को दर्शाता है।  
`RotateFlipType` समर्थित रोटेशन और फ्लिप ऑपरेशन्स को एनीमरेट करता है।  
`JpegOptions` JPEG आउटपुट सेटिंग्स जैसे क्वालिटी को कॉन्फ़िगर करता है।  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## रोटेशन के बाद PSD को JPEG में कैसे बदलें?

स्रोत PSD को लोड करें, 270‑डिग्री रोटेशन लागू करें, और तुरंत इसे JPEG के रूप में सेव करें। यह तीन‑स्टेप प्रक्रिया आधुनिक CPU पर सामान्य 10‑MP इमेज के लिए एक सेकंड से कम समय में चलती है, जिससे यह हाई‑थ्रूपुट बैच जॉब्स के लिए आदर्श बनती है। केवल आवश्यक इमेज डेटा को प्रोसेस करके, मेमोरी उपयोग कम रहता है, और परिणामी JPEG विज़ुअल फ़िडेलिटी को बनाए रखता है जबकि फ़ाइल साइज घटाता है।

### चरण 1: PSD फ़ाइल लोड करें

`Image` Aspose.PSD की कोर क्लास है जो मेमोरी में एकल PSD डॉक्यूमेंट को दर्शाता है। इसे इंस्टैंशिएट करने से केवल हेडर जानकारी पढ़ी जाती है, जिससे मेमोरी उपयोग कम रहता है।

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### चरण 2: इमेज को 270 डिग्री घुमाएँ

`rotateFlip` इमेज पर निर्दिष्ट रोटेशन और वैकल्पिक फ्लिप करता है। `RotateFlipType.Rotate270FlipNone` कैनवास को 270 डिग्री घड़ी की दिशा में घुमाता है जबकि इमेज की अभिविन्यास अपरिवर्तित रहती है।

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **प्रो टिप:** यदि आपको इमेज को क्षैतिज या लंबवत रूप से भी फ्लिप करने की आवश्यकता है, तो `RotateFlipType` को बदलें जैसे `Rotate90FlipX` या `Rotate180FlipY`।

### चरण 3: PSD को JPEG में बदलें और सेव करें

`JpegOptions` JPEG‑विशिष्ट पैरामीटर जैसे कम्प्रेशन क्वालिटी को परिभाषित करता है। `save` मेथड ट्रांसफ़ॉर्म्ड इमेज को इच्छित फ़ॉर्मेट में डिस्क पर लिखता है।

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

फ़ाइल `RotatedImage_out.jpg` अब मूल PSD कंटेंट को 270 डिग्री घुमाकर और JPEG के रूप में सेव किया हुआ रखती है।

## डेवलपर्स के लिए यह क्यों महत्वपूर्ण है

प्रोग्रामेटिक रूप से **इमेज को फ्लिप** और **PSD लेयर्स को रोटेट** करने में सक्षम होना महंगे डेस्कटॉप सॉफ़्टवेयर लाइसेंस की आवश्यकता को समाप्त करता है और पूरी तरह से ऑटोमेटेड पाइपलाइन्स को सक्षम बनाता है। Aspose.PSD सामान्य सर्वर पर 2 सेकंड से कम समय में सैकड़ों‑पृष्ठ दस्तावेज़ प्रोसेस करता है, और इसकी मेमोरी‑कुशल डिजाइन का मतलब है कि आप थाउज़ेंड्स कन्वर्ज़न को समानांतर में चला सकते हैं बिना GC प्रेशर के।

## सामान्य समस्याएँ और समाधान

| समस्या | समाधान |
|-------|----------|
| **इमेज उल्टा दिख रही है** | सुनिश्चित करें कि आपने `Rotate270FlipNone` उपयोग किया है। 90‑डिग्री घड़ी की दिशा में रोटेशन के लिए `Rotate90FlipNone` उपयोग करें। |
| **आउटपुट फ़ाइल भ्रष्ट है** | सुनिश्चित करें कि लक्ष्य फ़ोल्डर मौजूद है और आपके पास लिखने की अनुमति है। |
| **लाइसेंस अपवाद** | प्रोडक्शन में इमेज लोड करने से पहले एक अस्थायी या स्थायी Aspose.PSD लाइसेंस इंस्टॉल करें। |

## अक्सर पूछे जाने वाले प्रश्न

**प्र: क्या Aspose.PSD विभिन्न इमेज फ़ॉर्मैट्स के साथ संगत है?**  
हाँ, Aspose.PSD PSD, JPEG, PNG, BMP, GIF, TIFF, और कई अन्य रास्टर फ़ॉर्मैट्स को सपोर्ट करता है।

**प्र: क्या मैं कस्टम रोटेशन लागू कर सकता हूँ, न कि केवल प्री‑डिफाइंड फ्लिप्स?**  
बिल्कुल! जबकि `RotateFlipType` सामान्य एंगल्स प्रदान करता है, आप कई कॉल्स को चेन कर सकते हैं या मनमाने एंगल्स के लिए ट्रांसफ़ॉर्मेशन मैट्रिक्स का उपयोग कर सकते हैं।

**प्र: रोटेटेड PSD को किसी अन्य फ़ॉर्मेट, जैसे PNG, में कैसे बदलूँ?**  
`save` मेथड में `JpegOptions` को `PngOptions` (या उपयुक्त विकल्प क्लास) से बदलें।

**प्र: अतिरिक्त समर्थन या सहायता कहाँ मिल सकती है?**  
कम्युनिटी मदद के लिए, देखें [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34)। आप अधिक उदाहरणों के लिए Aspose.PSD फ़ोरम पर चर्चा भी देख सकते हैं।

**प्र: क्या कोई फ़्री ट्रायल उपलब्ध है?**  
हाँ, आप एक [फ़्री ट्रायल](https://releases.aspose.com/) के साथ Aspose.PSD का अन्वेषण कर सकते हैं।

**प्र: अस्थायी लाइसेंस कैसे प्राप्त करें?**  
यदि आपको अस्थायी लाइसेंस चाहिए, तो आप **temporary license** पेज से एक प्राप्त कर सकते हैं: [temporary license](https://purchase.aspose.com/temporary-license/).

---

**Last Updated:** 2026-12-06  
**Tested With:** Aspose.PSD for Java 24.12  
**Author:** Aspose  

## संबंधित ट्यूटोरियल

- [Aspose.PSD for Java के साथ PSD को रास्टर इमेज फ़ॉर्मैट्स में बदलें](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Java का उपयोग करके PSD को PNG में बदलें और PSD फ़ाइलों में लेयर्स को घुमाएँ](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Aspose.PSD के साथ Java में इमेज को कैसे घुमाएँ](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}