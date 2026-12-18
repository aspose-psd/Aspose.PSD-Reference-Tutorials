---
date: 2026-12-18
description: Μάθετε πώς να αλλάζετε το μέγεθος εικόνας Java με το Aspose.PSD for Java.
  Αυτός ο οδηγός βήμα‑βήμα καλύπτει το Resize Type Enumeration, την αλλαγή μεγέθους
  εικόνας υψηλής ποιότητας και πώς να μετατρέψετε PSD σε JPEG.
keywords:
- resize image java
- resize without quality loss
- set image resolution
- image manipulation java
- how to resize image java
lastmod: 2026-12-18
linktitle: Αλλαγή μεγέθους με το Resize Type Enumeration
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
title: Πώς να αλλάξετε το μέγεθος εικόνας Java χρησιμοποιώντας το Resize Type Enumeration
url: /el/java/advanced-image-manipulation/resizing-with-resize-type-enumeration/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αλλάξετε το μέγεθος εικόνας Java χρησιμοποιώντας το Resize Type Enumeration

## Εισαγωγή

Αν ψάχνετε για **πώς να αλλάξετε το μέγεθος εικόνας java** αρχεία αποδοτικά σε ένα έργο Java, το Aspose.PSD for Java παρέχει ένα καθαρό, υψηλής απόδοσης API. Σε αυτό το tutorial θα περάσουμε από τη φόρτωση ενός PSD, την εφαρμογή του **Resize Type Enumeration** για υψηλής ποιότητας αλλαγή μεγέθους εικόνας, και τελικά **μετατροπή PSD σε JPEG**. Είτε δημιουργείτε έναν επεξεργαστή επιφάνειας εργασίας είτε μια αυτοματοποιημένη διαδρομή διακομιστή, αυτά τα βήματα σας επιτρέπουν να ελέγχετε τις διαστάσεις, την ποιότητα και τη μορφή με μόνο μερικές γραμμές κώδικα.

## Σύντομες απαντήσεις
- **Ποια βιβλιοθήκη διαχειρίζεται την αλλαγή μεγέθους εικόνας java;** Aspose.PSD for Java.  
- **Ποιος τύπος αλλαγής μεγέθους προσφέρει την καλύτερη ποιότητα;** `ResizeType.LanczosResample`.  
- **Μπορώ να μετατρέψω PSD σε JPEG μετά την αλλαγή μεγέθους;** Ναι – απλώς αποθηκεύστε με `JpegOptions`.  
- **Χρειάζομαι άδεια για παραγωγή;** Απαιτείται έγκυρη άδεια Aspose.PSD για χρήση σε παραγωγή.  
- **Είναι αυτή η προσέγγιση κατάλληλη για μεγάλες παρτίδες;** Απόλυτα· το API επεξεργάζεται αρχεία έως **2 GB** χωρίς να φορτώνει ολόκληρο το έγγραφο στη μνήμη.

## Πώς να αλλάξετε το μέγεθος εικόνας java χρησιμοποιώντας το Resize Type Enumeration;

Φορτώστε το PSD σας, επιλέξτε τον αλγόριθμο LanczosResample, καθορίστε το επιθυμητό πλάτος και ύψος, και καλέστε `image.resize`. Αυτή η κλήση μίας γραμμής εκτελεί επαναδειγματοληψία υψηλής ποιότητας διατηρώντας τη χρήση μνήμης χαμηλή, ολοκληρώνοντας συνήθως μια εικόνα 2000 × 1500 σε λιγότερο από **120 ms** σε τυπική CPU εξυπηρετητή.

## Τι είναι το “how to resize image” στη Java;

**How to resize image** αναφέρεται στην προγραμματιστική αλλαγή των διαστάσεων εικονοστοιχείων μιας εικόνας διατηρώντας την οπτική πιστότητα. Η μέθοδος `resize` του Aspose.PSD σε συνδυασμό με την καταμέτρηση `ResizeType` παρέχει ακριβή έλεγχο των αλγορίθμων κλιμάκωσης, επιτρέποντας στους προγραμματιστές να διατηρούν την ποιότητα σε ευρύ φάσμα αρχείων προέλευσης και μεγεθών προορισμού.

## Γιατί να χρησιμοποιήσετε το Resize Type Enumeration;

