# HỆ THỐNG NHẬN DẠNG TỰ ĐỘNG TIỀN GIẤY SỬ DỤNG TRÍ TUỆ NHÂN TẠO (AI)

> Ghi chú: File này được tổ chức lại theo **khung Overview 5 tiêu chí** (Product / Framework-Library-Source / Research / Dataset / Metric) + **Discussion/Other**.
> Nội dung được tổng hợp *từ các ghi chú thô* trong file trước; khi viết báo cáo chính thức, bạn cần thay phần “tóm lược” bằng **trích dẫn nguyên văn + citation theo link/DOI** tương ứng.

---

## 0. Danh mục nguồn (đã xuất hiện trong file thô)

- Albattah et al. (2024) – Saudi riyal currency recognition using ensemble deep learning models for mobile applications (Applied Sciences) – *ensemble MobileNetV2 + EfficientNetB0 + DenseNet121, TensorFlow Lite*.
- Deb & Deb (2020) – Indian currency note recognition using image processing and deep neural networks (Procedia Computer Science) – *Faster R-CNN + hybrid CNN; có ghi chú về “VNBanknote”*.
- Jadhav et al. (2019) – Currency identification and forged banknote detection using deep learning – *CNN, nhận dạng mệnh giá + phát hiện giả*.
- Viên et al. (2022) – Hệ thống eKYC trích xuất thông tin giấy tờ (YOLOv4 + OCR VietOCR/Tesseract + Flask) – *liên quan pipeline detection + OCR có thể tái sử dụng tư duy hệ thống*.
- Phan & Lâm (2025) – Ứng dụng VGG16 và YOLOv10/YOLOv11 trong phân loại và nhận diện đối tượng – *hybrid classification + detection*.
- Polevoy et al. (2022) – Document Liveness Challenge Dataset (DLC-2021) – *dataset video; liveness/recapture/copy*.
- Schulte et al. (2019) – Feasibility study (arXiv) – *Inception-v3; yêu cầu ngân hàng trung ương; “class 0” reject*.
- Alejo et al. (2023) – Philippine banknote counterfeit detection (domain adaptive deep learning).
- Ashna & Momand (2023) – Afghan fake banknotes (arXiv) – *pipeline tiền xử lý/ML*.
- Kim & Lee (2020, Sensors) – *visible reflection + IR transmission; YOLOv3 + CNN; fitness classification đa quốc gia*.
- Kim et al. (2020, IEEE ICCE) – *three-stage detection; Faster R-CNN + geometry + ResNet; hỗ trợ người khiếm thị*.
- Ghanem et al. (2025, Scientific Reports) – *YOLOv8/v9/v10; dataset 2,000 ảnh; metric mAP/F1*.
- Saraswathi et al. (2025) – Kaggle fake/genuine INR dataset 3,753 ảnh.
- Navaneetha et al. (2022) – real-time fake currency detection using CNN.
- Varalakshmi et al. (2025) – survey/overview về fake currency + mô tả cảm biến UV/IR/magnetic.
- Linkon et al. (2020) – lightweight CNN + transfer learning (Bangla) + dùng dataset Kaggle.
- Sasikala (2023) – DeepCyberDetect (GAN-CNN-RNN + optimization).
- Yildiz et al. (2020) – counterfeit detection Bosnia (transfer learning; augmentation; AlexNet fine-tune).
- Yusuf et al. (2025) – systematic review counterfeit detection.
- Pham et al. (2018) – banknote fitness classification (visible-light line sensor).
- Tijjani et al. (2024) – Naira classification comparison (arXiv).
- Shemiakina et al. (2021) – image quality assessment for OCR on projectively distorted documents.
- Ovi et al. (2025) – quantitative currency evaluation (denomination + fitness + counterfeit); UCDI; 82k images.
- Oluwafemi & Adebiyi (2021) – Nigerian currency recognition (CNN; 95–98% ghi chú).
- Phong et al. (2022) – cross-dataset fake banknotes detection (YOLOv3 + CNN + retinex; code công khai).
- Chhabra & Goyal (2025) – YOLO-NAS + UV imaging counterfeit detection.
- Pannala et al. (2024) – in-depth exploration of deep learning for counterfeit detection.

> **Yêu cầu 30+ bài:** Danh sách trên đã vượt 30 mục nếu bạn tách riêng từng paper theo đúng trích dẫn. Tuy nhiên, nhiều mục trong file thô đang thiếu DOI/link đầy đủ; cần bổ sung để hợp lệ làm “tài liệu tham khảo”.

---

## 1. Product (Sản phẩm/hệ thống thương mại)

