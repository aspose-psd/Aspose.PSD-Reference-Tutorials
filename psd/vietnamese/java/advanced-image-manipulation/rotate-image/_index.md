---
date: 2026-12-06
description: Tìm hiểu cách lật ảnh và chuyển đổi PSD sang JPEG bằng Aspose.PSD cho
  Java. Hướng dẫn chi tiết này cũng chỉ cách xoay lớp PSD mà không cần Photoshop.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Xoay ảnh 270 độ
og_description: Tìm hiểu cách lật ảnh và chuyển đổi PSD sang JPEG bằng Aspose.PSD
  cho Java. Hướng dẫn chi tiết này cũng chỉ cách xoay lớp PSD mà không cần Photoshop.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Cách lật ảnh và chuyển đổi PSD sang JPEG bằng Aspose.PSD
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
title: Cách lật ảnh và chuyển đổi PSD sang JPEG bằng Aspose.PSD
url: /vi/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách lật ảnh và chuyển đổi PSD sang JPEG bằng Aspose.PSD

## Giới thiệu

Trong **hướng dẫn xử lý ảnh Java** này, bạn sẽ học cách **lật ảnh** trong khi chuyển đổi tệp PSD sang JPEG và xoay canvas 270 độ. Cho dù bạn đang xây dựng một pipeline xử lý hàng loạt, một trình chỉnh sửa dựa trên web, hoặc một tiện ích desktop, thư viện cho phép bạn thao tác các lớp PSD mà không cần Photoshop. Bạn cũng sẽ thấy cách **xoay các lớp PSD** và thực hiện một thao tác **lật ảnh Java** trong một lần gọi.

