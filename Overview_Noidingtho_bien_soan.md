# Overview (biên soạn từ Noidungtho.md)

Nguồn biên soạn: `Noidungtho.md` trong repo `Doannhatthien/Danhmaykhonggian`.

- Mục tiêu: bóc tách và sắp xếp lại nội dung theo 5 tiêu chí **Overview**: (1) Product, (2) Framework/Library/Sourcecode, (3) Research, (4) Dataset, (5) Metric.
- Quy ước trích dẫn:
  - Dùng dạng **(Tác giả đại diện, năm)**.
  - Khi tài liệu có nhiều tác giả, chỉ ghi **1 tác giả đại diện** (không dùng “et al.”).
  - Các dòng bắt đầu bằng **Excerpt:** được giữ như “đoạn trích” mà người tổng hợp đã lấy từ link gốc.

---

## 1) Product (Sản phẩm)

### 1.1. Hướng sản phẩm/ứng dụng hỗ trợ người khiếm thị
Các tài liệu cho thấy nhu cầu thực tế nổi bật là **nhận dạng mệnh giá tiền giấy bằng camera smartphone** nhằm hỗ trợ người khiếm thị, tránh nhầm lẫn và lừa đảo trong giao dịch.

- Excerpt: "The recognition of currency banknotes is an important task for visually impaired people... This study aims to develop an efficient system for Saudi Riyal banknote recognition using ensemb[...]" (Albattah, 2024)

Ngoài nhận dạng mệnh giá, một số hướng mở rộng tập trung vào **phát hiện tiền giả** và triển khai phản hồi cho người dùng (âm thanh/rung), hướng tới ứng dụng di động thời gian thực. (Chhabra, 2025; Navaneetha, 2022)

### 1.2. Hướng ứng dụng ngân hàng/ATM và yêu cầu công nghiệp
Một số nghiên cứu tiếp cận bài toán theo bối cảnh vận hành công nghiệp (ATM/chu trình tiền), nhấn mạnh các ràng buộc đánh giá theo yêu cầu ngân hàng trung ương và tính khả thi triển khai. (Schulte, 2019; Pham, 2018)

### 1.3. Hướng sản phẩm phát hiện tiền giả
Trong các nguồn tổng hợp, phát hiện tiền giả xuất hiện theo 2 nhóm chính:
- Dựa trên ảnh RGB (camera thường) kết hợp tiền xử lý và CNN/transfer learning. (Phong, 2022; Yildiz, 2020)
- Kết hợp dữ liệu đặc thù (UV/IR) để tăng khả năng phân biệt đặc trưng bảo an. (Chhabra, 2025; Kim, 2020)

---

## 2) Framework / Library / Sourcecode

### 2.1. Framework triển khai
- **TensorFlow Lite**: được ghi nhận dùng cho suy diễn trên di động với thời gian suy diễn trung bình ~0.3 giây. (Albattah, 2024)
- **Client–Server + Flask API**: mẫu triển khai dịch vụ xử lý ảnh (dù ở bài toán giấy tờ tùy thân), có thể tham chiếu cho hệ thống nhận dạng tiền: client gửi ảnh base64, server trả JSON. (Viên, 2022)
- **Docker/Kubernetes**: được nhắc trong bối cảnh điều phối microservices cho xử lý dữ liệu IoT/stream (liên quan gián tiếp đến xử lý ảnh thời gian thực). (Hasan, 2022)

### 2.2. Library/kiến trúc mô hình thường dùng
- **Classification**:
  - Ensemble CNN: MobileNetV2, EfficientNetB0, DenseNet121 (majority voting). (Albattah, 2024)
  - AlexNet/VGG16/VGG19 fine-tune (banknotes). (Deb, 2020)
  - ResNet/GoogleNet/Inception-ResNet-v2 cho phân loại thật/giả trong pipeline hai giai đoạn. (Phong, 2022)
- **Detection**:
  - Faster R-CNN (ResNet-50/VGG16) để định vị tờ tiền trong ảnh phức tạp. (Deb, 2020)
  - YOLOv3 để phát hiện/cắt vùng tờ tiền trong pipeline đa quốc gia. (Phong, 2022)
  - YOLOv4 cho bài toán phát hiện/cắt giấy tờ (tham chiếu triển khai). (Viên, 2022)
  - YOLO (v8/v9/v10) cho hệ nhận dạng tiền Ai Cập. (Ghanem, 2025)

### 2.3. Sourcecode/API công khai
- Có ghi nhận “mô hình CNN đã huấn luyện và thuật toán được công khai để so sánh công bằng”, nhưng nội dung thô chưa cung cấp URL cụ thể. (Phong, 2022)

---

## 3) Research (Nghiên cứu)

