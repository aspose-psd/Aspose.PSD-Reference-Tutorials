---
date: 2026-12-06
description: Pelajari cara membalik gambar dan mengonversi PSD ke JPEG menggunakan
  Aspose.PSD untuk Java. Panduan langkah demi langkah ini juga menunjukkan cara memutar
  lapisan PSD tanpa Photoshop.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Putar Gambar 270 Derajat
og_description: Pelajari cara membalik gambar dan mengonversi PSD ke JPEG menggunakan
  Aspose.PSD untuk Java. Panduan langkah demi langkah ini juga menunjukkan cara memutar
  lapisan PSD tanpa Photoshop.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Cara membalik gambar dan mengonversi PSD ke JPEG menggunakan Aspose.PSD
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
title: Cara membalik gambar dan mengonversi PSD ke JPEG menggunakan Aspose.PSD
url: /id/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membalik gambar dan mengonversi PSD ke JPEG menggunakan Aspose.PSD

## Pendahuluan

In tutorial pemrosesan gambar **Java** ini, Anda akan mempelajari cara **membalik gambar** sambil mengonversi file PSD ke JPEG dan memutar kanvas 270 derajat. Baik Anda membangun pipeline pemrosesan batch, editor berbasis web, atau utilitas desktop, perpustakaan ini memungkinkan Anda memanipulasi lapisan PSD tanpa Photoshop. Anda juga akan melihat cara **memutar lapisan PSD** dan melakukan operasi **flip image Java** dalam satu panggilan.