### 1.1 Nhóm sản phẩm mục tiêu
- **Máy đếm tiền / máy phân loại tiền** trong ngân hàng, kho quỹ.
- **ATM / máy nạp tiền (cash recycler)** cần phân loại, phát hiện tiền không hợp lệ.
- **Máy bán hàng tự động / kiosk tự phục vụ** cần nhận dạng mệnh giá nhanh.
- **Ứng dụng hỗ trợ người khiếm thị**: nhận dạng tiền qua camera smartphone.

### 1.2 Bằng chứng “ai đã làm” (từ nguồn học thuật có mô tả bối cảnh sản phẩm)
- Nhiều nghiên cứu định hướng ứng dụng **mobile hỗ trợ người khiếm thị** (Albattah et al., 2024; Jadhav et al., 2019; Kim et al., 2020; Ghanem et al., 2025).
- Một số nghiên cứu nhấn mạnh bối cảnh **yêu cầu ngân hàng trung ương/ATM** (Schulte et al., 2019).

> TODO (để đạt tiêu chí Product đúng yêu cầu giảng viên): bổ sung **nguồn thị trường** (website hãng máy đếm tiền/ATM) để trả lời “ai làm, ở đâu, sản phẩm gì”, vì các paper chủ yếu là học thuật.

---

## 2. Framework / Library / Source code

### 2.1 Framework & môi trường huấn luyện/triển khai được nhắc trong nguồn
- **TensorFlow Lite**: dùng triển khai mobile (Albattah et al., 2024).
- **Darknet + CUDA/cuDNN (Ubuntu)**: huấn luyện YOLOv4 (Viên et al., 2022).
- **Flask + RESTful API**: triển khai client-server (Viên et al., 2022).

### 2.2 Library/Tool liên quan gán nhãn, OCR
- **LabelImg**: gán nhãn bounding boxes (Viên et al., 2022).
- **VietOCR (Transformer OCR)** và **Tesseract**: trích xuất văn bản giấy tờ (Viên et al., 2022).

### 2.3 Source code / công khai mô hình
- Một số nghiên cứu ghi chú **công khai mô hình/thuật toán** để so sánh công bằng (Phong et al., 2022).

> TODO: Bổ sung link chính thức của các framework/library (TensorFlow Lite, Darknet, LabelImg, VietOCR, Tesseract) và ghi rõ license/miễn phí.

---

## 3. Research (Tổng quan nghiên cứu)

### 3.1 Phân nhóm hướng tiếp cận (taxonomy)

#### (A) Phân loại mệnh giá (Denomination recognition) bằng CNN/transfer learning
- Ensemble CNN cho mobile: MobileNetV2 + EfficientNetB0 + DenseNet121, majority voting (Albattah et al., 2024).
- So sánh nhiều backbone (EfficientNetB0, InceptionV3, MobileNetV2, ResNet50, VGG16) cho Naira (Tijjani et al., 2024).
- Ứng dụng CNN tùy chỉnh cho nhận dạng tiền Nigeria (Oluwafemi & Adebiyi, 2021).

#### (B) Pipeline “Detection → Crop → Classification” (hybrid)
- Faster R-CNN phát hiện tờ tiền + hybrid CNN phân loại (Deb & Deb, 2020).
- Faster R-CNN + ràng buộc hình học + ResNet phân loại tiền/coin (Kim et al., 2020).
- YOLO (v8/v9/v10) cho nhận dạng tiền Ai Cập thời gian thực (Ghanem et al., 2025).
- YOLOv4 detection giấy tờ + OCR (VietOCR/Tesseract) (Viên et al., 2022) – mô hình hệ thống tương tự có thể tham khảo khi xây dựng pipeline tiền giấy.

#### (C) Phát hiện tiền giả (Counterfeit / Genuine vs Fake)
- Nhận dạng mệnh giá + phát hiện giả bằng CNN (Jadhav et al., 2019).
- Fake banknotes dùng Kaggle labeled dataset (Saraswathi et al., 2025).
- Transfer learning phát hiện tiền giả (Yildiz et al., 2020).
- Phát hiện tiền giả đa quốc gia, đánh giá chéo dataset; YOLOv3 + CNN + retinex (Phong et al., 2022).
- YOLO-NAS + UV imaging (Chhabra & Goyal, 2025).

#### (D) Banknote fitness / chất lượng sử dụng (fit/unfit)
- Visible reflection + IR transmission, 3-stage (YOLOv3 + CNN + fusion) cho KRW/USD/INR (Kim & Lee, 2020).
- Visible-light 1D line sensor cho banknote fitness (Pham et al., 2018).

#### (E) Nghiên cứu định hướng “yêu cầu hệ thống” (ATM/central bank)
- Feasibility theo yêu cầu ngân hàng trung ương; “class 0 / reject option” (Schulte et al., 2019).

#### (F) Tổng quan hệ thống (survey/review)
- Systematic review về counterfeit detection (Yusuf et al., 2025).
- Bài tổng quan/khảo sát kỹ thuật phát hiện tiền giả (Pannala et al., 2024; Varalakshmi et al., 2025).

