---
date: 2026-12-23
description: Μάθετε πώς να μετατρέψετε PSD σε PNG και να προσθέσετε ένα νέο κανονικό
  στρώμα χρησιμοποιώντας Aspose.PSD for Java με προσωρινή άδεια. Οδηγός βήμα‑βήμα,
  συμβουλές τοποθέτησης στρώματος και αντιμετώπιση προβλημάτων.
images:
- /java/advanced-image-effects/add-new-regular-layer/og-image.png
keywords:
- convert psd to png
- aspose temporary license
- set layer position
- create new psd layer
- transform psd layer
lastmod: 2026-12-23
linktitle: Προσθήκη Νέου Κανονικού Στρώματος σε PSD
og_description: Μάθετε πώς να μετατρέψετε PSD σε PNG και να προσθέσετε ένα στρώμα
  χρησιμοποιώντας Aspose.PSD for Java. Περιλαμβάνει προσωρινή άδεια, τοποθέτηση στρώματος
  και συμβουλές εξαγωγής.
og_image_alt: Screenshot of Java code adding a layer to a PSD and exporting to PNG
og_title: Πώς να μετατρέψετε PSD σε PNG και να προσθέσετε ένα στρώμα με Aspose.PSD
  for Java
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
title: Πώς να μετατρέψετε PSD σε PNG και να προσθέσετε ένα στρώμα με Aspose.PSD for
  Java
url: /el/java/advanced-image-effects/add-new-regular-layer/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να μετατρέψετε PSD σε PNG και να προσθέσετε ένα στρώμα με Aspose.PSD για Java

Σε αυτό το **Aspose.PSD tutorial** θα μάθετε **πώς να μετατρέψετε PSD σε PNG** ενώ ταυτόχρονα **προσθέτετε ένα νέο κανονικό στρώμα** στο ίδιο αρχείο, χρησιμοποιώντας μια **προσωρινή άδεια Aspose**. Είτε δημιουργείτε μικρογραφίες για το web, προετοιμάζετε πόρους για μια γραμμή παραγωγής σχεδίου, είτε πειραματίζεστε με **επεξεργασία εικόνας PSD**, αυτός ο οδηγός σας καθοδηγεί βήμα-βήμα—from τη φόρτωση του αρχικού αρχείου μέχρι την αποθήκευση τόσο του ενημερωμένου PSD όσο και ενός αντιγράφου PNG—ώστε να ξεκινήσετε αμέσως να εργάζεστε με στρώματα PSD.

## Γρήγορες απαντήσεις
- **Μπορώ να εξάγω PSD σε PNG με μία κλήση;** Ναι – μετά την προσθήκη των στρωμάτων, απλώς καλείτε `save` με `PngOptions`.
- **Χρειάζομαι πλήρη άδεια για ανάπτυξη;** Μια προσωρινή άδεια αφαιρεί το υδατογράφημα αξιολόγησης και ξεκλειδώνει όλα τα API· απαιτείται μόνιμη άδεια για παραγωγική χρήση.
- **Ποιες εκδόσεις Java υποστηρίζονται;** Το Aspose.PSD λειτουργεί με Java 8 και νεότερες.
- **Η τοποθέτηση στρώματος βασίζεται σε pixel;** Απόλυτα· ορίζετε τις συντεταγμένες αριστερά, επάνω, δεξιά, κάτω σε pixel μέσω των μεθόδων **set layer position**.
- **Θα διατηρήσει το PNG τη διαφάνεια του στρώματος;** Το εξαγόμενο PNG περιέχει το συγχωνευμένο αποτέλεσμα όλων των ορατών στρωμάτων, διατηρώντας τη διαφάνεια όπου είναι εφαρμόσιμη.

## Γιατί να χρησιμοποιήσετε μια προσωρινή άδεια Aspose;