## Jawaban Cepat
- **Perpustakaan apa yang menangani rotasi?** Aspose.PSD for Java  
- **Sudut rotasi apa yang digunakan contoh?** 270 degrees  
- **Apakah saya juga dapat membalik gambar?** Ya – gunakan opsi `RotateFlipType` seperti `Rotate90FlipX`  
- **Bagaimana cara menyimpan hasilnya?** Dalam contoh kami menyimpan sebagai JPEG menggunakan `JpegOptions`  
- **Apakah saya memerlukan lisensi untuk produksi?** Lisensi Aspose.PSD yang valid diperlukan untuk penggunaan komersial  
- **Uji coba gratis:** [free trial](https://releases.aspose.com/)  

## Apa itu “rotate image 270 degrees”?

Memutar gambar 270 derajat berarti memutar gambar tiga perempat lingkaran penuh searah jarum jam (atau 90 derajat berlawanan arah jarum jam). Orientasi ini sering mengembalikan tata letak potret asli setelah transformasi sebelumnya, dan biasanya digunakan ketika gambar diambil dalam mode lanskap tetapi perlu ditampilkan dalam potret. Hasilnya adalah visual dengan orientasi yang benar tanpa kehilangan kualitas.

## Mengapa menggunakan Aspose.PSD untuk tugas ini?

Aspose.PSD mendukung **lebih dari 50 format input dan output**—termasuk PSD, JPEG, PNG, BMP, GIF, dan TIFF—dan dapat memproses file hingga **2 GB** tanpa memuat seluruh dokumen ke memori. API ini bekerja pada runtime Java apa pun (JDK 8+), tidak memerlukan instalasi Photoshop native, dan menyediakan satu panggilan `rotateFlip` yang menangani rotasi dan pembalikan dalam satu langkah.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

- **Aspose.PSD for Java** terpasang. Anda dapat mengunduhnya dan melihat **referensi API lengkap** [full API reference](https://reference.aspose.com/psd/java/).  
- Lingkungan pengembangan Java (JDK 8 atau lebih tinggi).  
- File PSD contoh yang ingin Anda putar. Perbarui variabel `sourceFile` dalam kode dengan jalur yang benar ke file Anda.  

## Mengimpor paket

Kelas `Image`, `RotateFlipType`, dan `JpegOptions` diperlukan untuk memuat, mentransformasi, dan menyimpan file.

`Image` adalah kelas inti yang mewakili dokumen PSD dalam memori.  
`RotateFlipType` mendefinisikan operasi rotasi dan pembalikan yang didukung.  
`JpegOptions` mengonfigurasi pengaturan output JPEG seperti kualitas.

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Cara mengonversi PSD ke JPEG setelah memutar?

Muat PSD sumber, terapkan rotasi 270 derajat, dan segera simpan sebagai JPEG. Alur tiga langkah ini selesai dalam kurang dari satu detik untuk gambar 10 MP tipikal pada CPU modern, menjadikannya ideal untuk pekerjaan batch berkapasitas tinggi. Dengan memproses hanya data gambar yang diperlukan, konsumsi memori tetap rendah, dan JPEG yang dihasilkan mempertahankan fidelitas visual sambil mengurangi ukuran file.

### Langkah 1: Muat file PSD

`Image` adalah kelas inti Aspose.PSD yang mewakili satu dokumen PSD dalam memori. Menginstansiasinya hanya membaca informasi header, sehingga penggunaan memori tetap rendah.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Langkah 2: Putar gambar 270 derajat

`rotateFlip` melakukan rotasi yang ditentukan dan pembalikan opsional pada gambar. `RotateFlipType.Rotate270FlipNone` memutar kanvas 270 derajat searah jarum jam sementara orientasi gambar tetap tidak berubah.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Pro tip:** Jika Anda juga perlu membalik gambar secara horizontal atau vertikal, pilih `RotateFlipType` yang berbeda seperti `Rotate90FlipX` atau `Rotate180FlipY`.

### Langkah 3: Konversi PSD ke JPEG dan simpan

`JpegOptions` mendefinisikan parameter khusus JPEG seperti kualitas kompresi. Metode `save` menulis gambar yang telah diubah ke disk dalam format yang diinginkan.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

File `RotatedImage_out.jpg` kini berisi konten PSD asli yang diputar 270 derajat dan disimpan sebagai JPEG.

## Mengapa ini penting bagi pengembang

Mampu **membalik gambar** dan **memutar lapisan PSD** secara programatik menghilangkan kebutuhan akan lisensi perangkat lunak desktop yang mahal dan memungkinkan pipeline yang sepenuhnya otomatis. Aspose.PSD memproses dokumen multi‑halaman dalam kurang dari 2 detik pada server tipikal, dan desainnya yang efisien memori berarti Anda dapat menjalankan ribuan konversi secara paralel tanpa menimbulkan tekanan GC.

## Masalah umum dan solusi

| Masalah | Solusi |
|-------|----------|
| **Image appears upside‑down** | Verifikasi Anda menggunakan `Rotate270FlipNone`. Untuk rotasi 90 derajat searah jarum jam gunakan `Rotate90FlipNone`. |
| **Output file is corrupted** | Pastikan folder tujuan ada dan Anda memiliki izin menulis. |
| **License exception** | Instal lisensi Aspose.PSD sementara atau permanen sebelum memuat gambar di produksi. |

## Pertanyaan yang sering diajukan

**Q: Apakah Aspose.PSD kompatibel dengan berbagai format gambar?**  
A: Ya, Aspose.PSD mendukung PSD, JPEG, PNG, BMP, GIF, TIFF, dan banyak format raster lainnya.

**Q: Bisakah saya menerapkan rotasi khusus, bukan hanya pembalikan yang telah ditentukan?**  
A: Tentu! Meskipun `RotateFlipType` menyediakan sudut umum, Anda dapat menautkan beberapa panggilan atau menggunakan matriks transformasi untuk sudut arbitrer.

**Q: Bagaimana cara mengonversi PSD yang diputar ke format lain, seperti PNG?**  
A: Ganti `JpegOptions` dengan `PngOptions` (atau kelas opsi yang sesuai) dalam metode `save`.

**Q: Di mana saya dapat menemukan dukungan atau bantuan tambahan?**  
A: Untuk bantuan komunitas, kunjungi [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34). Anda juga dapat menelusuri diskusi di Aspose.PSD Forum untuk contoh lebih lanjut.

**Q: Apakah tersedia uji coba gratis?**  
A: Ya, Anda dapat menjelajahi Aspose.PSD dengan [free trial](https://releases.aspose.com/).

**Q: Bagaimana cara mendapatkan lisensi sementara?**  
A: Jika Anda memerlukan lisensi sementara, Anda dapat memperolehnya melalui halaman **temporary license**: [temporary license](https://purchase.aspose.com/temporary-license/).

**Terakhir Diperbarui:** 2026-12-06  
**Diuji Dengan:** Aspose.PSD for Java 24.12  
**Penulis:** Aspose  

## Tutorial terkait

- [Mengonversi PSD ke Format Gambar Raster dengan Aspose.PSD untuk Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Mengonversi PSD ke PNG dan Memutar Lapisan dalam File PSD menggunakan Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Cara Memutar Gambar di Java dengan Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}