## Câu trả lời nhanh
- **Thư viện nào xử lý việc xoay?** Aspose.PSD for Java  
- **Góc xoay mà ví dụ sử dụng là gì?** 270 degrees  
- **Tôi có thể lật ảnh không?** Có – sử dụng `RotateFlipType` options như `Rotate90FlipX`  
- **Làm thế nào để lưu kết quả?** Trong ví dụ, chúng tôi lưu dưới dạng JPEG bằng cách sử dụng `JpegOptions`  
- **Tôi có cần giấy phép cho môi trường sản xuất không?** Cần có giấy phép Aspose.PSD hợp lệ cho việc sử dụng thương mại  
- **Dùng thử miễn phí:** [free trial](https://releases.aspose.com/)  

## “rotate image 270 degrees” là gì?

Việc xoay một hình ảnh 270 độ có nghĩa là quay bức ảnh ba phần tư vòng tròn đầy theo chiều kim đồng hồ (hoặc 90 độ ngược chiều kim đồng hồ). Hướng này thường khôi phục bố cục dọc gốc sau các biến đổi trước đó, và thường được sử dụng khi ảnh được chụp ở chế độ ngang nhưng cần hiển thị ở chế độ dọc. Kết quả là một hình ảnh được định hướng đúng mà không mất chất lượng.

## Tại sao nên sử dụng Aspose.PSD cho nhiệm vụ này?

Aspose.PSD hỗ trợ **hơn 50 định dạng đầu vào và đầu ra** — bao gồm PSD, JPEG, PNG, BMP, GIF và TIFF — và có thể xử lý các tệp lên tới **2 GB** mà không cần tải toàn bộ tài liệu vào bộ nhớ. API hoạt động trên bất kỳ môi trường Java nào (JDK 8+), không yêu cầu cài đặt Photoshop gốc, và cung cấp một lệnh `rotateFlip` duy nhất để xử lý cả việc xoay và lật trong một bước.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

- **Thư viện Aspose.PSD for Java** đã được cài đặt. Bạn có thể tải xuống và xem **tài liệu API đầy đủ** [full API reference](https://reference.aspose.com/psd/java/).  
- Môi trường phát triển Java (JDK 8 trở lên).  
- Một tệp PSD mẫu mà bạn muốn xoay. Cập nhật biến `sourceFile` trong mã với đường dẫn đúng tới tệp của bạn.  

## Nhập các gói

The `Image`, `RotateFlipType`, và `JpegOptions` là các lớp cần thiết để tải, biến đổi và lưu tệp.

`Image` là lớp cốt lõi đại diện cho tài liệu PSD trong bộ nhớ.  
`RotateFlipType` liệt kê các thao tác xoay và lật được hỗ trợ.  
`JpegOptions` cấu hình các thiết lập đầu ra JPEG như chất lượng.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Cách chuyển đổi PSD sang JPEG sau khi xoay?

Tải PSD nguồn, áp dụng xoay 270 độ, và ngay lập tức lưu nó dưới dạng JPEG. Quy trình ba bước này chạy dưới một giây cho các ảnh 10 MP điển hình trên CPU hiện đại, làm cho nó lý tưởng cho các công việc batch có lưu lượng cao. Bằng cách chỉ xử lý dữ liệu ảnh cần thiết, mức tiêu thụ bộ nhớ vẫn thấp, và JPEG kết quả giữ được độ trung thực hình ảnh trong khi giảm kích thước tệp.

### Bước 1: Tải tệp PSD

`Image` là lớp cốt lõi của Aspose.PSD đại diện cho một tài liệu PSD duy nhất trong bộ nhớ. Khi khởi tạo, nó chỉ đọc thông tin tiêu đề, giữ mức sử dụng bộ nhớ thấp.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Bước 2: Xoay ảnh 270 độ

`rotateFlip` thực hiện việc xoay đã chỉ định và tùy chọn lật trên ảnh. `RotateFlipType.Rotate270FlipNone` xoay canvas 270 độ theo chiều kim đồng hồ trong khi giữ nguyên hướng ảnh.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Mẹo chuyên nghiệp:** Nếu bạn cũng cần lật ảnh theo chiều ngang hoặc chiều dọc, chọn một `RotateFlipType` khác như `Rotate90FlipX` hoặc `Rotate180FlipY`.

### Bước 3: Chuyển đổi PSD sang JPEG và lưu

`JpegOptions` định nghĩa các tham số đặc thù cho JPEG như chất lượng nén. Phương thức `save` ghi ảnh đã biến đổi ra đĩa ở định dạng mong muốn.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

Tệp `RotatedImage_out.jpg` hiện chứa nội dung PSD gốc đã được xoay 270 độ và lưu dưới dạng JPEG.

## Tại sao điều này quan trọng đối với các nhà phát triển

Việc có thể **lật ảnh** và **xoay các lớp PSD** một cách lập trình loại bỏ nhu cầu sử dụng phần mềm desktop đắt tiền và cho phép các pipeline hoàn toàn tự động. Aspose.PSD xử lý các tài liệu hàng trăm trang trong dưới 2 giây trên một máy chủ điển hình, và thiết kế tiết kiệm bộ nhớ cho phép bạn chạy hàng ngàn chuyển đổi song song mà không gặp áp lực GC.

## Các vấn đề thường gặp và giải pháp

| Vấn đề | Giải pháp |
|-------|----------|
| **Hình ảnh xuất hiện ngược** | Xác nhận bạn đã sử dụng `Rotate270FlipNone`. Đối với xoay 90 độ theo chiều kim đồng hồ, hãy dùng `Rotate90FlipNone`. |
| **Tệp đầu ra bị hỏng** | Đảm bảo thư mục đích tồn tại và bạn có quyền ghi. |
| **Lỗi giấy phép** | Cài đặt giấy phép Aspose.PSD tạm thời hoặc vĩnh viễn trước khi tải ảnh trong môi trường sản xuất. |

## Câu hỏi thường gặp

**Q: Aspose.PSD có tương thích với các định dạng ảnh khác nhau không?**  
A: Có, Aspose.PSD hỗ trợ PSD, JPEG, PNG, BMP, GIF, TIFF và nhiều định dạng raster khác.

**Q: Tôi có thể áp dụng các góc xoay tùy chỉnh, không chỉ các lật đã định sẵn?**  
A: Chắc chắn! Mặc dù `RotateFlipType` cung cấp các góc thông thường, bạn có thể chuỗi nhiều lệnh hoặc sử dụng ma trận biến đổi cho các góc tùy ý.

**Q: Làm thế nào để chuyển đổi PSD đã xoay sang định dạng khác, chẳng hạn PNG?**  
A: Thay thế `JpegOptions` bằng `PngOptions` (hoặc lớp tùy chọn phù hợp) trong phương thức `save`.

**Q: Tôi có thể tìm hỗ trợ hoặc trợ giúp bổ sung ở đâu?**  
A: Để nhận trợ giúp cộng đồng, truy cập [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34). Bạn cũng có thể duyệt các thảo luận trên Aspose.PSD Forum để xem thêm ví dụ.

**Q: Có bản dùng thử miễn phí không?**  
A: Có, bạn có thể khám phá Aspose.PSD với một [free trial](https://releases.aspose.com/).

**Q: Làm sao để có được giấy phép tạm thời?**  
A: Nếu bạn cần giấy phép tạm thời, bạn có thể lấy nó qua trang **temporary license**: [temporary license](https://purchase.aspose.com/temporary-license/).

**Cập nhật lần cuối:** 2026-12-06  
**Kiểm tra với:** Aspose.PSD for Java 24.12  
**Tác giả:** Aspose  

## Các hướng dẫn liên quan

- [Chuyển đổi PSD sang các định dạng ảnh raster với Aspose.PSD cho Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Chuyển đổi PSD sang PNG và xoay các lớp trong tệp PSD bằng Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Cách xoay ảnh trong Java với Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}