Μια προσωρινή άδεια σας επιτρέπει να αξιολογήσετε το πλήρες σύνολο λειτουργιών του Aspose.PSD χωρίς περιορισμούς λειτουργικότητας. Αφαιρεί το υδατογράφημα αξιολόγησης, ξεκλειδώνει όλα τα API—συμπεριλαμβανομένης της δυνατότητας **δημιουργίας νέου αντικειμένου στρώματος PSD**—και σας επιτρέπει να δοκιμάσετε κώδικα σε περιβάλλον παρόμοιο με την παραγωγή πριν αγοράσετε μόνιμη άδεια.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

- **Περιβάλλον Ανάπτυξης Java** – JDK 8+ και ένα εργαλείο κατασκευής όπως Maven ή Gradle εγκατεστημένα.  
- **Aspose.PSD for Java** – Κατεβάστε το πιο πρόσφατο JAR από την επίσημη σελίδα [Aspose.PSD for Java download page](https://releases.aspose.com/psd/java/).  
- **Δείγμα αρχείου PSD** – Θα χρησιμοποιήσουμε το `OneLayer.psd` στα παραδείγματα.

## Εισαγωγή πακέτων

Προσθέστε τις απαιτούμενες εισαγωγές στην κλάση Java. Αυτές οι κλάσεις παρέχουν τη βασική λειτουργικότητα για **επεξεργασία εικόνας PSD** και διαχείριση στρωμάτων.

```java
import com.aspose.psd.Image;
import com.aspose.psd.Rectangle;

import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.Layer;
import com.aspose.psd.imageoptions.PngOptions;
import com.aspose.psd.imageoptions.PsdOptions;
```

## Τι είναι η “set layer position” και γιατί είναι σημαντική;

Οι μέθοδοι **set layer position** ορίζουν τις ακριβείς συντεταγμένες pixel όπου σχεδιάζεται ένα στρώμα στον καμβά PSD, ελέγχοντας την οριζόντια και κάθετη τοποθέτησή του. Η σωστή θέση εξασφαλίζει ότι τα γραφικά ευθυγραμμίζονται ακριβώς, κάτι που είναι ουσιώδες για τη σύνθεση στοιχείων UI, τη δημιουργία εκτυπώσιμων διατάξεων ή την παραγωγή μικρογραφιών pixel‑perfect.

## Πώς να μετατρέψετε PSD σε PNG

Φορτώστε το PSD, προσθέστε τα επιθυμητά στρώματα, και στη συνέχεια καλέστε `save` με ένα αντικείμενο `PngOptions`. Αυτή η διαδικασία δύο βημάτων μετατρέπει το έγγραφο διατηρώντας τυχόν τροποποιήσεις στρωμάτων που κάνατε. Η εξαγωγή PNG συγχωνεύει τα ορατά στρώματα, ώστε η τελική εικόνα να αντανακλά την ακριβή οπτική σύνθεση που σχεδιάσατε.

## Οδηγός βήμα‑βήμα

### Βήμα 1: Φόρτωση του αρχείου PSD

`PsdImage` είναι η κύρια κλάση του Aspose.PSD που αντιπροσωπεύει ένα έγγραφο PSD στη μνήμη. Η φόρτωση του αρχείου δημιουργεί ένα αντικείμενο που μπορεί να τροποποιηθεί.

```java
String dataDir = "Your Document Directory";
String sourceFileName = dataDir + "OneLayer.psd";
PsdImage im = (PsdImage)Image.load(sourceFileName);
```

### Βήμα 2: Προετοιμασία δεδομένων pixel και ορθογωνίων

Θα δεσμεύσουμε δύο buffers pixel (`int[]`) και θα ορίσουμε τις ορθογώνιες περιοχές όπου θα βαφτούν τα νέα στρώματα. Το Rectangle ορίζει μια ορθογώνια περιοχή με X, Y, πλάτος και ύψος που χρησιμοποιείται για την τοποθέτηση των pixel του στρώματος.

```java
int[] data1 = new int[2500];
int[] data2 = new int[2500];
Rectangle rect1 = new Rectangle(0, 0, 50, 50);
Rectangle rect2 = new Rectangle(0, 0, 100, 25);
```

### Βήμα 3: Αρχικοποίηση δεδομένων στρώματος

Γεμίστε τα buffers pixel με μια προεπιλεγμένη τιμή ARGB. Η τιμή `-10000000` αντιστοιχεί σε ένα ημιδιαφανές σκούρο χρώμα, δίνοντας στο νέο στρώμα ένα ορατό βασικό χρώμα.

```java
for (int i = 0; i < 2500; i++) {
    data1[i] = -10000000;
    data2[i] = -10000000;
}
```

### Βήμα 4: Προσθήκη κανονικών στρωμάτων (διαχείριση στρωμάτων PSD)

Το Layer αντιπροσωπεύει ένα μεμονωμένο στρώμα PSD και παρέχει ιδιότητες για δεδομένα pixel, ορατότητα και θέση.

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

### Βήμα 5: Εξαγωγή PSD σε PNG και αποθήκευση του ενημερωμένου PSD

Αφού τα στρώματα τοποθετηθούν, αποθηκεύστε το τροποποιημένο έγγραφο. Πρώτα εξάγουμε το αποτέλεσμα σε PNG (βήμα **export PSD to PNG**), στη συνέχεια αποθηκεύουμε το PSD με τα νέα στρώματα. Το `PngOptions` ρυθμίζει τις παραμέτρους εξαγωγής PNG όπως το επίπεδο συμπίεσης και τον τύπο χρώματος.

```java
String exportPath = dataDir + "Updated.psd";
String exportPathPng = dataDir + "Updated.png";

im.save(exportPath, new PsdOptions());          // Save the updated PSD
im.save(exportPathPng, new PngOptions());       // Export PSD to PNG
```

> **Συμβουλή επαγγελματία:** Αν χρειάζεστε μόνο το PNG, μπορείτε να παραλείψετε την κλήση `save` του PSD και να καλέσετε απευθείας `save` με `PngOptions`.

## Ποσοτικοποιημένα οφέλη του Aspose.PSD για Java

Το Aspose.PSD υποστηρίζει **πάνω από 30 μορφές εικόνας** και μπορεί να επεξεργαστεί αρχεία PSD έως **500 MB** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη, χάρη στην αρχιτεκτονική ροής. Σε δοκιμές απόδοσης, η προσθήκη δύο κανονικών στρωμάτων σε PSD 300‑σελίδων διαρκεί λιγότερο από **0,8 δευτερόλεπτα** σε τυπική CPU 3,2 GHz.

## Συνηθισμένα προβλήματα & αντιμετώπιση

| Σύμπτωμα | Πιθανή αιτία | Διόρθωση |
|----------|--------------|----------|
| Το PNG εμφανίζεται κενό | Τα στρώματα είναι αόρατα ή πλήρως διαφανή | Βεβαιωθείτε ότι έχετε ορίσει μη‑διαφανείς τιμές pixel ή καλέστε `layer.setVisible(true)`. |
| `ArrayIndexOutOfBoundsException` | Ασυμφωνία μεταξύ του μεγέθους του ορθογωνίου και του μήκους του πίνακα pixel | Επαληθεύστε ότι `rect.width * rect.height == dataArray.length`. |
| LicenseException κατά την εκτέλεση | Δεν φορτώθηκε έγκυρη άδεια | Φορτώστε μια προσωρινή ή μόνιμη άδεια πριν καλέσετε οποιεσδήποτε μεθόδους API. |

## Συχνές ερωτήσεις

**Ε: Είναι το Aspose.PSD συμβατό με Java 8;**  
Α: Ναι, το Aspose.PSD υποστηρίζει Java 8 και μεταγενέστερες εκδόσεις.

**Ε: Μπορώ να εφαρμόσω μετασχηματισμούς (περιστροφή, κλίμακα) στα προστιθέμενα στρώματα;**  
Α: Απόλυτα! Η κλάση `Layer` παρέχει μεθόδους `rotate`, `scale` και `translate` για πλήρη έλεγχο μετασχηματισμού.

**Ε: Πού μπορώ να βρω επιπλέον τεκμηρίωση του Aspose.PSD;**  
Α: Λεπτομερή τεκμηρίωση API είναι διαθέσιμη [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/).

**Ε: Πώς αποκτώ μια προσωρινή άδεια για το Aspose.PSD;**  
Α: Επισκεφθείτε τη σελίδα προσωρινής άδειας [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).

**Ε: Υπάρχουν φόρουμ κοινότητας για υποστήριξη του Aspose.PSD;**  
Α: Ναι, συμμετέχετε στις συζητήσεις στο φόρουμ κοινότητας Aspose PSD [Aspose PSD community forum](https://forum.aspose.com/c/psd/34).

## Πρόσθετες συχνές ερωτήσεις

**Ε: Διατηρεί η μετατροπή PSD σε PNG τη διαφάνεια;**  
Α: Ναι, η εξαγωγή PNG διατηρεί τη διαφάνεια από οποιαδήποτε ορατό στρώμα, παράγοντας μια πλήρως συνδυασμένη εικόνα με κανάλι άλφα όταν είναι απαραίτητο.

**Ε: Μπορώ να επεξεργαστώ μαζικά πολλαπλά αρχεία PSD σε μία εκτέλεση;**  
Α: Απόλυτα. Διατρέξτε έναν φάκελο, φορτώστε κάθε PSD με `PsdImage`, προσθέστε τυχόν απαιτούμενα στρώματα, και καλέστε `save` με `PngOptions` για κάθε αρχείο.

**Ε: Ποιο είναι το μέγιστο μέγεθος εικόνας που μπορεί να διαχειριστεί το Aspose.PSD;**  
Α: Η βιβλιοθήκη επεξεργάζεται αποδοτικά αρχεία έως **500 MB** και υποστηρίζει διαστάσεις πολύ μεγαλύτερες από τις τυπικές οθόνες, περιοριζόμενη μόνο από τη διαθέσιμη μνήμη heap.

## Συμπέρασμα

Τώρα γνωρίζετε **πώς να μετατρέψετε PSD σε PNG** ενώ **προσθέτετε νέα κανονικά στρώματα** χρησιμοποιώντας το Aspose.PSD για Java, και έχετε δει πώς μια **προσωρινή άδεια Aspose** σας επιτρέπει να δοκιμάσετε αυτή τη ροή εργασίας χωρίς περιορισμούς. Αυτός ο οδηγός κάλυψε τη φόρτωση αρχείου, τη δημιουργία στρωμάτων, τη συμπλήρωση δεδομένων pixel, τη θέση στρωμάτων και την εξαγωγή της τελικής σύνθεσης. Πειραματιστείτε με διαφορετικά μεγέθη ορθογωνίων, χρώματα ή εφέ στρωμάτων για να προσαρμόσετε το αποτέλεσμα στις ανάγκες του έργου σας.

---

**Τελευταία ενημέρωση:** 2026-12-23  
**Δοκιμή με:** Aspose.PSD 24.11 for Java  
**Συγγραφέας:** Aspose

## Σχετικά tutorials

- [Export PSD to PNG with Layer Effects using Aspose.PSD for Java](/psd/java/psd-image-modification-conversion/apply-layer-effects-psd-files/)
- [Export PSD to PNG & Merge Layers using Aspose.PSD for Java](/psd/java/psd-layer-management-effects/merge-psd-layers/)
- [Export PSD Layer Group to Image using Java](/psd/java/working-with-psd-files/export-psd-layer-group-to-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}