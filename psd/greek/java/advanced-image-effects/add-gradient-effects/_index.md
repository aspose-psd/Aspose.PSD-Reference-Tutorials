---
date: 2026-12-18
description: Μάθετε πώς να δημιουργήσετε εφέ radial gradient java χρησιμοποιώντας
  το Aspose.PSD. Αυτός ο οδηγός βήμα‑βήμα σας δείχνει πώς να προσθέτετε, να προσαρμόζετε
  και να αποθηκεύετε επικάλυψη gradient σε λίγα λεπτά.
images:
- /java/advanced-image-effects/add-gradient-effects/og-image.png
keywords:
- create radial gradient java
- gradient overlay java
- Aspose.PSD Java
- radial gradient effect
lastmod: 2026-12-18
linktitle: Προσθήκη εφέ gradient
og_description: Μάθετε πώς να δημιουργήσετε εφέ radial gradient java με το Aspose.PSD.
  Το σεμινάριο σας καθοδηγεί στη φόρτωση ενός PSD, στην εφαρμογή μιας radial gradient
  επικάλυψης και στην αποθήκευση του αποτελέσματος σε λίγα λεπτά.
og_image_alt: Screenshot of Aspose.PSD Java code creating a radial gradient effect
og_title: Δημιουργήστε radial gradient java με το Aspose.PSD – οδηγός βήμα‑βήμα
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
title: Πώς να δημιουργήσετε εφέ radial gradient java με το Aspose.PSD
url: /el/java/advanced-image-effects/add-gradient-effects/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε εφέ ακτινικής διαβάθμισης java με το Aspose.PSD

## Εισαγωγή

Σε αυτόν τον οδηγό θα μάθετε πώς να **δημιουργήσετε εφέ ακτινικής διαβάθμισης java** χρησιμοποιώντας τη βιβλιοθήκη Aspose.PSD. Οι ακτινικές διαβαθμίσεις είναι ιδανικές για να προσθέτετε βάθος, εστίαση ή ένα ήπιο φως σε επίπεδα PSD χωρίς να ανοίγετε το Photoshop. Στο τέλος του tutorial θα μπορείτε να φορτώσετε ένα PSD, να εφαρμόσετε μια επικάλυψη διαβάθμισης, να προσαρμόσετε τις ιδιότητές της και να αποθηκεύσετε το αποτέλεσμα — όλα από κώδικα Java.

## Σύντομες απαντήσεις
- **Τι μπορώ να πετύχω;** Προσθέστε, επεξεργαστείτε και συνδυάστε επαφές ακτινικής διαβάθμισης σε επίπεδα PSD.  
- **Ποια βιβλιοθήκη απαιτείται;** Aspose.PSD for Java (τελευταία έκδοση).  
- **Χρειάζομαι άδεια;** Μια δωρεάν δοκιμή λειτουργεί για ανάπτυξη· απαιτείται εμπορική άδεια για παραγωγή.  
- **Πόσο διαρκεί η υλοποίηση;** Περίπου 10‑15 λεπτά για μια βασική επικάλυψη ακτινικής διαβάθμισης.  
- **Είναι συμβατό με Java 8+;** Ναι, το API υποστηρίζει Java 8 και νεότερες εκδόσεις.

## Προαπαιτούμενα

Πριν ξεκινήσουμε το tutorial, βεβαιωθείτε ότι έχετε τα παρακάτω προαπαιτούμενα:

