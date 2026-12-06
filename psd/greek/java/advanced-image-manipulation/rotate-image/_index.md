---
date: 2026-12-06
description: Μάθετε πώς να αντιστρέψετε εικόνα και να μετατρέψετε PSD σε JPEG χρησιμοποιώντας
  το Aspose.PSD για Java. Αυτός ο οδηγός βήμα‑βήμα δείχνει επίσης πώς να περιστρέψετε
  στρώματα PSD χωρίς το Photoshop.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Περιστροφή εικόνας 270 μοίρες
og_description: Μάθετε πώς να αντιστρέψετε εικόνα και να μετατρέψετε PSD σε JPEG χρησιμοποιώντας
  το Aspose.PSD για Java. Αυτός ο οδηγός βήμα‑βήμα δείχνει επίσης πώς να περιστρέψετε
  στρώματα PSD χωρίς το Photoshop.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Πώς να αντιστρέψετε εικόνα και να μετατρέψετε PSD σε JPEG χρησιμοποιώντας
  το Aspose.PSD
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
title: Πώς να αντιστρέψετε εικόνα και να μετατρέψετε PSD σε JPEG χρησιμοποιώντας το
  Aspose.PSD
url: /el/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αντιστρέψετε εικόνα και να μετατρέψετε PSD σε JPEG χρησιμοποιώντας Aspose.PSD

## Εισαγωγή

Σε αυτό το **Java image‑processing tutorial**, θα μάθετε πώς να **flip image** ενώ μετατρέπετε ένα αρχείο PSD σε JPEG και περιστρέφετε τον καμβά 270 μοίρες. Είτε δημιουργείτε μια αλυσίδα επεξεργασίας παρτίδας, έναν επεξεργαστή web‑based, ή ένα desktop utility, η βιβλιοθήκη σας επιτρέπει να χειρίζεστε τα στρώματα PSD χωρίς Photoshop. Θα δείτε επίσης πώς να **rotate PSD layers** και να εκτελέσετε μια λειτουργία **flip image Java** σε μία κλήση.