### 3.1. Hướng A — Ensemble CNN cho nhận dạng mệnh giá (mobile-first)
- Excerpt: "The proposed system uses an ensemble of three CNN models: MobileNetV2, EfficientNetB0, and DenseNet121. The final prediction is determined by majority voting... Data augmentation techniq[...]" (Albattah, 2024)

Các kỹ thuật tăng cường dữ liệu (xoay, lật, thay đổi độ sáng) được dùng để tăng độ bền vững trước biến dạng/noise/điều kiện chụp không lý tưởng. (Albattah, 2024)

### 3.2. Hướng B — Hybrid detection + classification cho ảnh nền rối/nhiều tờ
Pipeline tổng quát:
- Ảnh đầu vào → phát hiện tiền giấy → cắt vùng tiền giấy → phân loại mệnh giá → trả kết quả. (Deb, 2020)

Thành phần chính:
- Detection: Faster R-CNN (ResNet-50/VGG16). (Deb, 2020)
- Classification: hybrid CNN (AlexNet/VGG) + fusion (majority voting/average probability). (Deb, 2020)

### 3.3. Hướng C — Phát hiện tiền giả
- Dùng CNN tùy chỉnh cho phát hiện tiền giả thời gian thực trên camera. (Navaneetha, 2022)
- Mô hình hai giai đoạn dùng YOLO-NAS và ảnh UV, hướng tới hỗ trợ người khiếm thị. (Chhabra, 2025)
- Pipeline hai giai đoạn đa quốc gia: YOLOv3 detection + CNN classification, có tiền xử lý retinex/MSRCR để giảm ảnh hưởng chiếu sáng. (Phong, 2022)

### 3.4. Hướng D — Đánh giá độ phù hợp/hư hỏng (fitness / quality)
- Pipeline 3 giai đoạn dùng YOLOv3 để phát hiện/cắt, CNN để phân loại loại tiền, rồi CNN kết hợp đặc trưng phản xạ khả kiến và truyền qua hồng ngoại để phân loại “fitness”. (Kim, 2020)

---

## 4) Dataset (Cơ sở dữ liệu)

### 4.1. Dataset Saudi Riyal (ảnh smartphone)
- Excerpt: "A custom dataset of 6000 images was created for six Saudi Riyal denominations (1, 5, 10, 50, 100, 500 SAR), captured using smartphone cameras under various conditions." (Albattah, 2024)
- Chia tập: 80% train, 10% validation, 10% test. (Albattah, 2024)

### 4.2. Dataset VNBanknote (tự thu thập cho VND)
- 8 mệnh giá VND (polymer/cotton), ảnh chụp điện thoại đa góc/ánh sáng/nền phức tạp; có nhãn cho detection (bounding box). (Deb, 2020)
- Quy mô: hàng nghìn ảnh; classification 4000+ và có ảnh annotated cho detection; 80% train, 20% test. (Deb, 2020)

### 4.3. Dataset Kaggle cho thật/giả (Rupee)
- Dataset 3,753 ảnh tiền Rupee Ấn Độ thật và giả từ Kaggle. (Saraswathi, 2025)

### 4.4. Dataset liên quan chống gian lận giấy tờ (tham chiếu)
- DLC-2021: 1424 video clips, gồm nhiều loại “tài liệu gốc/copy/recapture”, phục vụ baseline cho các bài toán chống recapture/photocopy/lamination. (Polevoy, 2022)

---

## 5) Metric (Đo lường)

### 5.1. Metric cho classification
- Accuracy, Precision, Recall, F1-score là các chỉ số thường dùng.
- Excerpt: "The ensemble model achieved an accuracy of 99.5%, precision of 99.6%, recall of 99.5%, and F1-score of 99.5%..." (Albattah, 2024)

### 5.2. Metric cho detection
- mAP là chỉ số phổ biến để đánh giá detector.
- Với YOLO cho tiền Ai Cập, các chỉ số gồm precision/recall/F1-score và mAP@0.5, mAP@0.5:0.95. (Ghanem, 2025)

### 5.3. Metric cho thời gian thực
- Inference time/latency để chứng minh khả năng chạy real-time trên mobile/GPU.
- Nội dung thô ghi nhận inference time trung bình 0.3 giây trên mobile (TensorFlow Lite). (Albattah, 2024)

---

## Gợi ý chương “Discuss/Other” (gộp khi ít dữ liệu)

Nếu cần gộp các nội dung liên quan gián tiếp:
- Xử lý dữ liệu phân tán/điều phối microservices cho luồng ảnh IoT (edge–fog–cloud) để giảm độ trễ. (Hasan, 2022)
- Đánh giá chất lượng ảnh tài liệu và chống recapture (hữu ích khi mở rộng chống gian lận). (Shemiakina, 2021; Polevoy, 2022)