1. **Aspose.PSD for Java Library** – Βεβαιωθείτε ότι έχετε κατεβάσει και εγκαταστήσει τη βιβλιοθήκη Aspose.PSD for Java. Μπορείτε να βρείτε τη βιβλιοθήκη και την τεκμηρίωσή της στη [Aspose.PSD Java documentation page](https://reference.aspose.com/psd/java/).  
2. **Java Development Environment** – Ρυθμίστε ένα περιβάλλον ανάπτυξης Java στον υπολογιστή σας (JDK 8 ή νεότερο, IDE της επιλογής σας).  
3. **Latest Aspose.PSD release** – Κατεβάστε την πιο πρόσφατη έκδοση από τη [Aspose releases page](https://releases.aspose.com/).  
4. **Support resources** – Εάν αντιμετωπίσετε προβλήματα, συμβουλευτείτε το [Aspose.PSD Support forum](https://forum.aspose.com/c/psd/34).  
5. **License purchase** – Όταν είστε έτοιμοι για παραγωγή, αποκτήστε άδεια μέσω της [purchase page](https://purchase.aspose.com/buy).

Τώρα που έχετε όλα έτοιμα, ας προχωρήσουμε στον οδηγό βήμα-βήμα.

## Τι είναι το εφέ επικάλυψης διαβάθμισης;

Ένα εφέ επικάλυψης διαβάθμισης ζωγραφίζει μια ομαλή μετάβαση μεταξύ δύο ή περισσότερων χρωμάτων σε μια επιλεγμένη περιοχή ενός επιπέδου. Στο Photoshop αυτό το εφέ μπορεί να αναμειχθεί, να χρωματιστεί και να τοποθετηθεί για να δημιουργήσει εξελιγμένα οπτικά σχέδια. Η κλάση `GradientOverlayEffect` στο Aspose.PSD αντιπροσωπεύει αυτό το στυλ, εκθέτοντας ιδιότητες όπως σταθμοί χρώματος, διαφάνεια, λειτουργία ανάμειξης και στυλ διαβάθμισης.

## Πώς να δημιουργήσετε εφέ ακτινικής διαβάθμισης;

Φορτώστε το PSD, εντοπίστε το επιθυμητό επίπεδο, προσαρμόστε τις ιδιότητες του `GradientOverlayEffect` και, τέλος, αποθηκεύστε το αρχείο. Η πλήρης ροή εργασίας χωράει σε τέσσερις σύντομες γραμμές κώδικα Java μόλις φορτωθεί η εικόνα.

### Άμεση απάντηση

`Image.load` φορτώνει ένα αρχείο PSD σε ένα αντικείμενο `Image`. Μετά τη φόρτωση, ανακτήστε το πρώτο εφέ του δεύτερου επιπέδου, ορίστε `gradientOverlay.setGradientStyle(GradientStyle.Radial)`, προσαρμόστε τα χρώματα, τη διαφάνεια και τη λειτουργία ανάμειξης, και στη συνέχεια καλέστε `im.save` για να γράψετε το αρχείο. Αυτή η ακολουθία δημιουργεί μια πραγματική ακτινική επικάλυψη διαβάθμισης σε λιγότερο από ένα λεπτό κώδικα.

### Βήμα 1: Φόρτωση του αρχείου PSD και πρόσβαση στην επικάλυψη διαβάθμισης

`PsdLoadOptions` διαμορφώνει πώς φορτώνεται ένα αρχείο PSD, επιτρέποντάς σας να ενεργοποιήσετε τη φόρτωση των πόρων εφέ.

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

Σε αυτό το βήμα, φορτώνουμε ένα αρχείο PSD και ανακτούμε το πρώτο `GradientOverlayEffect` από το δεύτερο επίπεδο (δείκτης 1). Η κλήση `loadOptions.setLoadEffectsResource(true)` εξασφαλίζει ότι οι πόροι εφέ είναι διαθέσιμοι για επεξεργασία.

### Βήμα 2: Επαλήθευση αρχικών ρυθμίσεων

Πριν κάνετε αλλαγές, είναι καλή πρακτική να επιβεβαιώσετε την τρέχουσα λειτουργία ανάμειξης, τη διαφάνεια και την ορατότητα. Αυτό σας βοηθά να κατανοήσετε την αρχική κατάσταση της επικάλυψης διαβάθμισης.

```java
// Verify initial settings
Assert.areEqual(BlendMode.Normal, gradientOverlay.getBlendMode());
Assert.areEqual(255, gradientOverlay.getOpacity());
Assert.areEqual(true, gradientOverlay.isVisible());
// ... (additional verifications)
```

### Βήμα 3: Τροποποίηση ρυθμίσεων διαβάθμισης

`BlendMode` καθορίζει πώς η διαβάθμιση αναμειγνύεται με τα υποκείμενα pixel.

```java
// Modify gradient settings
settings.setColor(Color.getGreen());
gradientOverlay.setOpacity((byte)193);
gradientOverlay.setBlendMode(BlendMode.Lighten);
// ... (additional modifications)
```

Εδώ μπορείτε να προσαρμόσετε το χρώμα, τη διαφάνεια και τη λειτουργία ανάμειξης της διαβάθμισης. Το παράδειγμα αλλάζει το χρώμα σε πράσινο, μειώνει τη διαφάνεια σε 193 (από 255) και αλλάζει τη λειτουργία ανάμειξης σε **Lighten**. Μη διστάσετε να πειραματιστείτε με άλλες τιμές `BlendMode` όπως `Multiply`, `Screen` ή `Overlay`.

### Βήμα 4: Αποθήκευση της επεξεργασμένης εικόνας

`im.save` γράφει την εικόνα σε αρχείο στο δίσκο.

```java
// Save the edited image
im.save(exportPath);
```

Μετά την εφαρμογή των τροποποιήσεων, διατηρήστε τις αλλαγές αποθηκεύοντας το PSD σε νέο αρχείο. Αυτό το βήμα εξασφαλίζει ότι το αρχικό αρχείο παραμένει αμετάβλητο.

### Βήμα 5: Επαλήθευση αλλαγών

```java
// Verify changes after editing
PsdImage img = (PsdImage)Image.load(sourceFileName, loadOptions);

GradientOverlayEffect gradientOverlayEffect = (GradientOverlayEffect)img.getLayers()[1].getBlendingOptions().getEffects()[0];
// ... (additional verifications)
```

Το παραπάνω απόσπασμα δείχνει πώς να ανοίξετε ένα PSD, να εξάγετε το πρώτο εφέ του δεύτερου επιπέδου (υποτίθεται ότι είναι επικάλυψη διαβάθμισης) και να το προετοιμάσετε για τροποποίηση.

### Βήμα 2: Επαλήθευση των αρχικών ρυθμίσεων (προαιρετικό αλλά συνιστάται)

Πριν αλλάξετε οτιδήποτε, ο έλεγχος της υπάρχουσας λειτουργίας ανάμειξης, της διαφάνειας και της ορατότητας σας βοηθά να κατανοήσετε τη βάση. Οι κλήσεις `Assert` στον κώδικα επιβεβαιώνουν ότι το εφέ είναι αυτή τη στιγμή ορισμένο σε λειτουργία ανάμειξης **Normal**, πλήρως αδιαφανές και ορατό.

### Βήμα 3: Προσαρμογή ιδιοτήτων διαβάθμισης για να επιτευχθεί στυλ ακτινικής

Μπορείτε να αλλάξετε το χρώμα, τη διαφάνεια και τη λειτουργία ανάμειξης της διαβάθμισης. Για ένα πραγματικό ακτινικό εφέ, ορίστε το στυλ διαβάθμισης:

```java
gradientOverlay.setGradientStyle(GradientStyle.Radial);
gradientOverlay.setAngle(0f); // angle is ignored for radial, but required by API
gradientOverlay.setScale(100f); // 100 % fills the layer
```

*Συμβουλή:* Χρησιμοποιήστε `Color.getGreen()` ή οποιοδήποτε αντικείμενο `java.awt.Color` για να ορίσετε το αρχικό χρώμα, και `gradientOverlay.setColor2(Color.getBlue())` για το τελικό χρώμα.

### Βήμα 4: Αποθήκευση του επεξεργασμένου PSD

Η κλήση `im.save(exportPath);` γράφει την τροποποιημένη εικόνα στο δίσκο. Το αποθηκευμένο αρχείο διατηρεί την ακτινική επικάλυψη διαβάθμισης και μπορεί να ανοίξει στο Photoshop, να προεπισκοπηθεί σε προγράμματα περιήγησης ή να μετατραπεί σε άλλες μορφές.

## Γιατί να δημιουργήσετε επαφές ακτινικής διαβάθμισης;

Οι ακτινικές διαβάθμιση προσθέτουν βάθος και εστίαση στα σχέδια, κάνοντας τα στοιχεία να φαίνονται τρισδιάστατα ή φωτισμένα. Είναι ιδανικές για γεμίσματα φόντου που τραβούν το βλέμμα προς ένα κεντρικό θέμα, επισημάνσεις κουμπιών ή εικονιδίων όπου απαιτείται ήπιο φως, και δημιουργικά εφέ φωτογραφιών όπως βινιέτες ή εκρήξεις φωτός. Χρησιμοποιώντας κώδικα μπορείτε να εφαρμόζετε αυτά τα εφέ σταθερά σε μεγάλες βιβλιοθήκες πόρων.

## Συχνά προβλήματα & συμβουλές

- **Το εφέ δεν είναι ορατό:** Βεβαιωθείτε ότι το `gradientOverlay.isVisible()` επιστρέφει `true`. Ορισμένα αρχεία PSD κρύβουν τα εφέ εξ ορισμού.  
- **Λανθασμένος δείκτης επιπέδου:** Τα επίπεδα είναι μηδενικής βάσης· ελέγξτε ξανά ότι στοχεύετε το σωστό επίπεδο (`im.getLayers()[1]` αναφέρεται στο δεύτερο επίπεδο).  
- **Μετατροπή διαφάνειας:** Η μέθοδος `setOpacity` αναμένει ένα `byte`. Η μεταβίβαση ενός `int` θα προκαλέσει σφάλμα μεταγλώττισης· μετατρέψτε ρητά όπως φαίνεται.  
- **Φόρτωση πόρων:** Εάν αντιμετωπίσετε `null` κατά την πρόσβαση στα εφέ, βεβαιωθείτε ότι το `loadOptions.setLoadEffectsResource(true)` έχει οριστεί πριν τη φόρτωση της εικόνας.

## Συχνές ερωτήσεις

**Q: Μπορώ να εφαρμόσω πολλαπλά εφέ διαβάθμισης σε μια μόνο εικόνα;**  
A: Ναι. Ανακτήστε τις `BlendingOptions` του επιπέδου, επαναλάβετε τη συλλογή `Effects` και προσθέστε ένα νέο `GradientOverlayEffect` για κάθε διαβάθμιση που χρειάζεστε.

**Q: Ποια άλλα εφέ μπορώ να συνδυάσω με επαφές διαβάθμισης;**  
A: Το Aspose.PSD παρέχει σκιές, λάμψεις, ανάγλυφα και άλλα. Κάθε εφέ εμφανίζεται στον πίνακα `Effects` και μπορεί να ρυθμιστεί ανεξάρτητα.

**Q: Πώς μπορώ να εντοπίσω προβλήματα εάν τα εφέ δεν αποδίδονται σωστά;**  
A: Επαληθεύστε ότι το PSD φορτώθηκε με `setLoadEffectsResource(true)`, ελέγξτε την ορατότητα του επιπέδου και βεβαιωθείτε ότι τροποποιείτε το σωστό δείκτη εφέ.

**Q: Υπάρχει δοκιμαστική έκδοση του Aspose.PSD for Java;**  
A: Ναι, μπορείτε να λάβετε μια δωρεάν δοκιμή [εδώ](https://releases.aspose.com/).

**Q: Πού μπορώ να αγοράσω άδεια για το Aspose.PSD for Java;**  
A: Επισκεφθείτε τη [purchase page](https://purchase.aspose.com/buy) για πληροφορίες αδειοδότησης.

## Επιπλέον Συχνές Ερωτήσεις

**Q: Μπορώ να αλλάξω την κατεύθυνση της διαβάθμισης προγραμματιστικά;**  
A: Ναι. Χρησιμοποιήστε τη μέθοδο `GradientOverlayEffect.setAngle(float angle)` για να ορίσετε τη γωνία της διαβάθμισης σε μοίρες. Για ακτινικές διαβάθμιση η γωνία αγνοείται, αλλά η μέθοδος πρέπει να κληθεί.

**Q: Υποστηρίζει το Aspose.PSD ακτινικές διαβάθμιση;**  
A: Απόλυτα. Ορίστε το στυλ διαβάθμισης σε `GradientStyle.Radial` μέσω των ιδιοτήτων του `GradientOverlayEffect`.

**Q: Διατηρούνται οι επαφές διαβάθμισης όταν μετατρέπονται τα PSD σε άλλες μορφές (π.χ., PNG);**  
A: Όταν κάνετε rasterize το PSD (π.χ., αποθηκεύετε ως PNG), το οπτικό αποτέλεσμα της επικάλυψης διαβάθμισης διατηρείται, αλλά το εφέ γίνεται μέρος των δεδομένων pixel.

**Q: Πώς αφαιρώ μια επικάλυψη διαβάθμισης από ένα επίπεδο;**  
A: Ανακτήστε τις `BlendingOptions` του επιπέδου, εντοπίστε το `GradientOverlayEffect` στη συλλογή `Effects` και αφαιρέστε το χρησιμοποιώντας `remove(effect)`.

**Q: Είναι δυνατόν να ανιματοποιήσετε τις αλλαγές της διαβάθμισης;**  
A: Αν και το Aspose.PSD δεν διαχειρίζεται άμεσα animation, μπορείτε να δημιουργήσετε μια σειρά από αρχεία PSD με διαφορετικές παραμέτρους διαβάθμισης και στη συνέχεια να τα συναρμολογήσετε σε βίντεο ή GIF χρησιμοποιώντας άλλη βιβλιοθήκη.

## Συμπέρασμα

Συγχαρητήρια! Έχετε μάθει **πώς να δημιουργήσετε εφέ ακτινικής διαβάθμισης java** στις εικόνες σας χρησιμοποιώντας το Aspose.PSD for Java. Ακολουθώντας τα παραπάνω βήματα, μπορείτε προγραμματιστικά να προσθέτετε, να τροποποιείτε και να αποθηκεύετε επαφές διαβάθμισης, προσφέροντάς σας πλήρη δημιουργικό έλεγχο πάνω στα PSD assets. Πειραματιστείτε με διαφορετικά χρώματα, λειτουργίες ανάμειξης και τιμές διαφάνειας για να πετύχετε το οπτικό αποτέλεσμα που χρειάζεστε.

---

**Last Updated:** 2026-10-18  
**Tested With:** Aspose.PSD for Java 24.12 (latest at time of writing)  
**Author:** Aspose  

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

Ο κώδικας παραπάνω δείχνει πώς να:

* Φορτώσετε ένα PSD διατηρώντας τους πόρους εφέ.  
* Προσπελάσετε το πρώτο εφέ του δεύτερου επιπέδου (υποτίθεται ότι είναι επικάλυψη διαβάθμισης).  
* Αλλάξετε το στυλ διαβάθμισης σε **Radial**, ορίσετε χρώματα, διαφάνεια και μια λειτουργία ανάμειξης όπως **Lighten**.  
* Αποθηκεύσετε το επεξεργασμένο αρχείο χωρίς να τροποποιήσετε το αρχικό.

### Βήμα 2: Επαλήθευση των αλλαγών

Μετά την αποθήκευση, φορτώστε ξανά το αρχείο και ελέγξτε το `GradientOverlayEffect` για να επιβεβαιώσετε ότι το στυλ ακτινικής, τα χρώματα και η διαφάνεια έχουν εφαρμοστεί. Αυτό το βήμα επαλήθευσης είναι χρήσιμο σε αυτοματοποιημένα σύνολα δοκιμών.

## Γιατί να χρησιμοποιήσετε το Aspose.PSD for Java;

Το Aspose.PSD υποστηρίζει **50+** μορφές εισόδου και εξόδου — συμπεριλαμβανομένων PSD, PSB, TIFF, PNG, JPEG, BMP, GIF και SVG — επιτρέποντάς σας να εργάζεστε με ένα ευρύ φάσμα πόρων χωρίς εξωτερικούς μετατροπείς. Η βιβλιοθήκη επεξεργάζεται έγγραφα με εκατοντάδες σελίδες σε λιγότερο από 2 δευτερόλεπτα σε τυπικό μηχάνημα ανάπτυξης και δεν απαιτεί ποτέ την εγκατάσταση του Photoshop.

## Συχνά προβλήματα και αντιμετώπιση

* **Effect not visible** – Βεβαιωθείτε ότι το `loadOptions.setLoadEffectsResource(true)` είναι ορισμένο· διαφορετικά τα δεδομένα διαβάθμισης παραλείπονται κατά τη φόρτωση.  
* **Incorrect colors** – Επαληθεύστε ότι χρησιμοποιείτε αντικείμενα `java.awt.Color`; η μεταβίβαση null θα επαναφέρει τις προεπιλογές.  
* **Performance slowdown on large files** – Χρησιμοποιήστε `PsdImage.setLoadOnDemand(true)` για να φορτώνετε τα επίπεδα κατά απαίτηση και να μειώσετε την κατανάλωση μνήμης.

## Σχετικά tutorials

- [Create Gradient Fill PSD with Java using Aspose.PSD – Add Gradient Fill Layer](/psd/java/psd-image-modification-conversion/add-gradient-fill-layer-psd-files/)
- [Pattern Overlay PSD: Add Effects with Aspose.PSD for Java](/psd/java/advanced-image-effects/add-pattern-effects/)
- [Apply a Color Overlay and Set Opacity in Java with Aspose.PSD](/psd/java/image-editing/color-overlay-effect/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}