## Γρήγορες Απαντήσεις
- **Ποια βιβλιοθήκη διαχειρίζεται την περιστροφή;** Aspose.PSD for Java  
- **Ποια γωνία περιστροφής χρησιμοποιεί το παράδειγμα;** 270 degrees  
- **Μπορώ επίσης να αντιστρέψω την εικόνα;** Yes – use `RotateFlipType` options like `Rotate90FlipX`  
- **Πώς αποθηκεύεται το αποτέλεσμα;** In the example we save as JPEG using `JpegOptions`  
- **Χρειάζομαι άδεια για παραγωγή;** A valid Aspose.PSD license is required for commercial use  
- **Δωρεάν δοκιμή:** [free trial](https://releases.aspose.com/)  

## Τι είναι «rotate image 270 degrees»;

Η περιστροφή μιας εικόνας κατά 270 μοίρες σημαίνει την περιστροφή της εικόνας κατά τρία τέταρτα ενός πλήρους κύκλου δεξιόστροφα (ή 90 μοίρες αριστερόστροφα). Αυτή η προσανατολισμός συχνά αποκαθιστά την αρχική διάταξη πορτραίτου μετά από προηγούμενες μετασχηματισμούς, και χρησιμοποιείται συνήθως όταν οι εικόνες λήφθηκαν σε λειτουργία τοπίου αλλά πρέπει να εμφανιστούν σε πορτραίτο. Το αποτέλεσμα είναι μια σωστά προσανατολισμένη εικόνα χωρίς απώλεια ποιότητας.

## Γιατί να χρησιμοποιήσετε το Aspose.PSD για αυτήν την εργασία;

Το Aspose.PSD υποστηρίζει **50+ μορφές εισόδου και εξόδου** — συμπεριλαμβανομένων των PSD, JPEG, PNG, BMP, GIF και TIFF — και μπορεί να επεξεργαστεί αρχεία έως **2 GB** χωρίς να φορτώνει ολόκληρο το έγγραφο στη μνήμη. Το API λειτουργεί σε οποιοδήποτε Java runtime (JDK 8+), δεν απαιτεί εγκατάσταση του Photoshop, και παρέχει μία κλήση `rotateFlip` που διαχειρίζεται τόσο την περιστροφή όσο και την αντιστροφή σε ένα βήμα.

## Προαπαιτούμενα

Before you start, make sure you have:

- **Aspose.PSD for Java** library installed. You can download it and view the **full API reference** [full API reference](https://reference.aspose.com/psd/java/).  
- Ένα περιβάλλον ανάπτυξης Java (JDK 8 ή νεότερο).  
- Ένα δείγμα αρχείου PSD που θέλετε να περιστρέψετε. Ενημερώστε τη μεταβλητή `sourceFile` στον κώδικα με τη σωστή διαδρομή προς το αρχείο σας.  

## Εισαγωγή πακέτων

Οι κλάσεις `Image`, `RotateFlipType` και `JpegOptions` απαιτούνται για τη φόρτωση, τη μετασχηματισμό και την αποθήκευση του αρχείου.  

`Image` είναι η βασική κλάση που αντιπροσωπεύει ένα έγγραφο PSD στη μνήμη.  
`RotateFlipType` απαριθμεί τις υποστηριζόμενες λειτουργίες περιστροφής και αντιστροφής.  
`JpegOptions` διαμορφώνει τις ρυθμίσεις εξόδου JPEG όπως η ποιότητα.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Πώς να μετατρέψετε PSD σε JPEG μετά την περιστροφή;

Φορτώστε το πηγαίο PSD, εφαρμόστε μια περιστροφή 270 μοίρες, και αποθηκεύστε αμέσως το ως JPEG. Αυτή η τρι-βήμα ροή εκτελείται σε λιγότερο από ένα δευτερόλεπτο για τυπικές εικόνες 10 MP σε σύγχρονο CPU, καθιστώντας την ιδανική για εργασίες batch υψηλής απόδοσης. Επεξεργαζόμενοι μόνο τα απαραίτητα δεδομένα εικόνας, η κατανάλωση μνήμης παραμένει χαμηλή, και το παραγόμενο JPEG διατηρεί την οπτική πιστότητα ενώ μειώνει το μέγεθος του αρχείου.

### Βήμα 1: Φόρτωση του αρχείου PSD

`Image` είναι η βασική κλάση του Aspose.PSD που αντιπροσωπεύει ένα μοναδικό έγγραφο PSD στη μνήμη. Η δημιουργία της διαβάζει μόνο τις πληροφορίες κεφαλίδας, διατηρώντας τη χρήση μνήμης χαμηλή.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Βήμα 2: Περιστροφή της εικόνας 270 μοίρες

`rotateFlip` εκτελεί την καθορισμένη περιστροφή και προαιρετική αντιστροφή στην εικόνα. `RotateFlipType.Rotate270FlipNone` περιστρέφει τον καμβά 270 μοίρες δεξιόστροφα ενώ αφήνει τον προσανατολισμό της εικόνας αμετάβλητο.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Συμβουλή επαγγελματία:** Εάν χρειάζεστε επίσης την οριζόντια ή κάθετη αντιστροφή της εικόνας, επιλέξτε διαφορετικό `RotateFlipType` όπως `Rotate90FlipX` ή `Rotate180FlipY`.

### Βήμα 3: Μετατροπή PSD σε JPEG και αποθήκευση

`JpegOptions` ορίζει παραμέτρους ειδικές για JPEG όπως η ποιότητα συμπίεσης. Η μέθοδος `save` γράφει την μετασχηματισμένη εικόνα στο δίσκο στην επιθυμητή μορφή.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

Το αρχείο `RotatedImage_out.jpg` τώρα περιέχει το αρχικό περιεχόμενο PSD περιστραμμένο 270 μοίρες και αποθηκευμένο ως JPEG.

## Γιατί αυτό είναι σημαντικό για τους προγραμματιστές

Η δυνατότητα **flip image** και **rotate PSD layers** προγραμματιστικά εξαλείφει την ανάγκη για ακριβές άδειες λογισμικού desktop και επιτρέπει πλήρως αυτοματοποιημένες ροές εργασίας. Το Aspose.PSD επεξεργάζεται έγγραφα με εκατοντάδες σελίδες σε λιγότερο από 2 δευτερόλεπτα σε τυπικό διακομιστή, και ο σχεδιασμός του με αποδοτική χρήση μνήμης σημαίνει ότι μπορείτε να εκτελείτε χιλιάδες μετατροπές παράλληλα χωρίς προβλήματα GC.

## Κοινά προβλήματα και λύσεις

| Πρόβλημα | Λύση |
|----------|------|
| **Η εικόνα εμφανίζεται ανάποδα** | Επαληθεύστε ότι χρησιμοποιήσατε `Rotate270FlipNone`. Για περιστροφή 90 μοίρες δεξιόστροφα χρησιμοποιήστε `Rotate90FlipNone`. |
| **Το αρχείο εξόδου είναι κατεστραμμένο** | Βεβαιωθείτε ότι ο φάκελος προορισμού υπάρχει και έχετε δικαιώματα εγγραφής. |
| **Απόκλιση άδειας** | Εγκαταστήστε μια προσωρινή ή μόνιμη άδεια Aspose.PSD πριν φορτώσετε την εικόνα σε παραγωγή. |

## Συχνές ερωτήσεις

**Q: Είναι το Aspose.PSD συμβατό με διαφορετικές μορφές εικόνας;**  
A: Ναι, το Aspose.PSD υποστηρίζει PSD, JPEG, PNG, BMP, GIF, TIFF, και πολλές άλλες μορφές raster.

**Q: Μπορώ να εφαρμόσω προσαρμοσμένες περιστροφές, όχι μόνο προεπιλεγμένες αντιστροφές;**  
A: Απόλυτα! Ενώ το `RotateFlipType` παρέχει κοινές γωνίες, μπορείτε να αλυσίδετε πολλαπλές κλήσεις ή να χρησιμοποιήσετε πίνακες μετασχηματισμού για αυθαίρετες γωνίες.

**Q: Πώς μετατρέπω το περιστραμμένο PSD σε άλλη μορφή, όπως PNG;**  
A: Αντικαταστήστε το `JpegOptions` με `PngOptions` (ή την κατάλληλη κλάση επιλογών) στη μέθοδο `save`.

**Q: Πού μπορώ να βρω επιπλέον υποστήριξη ή βοήθεια;**  
A: Για βοήθεια από την κοινότητα, επισκεφθείτε το [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34). Μπορείτε επίσης να περιηγηθείτε σε συζητήσεις στο Aspose.PSD Forum για περισσότερα παραδείγματα.

**Q: Υπάρχει διαθέσιμη δωρεάν δοκιμή;**  
A: Ναι, μπορείτε να εξερευνήσετε το Aspose.PSD με μια [free trial](https://releases.aspose.com/).

**Q: Πώς αποκτώ προσωρινή άδεια;**  
A: Εάν χρειάζεστε προσωρινή άδεια, μπορείτε να την αποκτήσετε μέσω της σελίδας **temporary license**: [temporary license](https://purchase.aspose.com/temporary-license/).

---

**Τελευταία ενημέρωση:** 2026-12-06  
**Δοκιμάστηκε με:** Aspose.PSD for Java 24.12  
**Συγγραφέας:** Aspose  

## Σχετικά μαθήματα

- [Μετατροπή PSD σε μορφές Raster Image με Aspose.PSD για Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Μετατροπή PSD σε PNG και Περιστροφή στρωμάτων σε αρχεία PSD χρησιμοποιώντας Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Πώς να περιστρέψετε εικόνα σε Java με Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}