### 3.2 Những yếu tố kỹ thuật lặp lại trong nhiều nghiên cứu
- **Data augmentation** (xoay/lật/thay đổi sáng/noise) để tăng robust (Albattah et al., 2024; Deb & Deb, 2020; Yildiz et al., 2020; Kim & Lee, 2020).
- **Thiết kế hướng mobile/real-time** (Albattah et al., 2024; Ghanem et al., 2025; Kim et al., 2020).

---

## 4. Dataset (Tổng quan dữ liệu)

### 4.1 Dataset theo từng nhóm bài toán

#### (A) Denomination datasets (ảnh)
- Saudi Riyal: 6,000 ảnh, 6 mệnh giá, chụp smartphone, nhiều điều kiện (Albattah et al., 2024).
- “VNBanknote” (ghi chú trong Deb & Deb, 2020): 8 mệnh giá VND; ảnh smartphone; có phần annotated cho detection.
- Naira: 1,808 ảnh (Tijjani et al., 2024).
- Egyptian banknotes: 2,000 ảnh, Kaggle AI 2021 (Ghanem et al., 2025).

#### (B) Counterfeit datasets
- INR real/fake: 3,753 ảnh từ Kaggle (Saraswathi et al., 2025).
- Bosnia dataset: 189 tờ, sau augmentation thành 3360 real + 2412 fake (Yildiz et al., 2020).
- Multinational fake dataset (USD, EUR, KRW, JOD) tự thu thập (Phong et al., 2022).

#### (C) Document liveness / anti-spoof datasets (video)
- DLC-2021: 1,424 video; 10 loại document; 4 kiểu (original / color copy / gray copy / recapture) (Polevoy et al., 2022).

#### (D) Multi-modal datasets (visible + IR/UV)
- Visible + IR transmission cho KRW/USD/INR (Kim & Lee, 2020).
- Visible + UV cho Indian/Thai banknotes (Chhabra & Goyal, 2025).

### 4.2 Gợi ý chuẩn hóa mô tả dataset trong báo cáo
Mỗi dataset nên ghi: (1) người tạo + năm, (2) số lớp, (3) số mẫu, (4) điều kiện chụp, (5) split, (6) công khai/giấy phép.

---

## 5. Metric (Chỉ số & giao thức đánh giá)

### 5.1 Metrics cho classification
- Accuracy, Precision, Recall, F1-score (Albattah et al., 2024).
- So sánh backbone theo accuracy (Tijjani et al., 2024).

### 5.2 Metrics cho detection
- mAP (Deb & Deb, 2020; Ghanem et al., 2025).

### 5.3 Metrics cho mobile/real-time
- Inference time (Albattah et al., 2024; Jadhav et al., 2019; Viên et al., 2022; Ghanem et al., 2025).

### 5.4 Giao thức chia dữ liệu (split)
- 80/10/10 (Albattah et al., 2024).
- 70/15/15 (Jadhav et al., 2019).
- 80/20 (Deb & Deb, 2020 ghi chú).

---

## 6. Discussion / Other (gộp phần ít dữ liệu + khoảng trống nghiên cứu)

### 6.1 Khoảng trống thường gặp
- Thiếu **dataset công khai, đa dạng** cho một số quốc gia (ví dụ ghi chú “thiếu dữ liệu VND nên phải tự thu thập” trong Deb & Deb, 2020).
- Bài toán **tiền polymer phản xạ** và điều kiện ánh sáng phức tạp vẫn là thách thức (Deb & Deb, 2020 ghi chú).
- **Cross-dataset generalization** (huấn luyện ở dataset A nhưng dùng tốt cho dataset B) là mục tiêu quan trọng (Phong et al., 2022).

### 6.2 Hướng phát triển kỹ thuật (chỉ ghi khi có nguồn)
- Multi-modal (visible + IR/UV) để tăng khả năng phân biệt thật/giả hoặc fitness (Kim & Lee, 2020; Chhabra & Goyal, 2025).
- Thêm cơ chế “reject option / class 0” để xử lý ảnh ngoài phân phối hoặc mệnh giá lạ (Schulte et al., 2019).

---

## 7. Việc cần làm tiếp theo để đạt yêu cầu giảng viên (30+ bài + trích dẫn đúng link)

1) Bổ sung DOI/link đầy đủ cho các mục đang để `[...]`.
2) Với mỗi paper, trích **ít nhất 1–3 câu nguyên văn** (Excerpt) và gắn citation ngay sau đoạn đó.
3) Tạo bảng tổng hợp 30+ nghiên cứu (Paper | Bài toán | Model | Dataset | Metric | Kết quả | Hạn chế).
4) Bổ sung nguồn “Product” từ website hãng (máy đếm tiền/ATM) để hoàn thiện tiêu chí (1).