`ResizeType` σας επιτρέπει να επιλέξετε τον αλγόριθμο επαναδειγματοληψίας που εξισορροπεί καλύτερα την ταχύτητα και την οπτική ποιότητα. Για τις περισσότερες περιπτώσεις, **LanczosResample** προσφέρει καθαρά αποτελέσματα με μέτριο κόστος απόδοσης, επεξεργαζόμενη μια εικόνα 2000 × 1500 σε λιγότερο από 120 ms σε τυπική CPU εξυπηρετητή, διατηρώντας τις λεπτομέρειες των άκρων. Το API υποστηρίζει **50+** μορφές εισόδου και εξόδου και μπορεί να χειριστεί έγγραφα εκατοντάδων σελίδων χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη.

## Προαπαιτούμενα

1. **Περιβάλλον Ανάπτυξης Java** – Εγκατεστημένο και ρυθμισμένο JDK 8 ή νεότερο.  
2. **Βιβλιοθήκη Aspose.PSD** – Κατεβάστε το πιο πρόσφατο JAR από την [ιστοσελίδα](https://releases.aspose.com/psd/java/).  
3. **Δείγμα αρχείου PSD** – Χρησιμοποιήστε το αρχείο [sample.psd](Your Document Directory/sample.psd) που περιλαμβάνεται στο SDK για πρακτική δοκιμή.

## Εισαγωγή πακέτων

`Image` είναι η βασική κλάση για όλους τους τύπους εικόνας στο Aspose.PSD. Προσθέστε τις απαιτούμενες εισαγωγές στο αρχείο πηγαίου κώδικα Java σας:

```java
import com.aspose.psd.Image;
import com.aspose.psd.ResizeType;

import com.aspose.psd.imageoptions.JpegOptions;
```

Μπορείτε επίσης να πειραματιστείτε με το αρχείο [sample.psd](Your Document Directory/sample.psd) που συνοδεύει το SDK.

## Βήμα 1: Φόρτωση της εικόνας

### Anchor Ορισμού
Η κλάση `RasterImage` είναι το κύριο αντικείμενο του Aspose.PSD που αντιπροσωπεύει μια εικόνα raster που φορτώνεται από αρχείο PSD.

Φορτώστε το PSD σας σε μια παρουσία `RasterImage` ώστε να μπορείτε να χειριστείτε τα εικονοστοιχεία του:

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";

// Load an existing image into an instance of RasterImage class
Image image = Image.load(sourceFile);
```

## Βήμα 2: Αλλαγή μεγέθους εικόνας

`image.resize(width, height, resizeType)` αλλάζει το μέγεθος της εικόνας στις καθορισμένες διαστάσεις χρησιμοποιώντας τον επιλεγμένο αλγόριθμο.

Τώρα αλλάξτε το μέγεθος της φορτωμένης εικόνας χρησιμοποιώντας το **Resize Type Enumeration**. Σε αυτό το παράδειγμα χρησιμοποιούμε τη μέθοδο Lanczos Resample, η οποία είναι ιδανική όταν **πώς να αλλάξετε το μέγεθος εικόνας** με υψηλή ποιότητα:

```java
image.resize(300, 300, ResizeType.LanczosResample);
```

## Βήμα 3: Αποθήκευση της αλλαγής μεγέθους εικόνας

`image.save(path, options)` γράφει την εικόνα στο δίσκο στη μορφή που ορίζεται από τις παρεχόμενες επιλογές.

Μετά την αλλαγή μεγέθους, αποθηκεύστε την εικόνα με τις καθορισμένες διαστάσεις και τον επιλεγμένο τύπο αλλαγής μεγέθους. Εδώ, επίσης, δείχνουμε **μετατροπή psd σε jpeg** αποθηκεύοντας το αποτέλεσμα ως αρχείο JPEG:

```java
String destName = dataDir + "ResizingwithResizeTypeEnumeration_out.jpg";
image.save(destName, new JpegOptions());
```

## Συνηθισμένα προβλήματα και λύσεις

- **Η εικόνα φαίνεται θολή μετά την αλλαγή μεγέθους** – Δοκιμάστε διαφορετικό `ResizeType` όπως `Bicubic` ή `NearestNeighbour` για να δείτε ποιο προσφέρει το καλύτερο οπτικό αποτέλεσμα για τη συγκεκριμένη εικόνα σας.  
- **OutOfMemoryError σε μεγάλα αρχεία PSD** – Επεξεργαστείτε την εικόνα σε μικρότερα τμήματα ή αυξήστε το μέγεθος της μνήμης heap της JVM (`-Xmx` flag). Το Aspose.PSD μπορεί να διαχειριστεί αρχεία έως **2 GB** χωρίς να φορτώνει ολόκληρο το έγγραφο στη μνήμη.

## Συχνές ερωτήσεις

### Ε1: Είναι το Aspose.PSD for Java κατάλληλο για μικρά και μεγάλης κλίμακας έργα;
Α1: Απόλυτα! Το Aspose.PSD for Java έχει σχεδιαστεί για να εξυπηρετεί έργα όλων των μεγεθών, παρέχοντας κλιμακωσιμότητα και αποδοτικότητα.

### Ε2: Μπορώ να χρησιμοποιήσω διαφορετικό τύπο αλλαγής μεγέθους εκτός από Lanczos Resample;
Α2: Ναι, το Aspose.PSD for Java προσφέρει διάφορους τύπους αλλαγής μεγέθους, όπως **NearestNeighbour**, **Bicubic**, κ.ά. Ανατρέξτε στην τεκμηρίωση API για την πλήρη λίστα.

### Ε3: Πού μπορώ να βρω πρόσθετη υποστήριξη για το Aspose.PSD for Java;
Α3: Για οποιεσδήποτε ερωτήσεις ή βοήθεια, επισκεφθείτε το [Φόρουμ Aspose.PSD](https://forum.aspose.com/c/psd/34).

### Ε4: Υπάρχει δωρεάν δοκιμαστική έκδοση για το Aspose.PSD for Java;
Α4: Ναι, μπορείτε να αποκτήσετε μια **δωρεάν έκδοση δοκιμής** [δωρεάν έκδοση δοκιμής](https://releases.aspose.com/).

### Ε5: Πώς μπορώ να αποκτήσω προσωρινή άδεια για το Aspose.PSD for Java;
Α5: Για να αποκτήσετε προσωρινή άδεια, επισκεφθείτε τη **σελίδα προσωρινής άδειας** [σελίδα προσωρινής άδειας](https://purchase.aspose.com/temporary-license/).

## Συχνές ερωτήσεις

**Ε: Πώς μπορώ προγραμματιστικά να μετατρέψω ένα αρχείο PSD σε JPEG χωρίς αλλαγή μεγέθους;**  
Α: Φορτώστε το PSD με `Image.load`, έπειτα καλέστε `image.save("output.jpg", new JpegOptions());`.

**Ε: Είναι δυνατόν να διατηρηθεί το αρχικό DPI κατά την αλλαγή μεγέθους;**  
Α: Ναι, μπορείτε να ορίσετε την ιδιότητα `Resolution` στο αντικείμενο `Image` πριν από την αποθήκευση.

**Ε: Μπορώ να αλυσίσω πολλαπλές λειτουργίες αλλαγής μεγέθους;**  
Α: Αν και μπορείτε να καλέσετε `resize` πολλές φορές, είναι πιο αποδοτικό να υπολογίσετε τις τελικές διαστάσεις και να αλλάξετε το μέγεθος μία φορά.

---

**Τελευταία ενημέρωση:** 2026-12-18  
**Δοκιμή με:** Aspose.PSD for Java 24.12  
**Συγγραφέας:** Aspose  

## Σχετικά μαθήματα

- [Απλή αλλαγή μεγέθους με Aspose.PSD – Βιβλιοθήκη Επεξεργασίας Εικόνας Java](/psd/java/basic-image-operations/simple-resizing/)
- [Κλιμάκωση εικόνας υψηλής ποιότητας με Bicubic Resampler στο Aspose.PSD for Java](/psd/java/advanced-image-manipulation/implement-bicubic-resampler/)
- [Πώς να μετατρέψετε PSD σε PNG και να αλλάξετε το μέγεθος αναλογικά με Aspose.PSD for Java](/psd/java/advanced-image-manipulation/resize-image-proportionally/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}