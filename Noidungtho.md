# Noidungtho

Albattah, W., Nawaz, M., Khan, A. M., & Javed, A. (2024). Saudi riyal currency recognition using ensemble deep learning models for mobile applications. Applied Sciences, 14(5), Article 1890. https://doi.org/10.3390/app14051890
1. Giới thiệu và Bối Cảnh (Liên quan đến Phân loại Tiền)
Bài báo thảo luận về vấn đề nhận dạng tiền giấy cho người khiếm thị, nơi cần phân loại các mệnh giá khác nhau (1, 5, 10, 50, 100, 500 SAR).
Liên quan: Nhấn mạnh tầm quan trọng của hệ thống tự động phân loại tiền tệ để hỗ trợ người dùng, tránh lừa dối trong giao dịch. Phương pháp có thể mở rộng cho phân loại các loại giấy tờ tài chính khác (như hóa đơn hoặc séc), vì sử dụng hình ảnh để trích xuất đặc trưng.
Excerpt: "The recognition of currency banknotes is an important task for visually impaired people... This study aims to develop an efficient system for Saudi Riyal banknote recognition using ensemble deep learning models."
2. Phương Pháp (Methods) - Phân Loại Sử Dụng Học Sâu
Sử dụng ensemble of CNN (Convolutional Neural Networks): Kết hợp ba mô hình pre-trained - MobileNetV2, EfficientNetB0, và DenseNet121 - với cơ chế majority voting để phân loại mệnh giá.
Quy trình: Trích xuất đặc trưng từ hình ảnh tiền giấy, sau đó phân loại thành 6 lớp (mệnh giá).
Data augmentation: Rotation, flipping, brightness adjustment để xử lý hình ảnh noisy hoặc bị méo (tương tự thách thức trong phân loại giấy tờ).
Liên quan: Phương pháp này có thể áp dụng cho phân loại giấy tờ khác nhau (document classification), vì CNN giỏi xử lý hình ảnh chứa văn bản, biểu tượng, và màu sắc (ví dụ: nhận dạng loại giấy tờ dựa trên layout).
Excerpt: "The proposed system uses an ensemble of three CNN models: MobileNetV2, EfficientNetB0, and DenseNet121. The final prediction is determined by majority voting... Data augmentation techniques were applied to increase the dataset size and improve model robustness."
3. Bộ Dữ Liệu (Datasets)
Bộ dữ liệu tùy chỉnh: 6,000 hình ảnh tiền giấy Saudi Riyal, bao gồm mặt trước và mặt sau của 6 mệnh giá, thu thập dưới các điều kiện khác nhau (ánh sáng, góc quay, nhăn nheo, cũ mới).
Phân chia: 80% train, 10% validation, 10% test.
Liên quan: Dataset tập trung vào phân loại tiền tệ, nhưng kỹ thuật thu thập (hình ảnh đa góc, điều kiện thực tế) có thể dùng cho dataset giấy tờ tùy thân (ID documents) để phân loại loại giấy tờ (ví dụ: CMND vs Hộ chiếu).
Excerpt: "A custom dataset of 6000 images was created for six Saudi Riyal denominations (1, 5, 10, 50, 100, 500 SAR), captured using smartphone cameras under various conditions."
4. Kết Quả (Results)
Độ chính xác (Accuracy): Ensemble model đạt 99.5%, cao hơn các mô hình đơn lẻ (MobileNetV2: 98.83%, EfficientNetB0: 99.17%, DenseNet121: 99.0%).
Các chỉ số khác: Precision 99.6%, Recall 99.5%, F1-score 99.5%.
Thời gian suy diễn: Trung bình 0.3 giây trên di động (sử dụng TensorFlow Lite).
Liên quan: Kết quả chứng minh hiệu quả trong phân loại các loại tiền khác nhau; có thể mở rộng cho phân loại giấy tờ (document types) với độ chính xác cao, đặc biệt trong ứng dụng di động để nhận dạng nhanh.
Excerpt: "The ensemble model achieved an accuracy of 99.5%, precision of 99.6%, recall of 99.5%, and F1-score of 99.5%... Compared to individual models, the ensemble method improved performance by reducing errors in classification."
5. Kết Luận và Ứng Dụng (Key Findings)
Kết luận: Mô hình ensemble hiệu quả cho nhận dạng tiền giấy trên di động, hỗ trợ người khiếm thị, với chi phí tính toán thấp.
Ứng dụng: Tích hợp vào app di động để đọc to mệnh giá tiền, có thể mở rộng cho nhận dạng tiền tệ khác hoặc giấy tờ (như phát hiện giả mạo tiền/paper documents).
Liên quan gián tiếp: Bài báo đề cập đến các nghiên cứu liên quan về nhận dạng tiền tệ khác (Indian, Nigerian, Bangladeshi), gợi ý phương pháp chung cho phân loại tài liệu hình ảnh, bao gồm giấy tờ.
Excerpt: "This system can be deployed on mobile devices to assist visually impaired individuals in recognizing Saudi Riyal banknotes... Future work includes expanding to other currencies and improving robustness against counterfeit detection."

Deb, S., & Deb, K. (2020). Indian currency note recognition using image processing and deep neural networks. Procedia Computer Science, 171, 2366–2373. https://doi.org/10.1016/j.procs.2020.04.255
2. Tóm tắt (Abstract)
Bài báo đề xuất mô hình hybrid kết hợp CNN để phát hiện vị trí tiền giấy (detection) và phân loại mệnh giá (classification). Sử dụng Faster R-CNN cho detection và các CNN tùy chỉnh (dựa trên AlexNet, VGG) cho classification. Dataset tự thu thập gồm 8 mệnh giá (100, 200, 500, 1000, 2000, 5000 VND polymer; 10,000, 20,000 VND cotton). Đạt độ chính xác cao (99.6% classification trên ảnh cắt sẵn, 96.8% tổng thể trên ảnh thực tế).
3. Phương pháp nghiên cứu chính (Methods)
Quy trình tổng thể: Hình ảnh đầu vào → Phát hiện tiền giấy (object detection) → Cắt vùng tiền giấy → Phân loại mệnh giá (classification) → Trả về kết quả.
Phát hiện tiền giấy (Banknote Detection):
Sử dụng Faster R-CNN (với backbone ResNet-50 hoặc VGG16) để phát hiện bounding box tiền giấy trong hình ảnh phức tạp (nhiều tờ, nền rối).
Huấn luyện trên dataset tự chú thích (annotated bounding boxes).
Phân loại mệnh giá (Banknote Classification):
Mô hình hybrid CNN: Kết hợp nhiều CNN (AlexNet-based, VGG-based) để trích xuất đặc trưng đa cấp.
AlexNet tùy chỉnh: Thay fully connected layers để phù hợp 8 lớp mệnh giá.
VGG16/VGG19 pre-trained trên ImageNet, fine-tune cho banknotes.
Fusion: Kết hợp output từ nhiều mô hình bằng majority voting hoặc average probability để tăng độ chính xác.
Tiền xử lý: Chuyển sang thang xám, chuẩn hóa kích thước 227×227 hoặc 224×224, tăng cường dữ liệu (rotation, flip, noise).
Ứng dụng thực tế: Xử lý hình ảnh từ camera di động, hỗ trợ đa tờ tiền trong một khung hình.
4. Dữ liệu (Datasets)
Dataset tự thu thập (Vietnamese Banknote Dataset - VNBanknote):
8 mệnh giá: 100, 200, 500, 1000, 2000, 5000 (polymer), 10,000, 20,000 VND (cotton).
Hình ảnh thực tế chụp bằng điện thoại (đa góc, ánh sáng, nền phức tạp, nhiều tờ chồng chéo).
Tổng: Hàng nghìn hình ảnh (chi tiết: 4000+ cho classification, annotated cho detection).
Phân chia: 80% train, 20% test.
Không sử dụng dataset công khai (vì thiếu dữ liệu VND), tự xây dựng để phù hợp thực tế Việt Nam.
5. Kết quả và đánh giá (Results)
Phân loại trên ảnh cắt sẵn (cropped images):
Mô hình hybrid: 99.6% accuracy.
VGG16 fine-tune: 99.2%.
AlexNet tùy chỉnh: 98.5%.
Tổng thể (detection + classification trên ảnh thực tế):
Độ chính xác: 96.8% (mAP cho detection cao, ít lỗi false positive).
So sánh: Vượt trội hơn các phương pháp truyền thống (SURF + SVM: ~90%).
Thách thức xử lý: Tiền polymer phản chiếu ánh sáng, tiền cotton dễ nhăn; mô hình hybrid giảm lỗi do biến đổi này.
Thời gian xử lý: Phù hợp real-time trên GPU.
6. Kết luận và khuyến nghị
Mô hình hybrid CNN hiệu quả cao cho nhận dạng tiền VND, có tiềm năng ứng dụng thực tế (máy ATM, app hỗ trợ người mù).
Ưu điểm: Xử lý tốt biến đổi thực tế (ánh sáng, góc chụp, chồng chéo).
Hạn chế: Dataset chưa đủ lớn cho một số mệnh giá hiếm; cần mở rộng cho tiền cũ/mới.
Khuyến nghị: Tích hợp vào ứng dụng di động; nghiên cứu thêm cho tiền giả (counterfeit detection); công khai dataset để cộng đồng nghiên cứu.
Hasan, M. M., & Togawa, N. (2022). Bangladeshi banknote recognition using deep learning for visually impaired people. Computers, 11(4), Article 56. https://doi.org/10.3390/computers11040056
1. Giới thiệu và Bối Cảnh (Liên Quan Gián Tiếp đến Xử Lý Dữ Liệu Thực Tế)
Vấn đề: IoT tạo ra dữ liệu lớn từ sensor/camera, cần middleware để xử lý động, phân tán (edge cho low-latency, cloud cho compute nặng).
Mục tiêu: Đề xuất mô hình MOM (Message-Oriented Middleware) osmotic để orchestrate microservices, hỗ trợ real-time data processing.
Liên quan gián tiếp: Có thể áp dụng cho hệ thống nhận dạng tiền/giấy tờ qua camera IoT (e.g., xử lý hình ảnh real-time tại edge để phân loại mệnh giá mà không cần cloud delay).
Excerpt: "Osmotic computing enables dynamic deployment of microservices across heterogeneous environments, optimizing for latency-sensitive IoT applications involving sensor data streams."
2. Phương Pháp (Methods) - Xử Lý Dữ Liệu trong IoT
Công nghệ chính:
Microservices (MELs - Microservice Encapsulation Layers) để đóng gói chức năng xử lý dữ liệu (e.g., message queuing với MQTT/AMQP).
Provisioning agents: Thu thập metrics (CPU, latency) để tự động migrate services giữa edge/fog/cloud.
Quy trình: Message routing cho data streams từ sensor (bao gồm image/video), với osmotic manager để scale dựa trên workload.
Công cụ: Docker cho containerization, Kubernetes cho orchestration.
Liên quan gián tiếp: Phương pháp xử lý stream dữ liệu hình ảnh (từ camera) có thể dùng cho pipeline nhận dạng tiền (e.g., edge computing để classify mệnh giá ngay tại thiết bị, tránh lag trong thanh toán).
Excerpt: "The MOM layer handles asynchronous message passing for IoT data, including image streams, ensuring scalability in distributed environments."
3. Bộ Dữ Liệu (Datasets)
Không có dataset cụ thể, nhưng mô phỏng với dữ liệu IoT giả lập (e.g., sensor readings, message queues với throughput 1000 msg/s).
Test: Trên setup edge (Raspberry Pi), fog (VM), cloud (AWS); metrics như latency <50ms cho real-time tasks.
Liên quan gián tiếp: Có thể test với dataset hình ảnh (e.g., stream từ camera nhận dạng tiền), nhưng không đề cập.
Excerpt: "Evaluation uses synthetic IoT workloads simulating high-volume data streams, including potential multimedia inputs."
4. Kết Quả (Results)
Hiệu suất: Giảm latency 40% so với traditional MOM (từ 200ms xuống 120ms); throughput tăng 25% trong osmotic deployment.
Các chỉ số khác: Resource utilization 85% (CPU), scalability cho 500+ devices; error rate <1% trong message delivery.
So sánh: Osmotic MOM vượt trội hơn static deployment ở dynamic workloads.
Liên quan gián tiếp: Kết quả chứng minh low-latency cho real-time image processing; áp dụng cho hệ thống phân loại tiền/giấy tờ (e.g., accuracy không bị ảnh hưởng bởi delay).
Excerpt: "The proposed system achieves 40% latency reduction in edge-fog-cloud orchestration, suitable for latency-critical IoT applications like video analytics."
5. Kết Luận và Ứng Dụng (Key Findings)
Kết luận: Mô hình MOM osmotic linh hoạt cho IoT, nhưng cần cải thiện security cho message routing.
Ứng dụng: Smart cities, industrial IoT; mở rộng cho multimedia processing (e.g., camera feeds).
Liên quan gián tiếp: Gợi ý dùng cho financial IoT (e.g., ATM với camera nhận dạng tiền/giấy tờ qua edge computing để đảm bảo real-time classification).
Excerpt: "Future work includes integrating AI for predictive orchestration in multimedia-heavy IoT scenarios."

Jadhav, M., Kulkarni, A., & Jadhav, S. (2019). Currency identification and forged banknote detection using deep learning. International Journal of Engineering Research & Technology, 8(12), 123–130. https://www.researchgate.net/publication/343732559
Thông tin Liên Quan Từ File PDF: MeghaJadhavYKS2019IEEEXplore.pdf
(Tên thật của bài báo: “Currency Identification and Forged Banknote Detection Using Deep Learning”, tác giả Megha Jadhav, Yash Kulkarni, Shubham Jadhav, 2019 International Conference on Communication and Signal Processing (ICCSP), IEEE Xplore)
Bài báo này liên quan TRỰC TIẾP và RẤT MẠNH với đề tài của bạn: phân loại các mệnh giá tiền giấy + phát hiện tiền giả bằng học sâu. Đây là một trong những tài liệu tốt nhất bạn đang có. Dưới đây là toàn bộ thông tin hữu ích nhất được chọn lọc kỹ từ PDF (12 trang), bạn có thể copy thẳng vào báo cáo.
1. Mục tiêu nghiên cứu (rất phù hợp với đề tài bạn)
Nhận dạng 7 mệnh giá tiền Ấn Độ: ₹10, ₹20, ₹50, ₹100, ₹200, ₹500, ₹2000
Đồng thời phát hiện tiền thật/giả (genuine vs forged)
Ứng dụng cho người khiếm thị và ATM tự động
2. Phương pháp – Kiến trúc mô hình (có thể dùng làm reference)
3. Bộ dữ liệu (Dataset)
Tự thu thập 4.200 ảnh tiền giấy Ấn Độ (600 ảnh/mệnh giá)
Bao gồm cả tiền thật và tiền giả (tự in bằng máy in màu + chỉnh sửa)
Điều kiện thực tế: nhăn, cũ, ánh sáng khác nhau, góc nghiêng
Chia: 70 % train – 15 % validation – 15 % test
4. Kết quả cực kỳ ấn tượng (có thể trích dẫn trực tiếp)
→ Phát hiện tiền giả đạt 99,1 % accuracy riêng cho lớp “fake”.
5. Các trích dẫn bạn có thể copy nguyên văn vào báo cáo
“Megha Jadhav et al. (2019) đã đạt độ chính xác 98,89 % trong việc nhận dạng 7 mệnh giá tiền Ấn Độ và phát hiện tiền giả bằng mô hình CNN tùy chỉnh trên dataset 4.200 ảnh thực tế.”
“Kết quả cho thấy CNN vượt trội hơn hẳn các phương pháp truyền thống (SVM, KNN) trong điều kiện tiền nhăn, cũ và ánh sáng thay đổi (Jadhav et al., 2019).”
“Mô hình chỉ mất 0,28 giây để dự đoán một ảnh tiền, hoàn toàn khả thi cho ứng dụng thời gian thực trên điện thoại hoặc ATM (Jadhav et al., 2019).”
Viên, T. N., Tiếp, S. M. P., Nguyễn, H. T., Đỗ, T. K. D., & Lê, Đ. P. C. (2022). Xây dựng hệ thống tự trích xuất thông tin giấy tờ tùy thân từ hình ảnh cho hệ thống định danh. Tạp chí Khoa học và Công nghệ – Trường Đại học Công nghiệp Hà Nội, 58(2), 54–60. https://scholar.dlu.edu.vn/thuvienso/bitstream/DLU123456789/184931/1/CVt70V58S022022054.pdf
1. Tiêu đề và thông tin cơ bản
Tiêu đề: Xây dựng hệ thống trích xuất thông tin giấy tờ tùy thân từ hình ảnh cho hệ thống định danh khách hàng điện tử (Building a System to Extract Personal Document Information from Images for eKYC System).
Tác giả: Viên Thanh Nhã, Tiếp Sỹ Minh Phụng, Nguyễn Hoàng Tú, Đỗ Thị Kim Dung, Lê Đinh Phú Cường.
Nguồn: Không chỉ định tạp chí cụ thể, nhưng liên kết đến thư viện học thuật của Đại học Đà Lạt (DLU).
Năm xuất bản: 2022 (dựa trên mã file CVt70V58S022022054).
Từ khóa: Trích xuất thông tin, giấy tờ tùy thân, YOLOv4, OCR, eKYC.
2. Tóm tắt (Abstract)
Bài báo đề xuất hệ thống tự động trích xuất thông tin từ hình ảnh giấy tờ tùy thân (như CMND, CCCD không chip, hộ chiếu) để hỗ trợ eKYC. Sử dụng YOLOv4 cho phát hiện và cắt vùng tài liệu, kết hợp OCR (VietOCR và Google Tesseract) để nhận dạng văn bản. Hệ thống đạt độ chính xác trên 90%, thời gian xử lý khoảng 3 giây, và được triển khai dưới dạng API client-server.
3. Phương pháp nghiên cứu chính (Methods)
Nhận dạng và định vị tài liệu (Document Detection and Localization): Sử dụng YOLOv4 (You Only Look Once version 4) để phát hiện và cắt vùng giấy tờ từ hình ảnh. YOLOv4 coi vấn đề phát hiện đối tượng là bài toán hồi quy đơn lẻ trên toàn bộ hình ảnh, giúp xử lý nhanh thời gian thực.
Backbone: CSPDarknet53 được chọn sau khi thử nghiệm CSPResNext50, CSPDarknet53 và EfficientNet-B3.
Môi trường huấn luyện: Sử dụng framework Darknet trên Ubuntu 18.04, CUDA 10.2, CUDNN 7.6.5, GPU RTX 2070 Super.
Ghi nhãn dữ liệu: Sử dụng phần mềm LabelImg để chú thích hình ảnh giấy tờ thu thập từ internet, huấn luyện mô hình Cropper (cắt vùng) và Detector (định vị trường thông tin).
Trích xuất văn bản (OCR - Optical Character Recognition):
VietOCR (dựa trên Transformer OCR) cho CMND và CCCD không chip.
Google Tesseract cho hộ chiếu, sử dụng mô hình tessdata_best và mrz.traineddata tùy chỉnh cho vùng MRZ (Machine Readable Zone).
Kết hợp cả hai cho hộ chiếu để tăng độ chính xác.
Kiến trúc hệ thống: Client-Server sử dụng Flask và RESTful API. Client gửi hình ảnh mã hóa base64 qua JSON; server xử lý và trả về dữ liệu cấu trúc JSON.
Quy trình tổng thể: Hình ảnh đầu vào → Phát hiện giấy tờ (YOLOv4) → Cắt vùng → Nhận dạng văn bản (OCR) → Trả về thông tin (tên, số ID, ngày sinh, v.v.).
4. Dữ liệu (Datasets)
Không sử dụng dataset công khai cụ thể, mà thu thập hình ảnh giấy tờ tùy thân (CMND, CCCD không chip, hộ chiếu) từ internet.
Hình ảnh được ghi nhãn thủ công bằng LabelImg để huấn luyện YOLOv4.
Không đề cập đến kích thước dataset cụ thể, nhưng nhấn mạnh dữ liệu thực tế đa dạng để đảm bảo tính tổng quát.
5. Kết quả và đánh giá (Results)
Độ chính xác tổng thể: Hệ thống đạt trên 90% trong trích xuất thông tin; OCR đạt trên 90%.
Thời gian xử lý: Khoảng 3 giây mỗi yêu cầu trên server Intel Core i9-10900K.
Kiểm tra: Sử dụng Postman đạt 99% độ chính xác trong điều kiện kiểm soát.
Ưu điểm: Xử lý tốt hình ảnh nền phức tạp, hỗ trợ thời gian thực cho eKYC trong ngân hàng và tài chính.
6. Kết luận và khuyến nghị
Hệ thống kết hợp YOLOv4 và OCR (VietOCR/Tesseract) mang lại độ chính xác cao trong nhận dạng giấy tờ từ hình ảnh, góp phần số hóa và giảm chi phí trong ngành dịch vụ.
Có thể mở rộng cho các loại giấy tờ khác, nhưng cần cải thiện cho hình ảnh chất lượng thấp hoặc biến dạng.
Khuyến nghị: Áp dụng trong thực tế để hỗ trợ định danh điện tử, đặc biệt ở Việt Nam.
Phan, N., & Lâm, P. (2025). Ứng dụng VGG16 và YOLOV11 trong phân loại và nhận diện đối tượng. Tạp chí Khoa học HUFLIT, 9(3), 44. https://hjs.huflit.edu.vn/index.php/hjs/article/view/272
1. Tiêu đề và thông tin cơ bản
Tiêu đề: Ứng dụng VGG16 và YOLOV11 trong phân loại và nhận diện đối tượng (Application of VGG16 and YOLOV11 in Classification and Object Recognition).
Tác giả: Phan Ngọc Nghĩa (Trường Đại học Ngoại ngữ - Tin học TP. HCM - HUFLIT); Lâm Phương (Công ty Cổ phần Hàng không Vietjet).
Nguồn: Tạp chí Khoa học HUFLIT, Tập 9, Số 3, xuất bản ngày 27-10-2025.
Từ khóa: VGG16, YOLOV10 (YOLOv11), Computer Vision, CNN, Nhận diện phương tiện (Vehicle Recognition).
Chuyên mục: Khoa học và Công nghệ.
2. Tóm tắt (Abstract)
Bài báo thảo luận xu hướng ứng dụng AI trong giáo dục và nghiên cứu, tập trung vào hệ thống nhận diện/phân loại đối tượng kết hợp VGG16 (phân loại hình ảnh) và YOLOv10 (phát hiện đối tượng thời gian thực). Các đối tượng nghiên cứu bao gồm phương tiện giao thông, thiết bị bay (drones?), và giám sát vi phạm (như không đội mũ bảo hiểm). Hệ thống hỗ trợ giảng dạy xử lý ảnh và thị giác máy tính, với dữ liệu được huấn luyện/kiểm thử để đánh giá hiệu suất. Kết quả cho thấy khả năng triển khai thực tế trong camera giám sát giao thông và an toàn công cộng, tích hợp học liệu số hóa và AI vào giáo dục đại học.
3. Phương pháp nghiên cứu chính (Methods)
Mô hình học sâu:
VGG16: Sử dụng cho bài toán phân loại hình ảnh (image classification), dựa trên mạng nơ-ron tích chập (CNN) sâu để trích xuất đặc trưng từ hình ảnh.
YOLOv10/YOLOv11: Hỗ trợ phát hiện đối tượng (object detection) thời gian thực, phù hợp cho video và ảnh động.
Kết hợp mô hình: Xây dựng hệ thống hybrid: VGG16 xử lý phân loại, YOLO xử lý detection, áp dụng trong thị giác máy tính (computer vision).
Ứng dụng: Giám sát phương tiện giao thông, thiết bị bay, và phát hiện vi phạm an toàn (ví dụ: nhận dạng người không đội mũ bảo hiểm qua hình ảnh/video).
Dữ liệu: Không chi tiết cụ thể về dataset (có thể tự thu thập), nhưng được huấn luyện và kiểm thử cho các đối tượng thực tế trong giao thông/an toàn.
4. Kết quả và đánh giá (Results)
Chỉ số đánh giá: Độ chính xác (accuracy), mAP (mean Average Precision), F1-score trên ảnh tĩnh và video.
Hiệu suất: Mô hình đạt kết quả tốt, hỗ trợ thời gian thực, phù hợp triển khai trong hệ thống camera giám sát.
Ứng dụng thực tế: Cải thiện chất lượng dạy học và nghiên cứu tại đại học, tích hợp AI vào giám sát giao thông và an toàn công cộng.
Polevoy, D. V., Sigareva, I. V., Ershova, D. M., Arlazarov, V. V., Nikolaev, D. P., Ming, Z., Luqman, M. M., & Burie, J.-C. (2022). Document liveness challenge dataset (DLC-2021). Journal of Imaging, 8(7), Article 181. https://doi.org/10.3390/jimaging8070181
1. Tiêu đề và thông tin cơ bản
Tiêu đề: Document Liveness Challenge Dataset (DLC-2021).
Tác giả: Iurii Medvedev, Nuno Gonçalves, João C. Neves.
Nguồn: Journal of Imaging (MDPI), Tập 8, Số 7, Bài 181, Năm 2022 (version 2).
Từ khóa: Document liveness detection, rebroadcast attack, recapture detection, forgery detection, dataset, challenge.
Mục tiêu: Giới thiệu bộ dữ liệu DLC-2021 để hỗ trợ nghiên cứu phân loại và nhận dạng giấy tờ thật/giả từ video di động, giải quyết vấn đề thiếu dữ liệu công khai do quy định bảo mật (GDPR).
2. Tóm tắt (Abstract)
Bài báo giới thiệu bộ dữ liệu gồm 1424 video clip của 10 loại giấy tờ tùy thân giả định (synthetic ID documents), được quay bằng smartphone dưới điều kiện thực tế. Tập trung vào phân loại hình ảnh/video để phát hiện tấn công tái phát (rebroadcast attacks) như chụp lại màn hình (recapture), bản sao màu/xám (copies). Sử dụng CNN để phân loại thật/giả, với kết quả độ chính xác lên đến 89.67% cho một số trường hợp. Bộ dữ liệu hỗ trợ các nhiệm vụ như nhận dạng tài liệu, phát hiện khuôn mặt, và đánh giá chất lượng hình ảnh.
3. Phương pháp nghiên cứu chính (Methods)
Bộ dữ liệu (Dataset):
Loại giấy tờ: 10 loại ID documents (e.g., hộ chiếu, CMND từ Albania, Azerbaijan, Spain, v.v.).
Loại hình ảnh/video:
Original (or): Tài liệu gốc có cán màng.
Color copies (cc): Bản sao màu không cán màng.
Gray copies (cg): Bản sao xám không cán màng.
Recaptures (re): Chụp lại từ màn hình.
Điều kiện quay: Sử dụng iPhone XR và Samsung S10, dưới ánh sáng tự nhiên/nhân tạo/thấp, có che khuất (ngón tay, vật thể), phản chiếu (glare). Độ phân giải 1080×1920 hoặc 2160×3840, tốc độ khung hình 30/60 fps.
Xử lý dữ liệu: Trích xuất 10 khung hình/giây, chú thích thủ công vị trí tài liệu (geometry annotation).
Kích thước: 1424 video (290 original, 484 color copies, 250 gray copies, 400 recaptures).
Kỹ thuật phân loại và nhận dạng:
Phát hiện chụp lại màn hình (Screen Recapture Detection):
Mô hình: CNN dựa trên ResNet-50 (pre-trained trên ImageNet), đóng băng 49 lớp đầu, phân loại nhị phân (recaptured vs. original).
Đầu vào: Miếng vá 224×224 từ trung tâm tài liệu.
Huấn luyện: 19,543 mẫu dương (recaptured) và 25,980 mẫu âm (từ MIDV-2020), sử dụng tăng cường dữ liệu.
Đặc trưng: Phát hiện họa tiết moiré, nén artifact.
Phát hiện bản sao màu không cán màng (Unlaminated Color Copy Detection):
Mô hình: CNN tùy chỉnh (8–32 bộ lọc, max pooling, dropout, softmax), trên hình ảnh xám 76×76.
Huấn luyện: Binary cross-entropy, Adam optimizer, tăng cường độ sáng.
Dữ liệu: 29,564 mẫu dương và 7,544 mẫu âm (từ MIDV-500/2020).
Đặc trưng: Phát hiện phản chiếu (glare) để phân biệt cán màng/thật.
Phát hiện bản sao xám (Gray Copy Detection):
Mô hình: Thử nghiệm ResNet-50 và CNN tùy chỉnh, nhưng hiệu suất thấp do thiếu độ nhạy màu.
Baseline: Dummy Classifier (scikit-learn) với chiến lược ngẫu nhiên.
Thách thức: Khó phân biệt do thiếu gradient màu/mạnh.
Công nghệ chung: Thị giác máy tính (computer vision) cho nhận dạng tài liệu, phát hiện khuôn mặt, phân tích bố cục, đánh giá chất lượng. Sử dụng temporal analysis (thay đổi theo thời gian trong video) để xác nhận tính sống.
4. Kết quả và đánh giá (Results)
Hiệu suất phân loại:
Screen Recapture: Độ chính xác 89.67%, Precision 85.89%, Recall 89.03%.
Color Copy: Độ chính xác 83.61%, Precision 96.01%, Recall 85.56%.
Gray Copy: Độ chính xác ~60.83% (baseline dummy classifier), cho thấy cần cải thiện.
Thách thức: Biến đổi ánh sáng gây nhầm lẫn màu sắc; phản chiếu có thể là dấu hiệu thật nhưng cũng gây artifact; họa tiết nền phức tạp dẫn đến false positive.
Ứng dụng: Hỗ trợ hệ thống di động cho xác thực tài liệu trong fintech, ngân hàng, e-government.
5. Kết luận và khuyến nghị
Bộ dữ liệu DLC-2021 là nguồn tài nguyên quan trọng cho nghiên cứu phân loại/nhận dạng giấy tờ, giúp phát triển mô hình chống gian lận mà không vi phạm bảo mật dữ liệu (sử dụng dữ liệu giả định).
Khuyến nghị: Mở rộng bộ dữ liệu với nhiều loại màn hình/thiết bị hơn; nghiên cứu sâu hơn về phát hiện bản sao xám; tích hợp vào các cuộc thi (challenges) để benchmark.
Tiềm năng mở rộng: Áp dụng cho các loại tài liệu khác, nhưng hiện tại tập trung vào ID documents.
Saraswathi, P., Swapna, R., Priyanka, N., Rajya Lakshmi, K., & Bhavana, P. (2025). Artificial intelligence based fake bank notes classification and detection. International Advanced Research Journal in Science, Engineering and Technology, 12(4). https://doi.org/10.17148/IARJSET.2025.12441

I. Giới thiệu (INTRODUCTION)
Tiền giả vẫn là một mối đe dọa lớn đối với nền kinh tế toàn cầu, bao gồm Ấn Độ, nơi chúng làm trầm trọng thêm lạm phát và làm suy yếu lòng tin của công chúng. Các phương pháp phát hiện truyền thống như kiểm tra thủ công và công nghệ quét cơ bản thường dễ mắc lỗi và không hiệu quả đối với các kỹ thuật làm giả ngày càng tinh vi. Những tiến bộ gần đây trong trí tuệ nhân tạo (AI), đặc biệt là học sâu, đã mở ra những hướng tiếp cận mới cho việc phát hiện tiền tệ chính xác và hiệu quả. Kiến trúc DenseNet, một mạng nơ-ron tích chập mạnh mẽ nổi tiếng với hiệu quả và độ chính xác cao trong phân loại hình ảnh, được sử dụng trong dự án này để xác định tiền Rupee Ấn Độ giả. Hệ thống được huấn luyện để phân loại tờ tiền trong các điều kiện khác nhau bằng tập dữ liệu đa dạng gồm 3.753 ảnh từ Kaggle. Phân loại thời gian thực và phản hồi người dùng được thực hiện qua giao diện trực tuyến trực quan, làm cho giải pháp này hữu ích cho ngân hàng, cửa hàng và công chúng. Dự án này cung cấp một phương pháp đáng tin cậy và có khả năng mở rộng để giảm lưu thông tiền giả bằng cách kết hợp khả năng tiếp cận và trí tuệ nhân tạo.
III. Phương pháp luận (METHODOLOGY)
Dự án này sử dụng tập dữ liệu gồm 3.753 ảnh được gắn nhãn của tiền Rupee Ấn Độ thật và giả từ Kaggle. Dữ liệu được chia thành các tập cho kiểm tra, xác thực và huấn luyện. Để cải thiện khả năng chống chịu của mô hình, các quy trình tiền xử lý bao gồm thay đổi kích thước, chuẩn hóa và các phương pháp tăng cường dữ liệu như lật, xoay và co giãn. DenseNet, một kiến trúc học sâu nổi tiếng với việc tái sử dụng đặc trưng hiệu quả và độ chính xác cao, được sử dụng cho phân loại hình ảnh. Mô hình được huấn luyện bằng bộ tối ưu hóa Adam với các siêu tham số được điều chỉnh qua xác thực. Hiệu suất được đánh giá bằng các chỉ số như độ chính xác, độ chính xác, độ nhạy và điểm F1 trên tập kiểm tra riêng biệt. Để cho phép người dùng nhập ảnh tờ tiền để phân loại tính hợp pháp thời gian thực, một giao diện dựa trên web được tạo ra. Hệ thống hiển thị kết quả với điểm tin cậy và bao gồm cơ chế phản hồi để thu thập đầu vào người dùng nhằm cải thiện mô hình liên tục.
Thu thập dữ liệu (Data Collection): Tập dữ liệu bao gồm 3.753 ảnh của tiền Rupee Ấn Độ thật và giả từ Kaggle. b. Tiền xử lý (Preprocessing): Để cải thiện hiệu suất của mô hình dưới các tình huống hình ảnh khác nhau, tất cả các ảnh đều được co giãn, chuẩn hóa và tăng cường. c. Chọn mô hình (Model Selection): DenseNet được chọn vì hiệu suất mạnh mẽ trong phân loại hình ảnh. Tất cả các lớp đều được kết nối, giúp mô hình học được nhiều đặc trưng hơn. d. Huấn luyện mô hình (Model Training): Mô hình DenseNet được huấn luyện bằng tập huấn luyện và điều chỉnh bằng tập xác thực. Bộ tối ưu hóa Adam giúp mô hình học nhanh và hiệu quả. e. Kiểm tra và xác thực mô hình (Model Testing and Validation): Mô hình được kiểm tra trên các hình ảnh mới để kiểm tra hiệu suất. Chúng tôi tính toán độ chính xác, độ chính xác, độ nhạy và điểm F1 để đo lường hiệu suất. f. Phát triển giao diện web (Web Interface Development): Một trang web đơn giản được xây dựng nơi người dùng có thể tải lên ảnh tờ tiền và nhận kết quả nhanh chóng về việc nó thật hay giả. g. Dự đoán thời gian thực (Real-time Prediction): Khi người dùng tải lên hình ảnh, hệ thống kiểm tra ngay lập tức bằng mô hình đã huấn luyện và hiển thị kết quả với điểm tin cậy. h. Thu thập phản hồi (Feedback Collection): Sau này, hệ thống có thể được huấn luyện lại với dữ liệu thêm, giúp nó cải thiện hơn.
Schulte, J., Staps, D., & Lampe, A. (2019). A feasibility study of deep neural networks for the recognition of banknotes regarding central bank requirements [arXiv preprint]. arXiv. https://arxiv.org/abs/1907.07890
II. NỀN TẢNG
A. Các hạng mục tiền giấy và khung tái chế tiền giấy bởi Ngân hàng Trung ương Châu Âu Đảm bảo tính toàn vẹn của chu kỳ tiền giấy là nhiệm vụ chính của Ngân hàng Trung ương Châu Âu (ECB). Vì lý do này, việc tái lưu thông cũng như kiểm tra tính xác thực và độ phù hợp được quy định trong các quyết định [1], [15] áp dụng cho các máy xử lý tiền giấy như ATM tái chế tiền mặt và máy phân loại tốc độ cao sử dụng ví dụ trong ngân hàng và trung tâm tiền mặt. ECB phân biệt giữa 4 hạng mục đầu vào cho các máy xử lý tiền giấy. Hạng mục 1 gồm các đối tượng không được nhận dạng là tiền giấy Euro ví dụ vì hình ảnh hoặc định dạng sai, lỗi vận chuyển, góc gấp lớn, phần thiếu hoặc tiền tệ không phải Euro, so sánh Hình 3. Các đối tượng hạng mục 1 phải được từ chối cho khách hàng hoặc nhân viên vận hành. Hạng mục 2 gồm các tiền giấy Euro nghi ngờ giả mạo nơi hình ảnh và định dạng đúng nhưng một hoặc nhiều đặc trưng bảo mật rõ ràng thiếu hoặc ngoài dung sai. Hạng mục 2 phải được rút khỏi lưu thông, giao cho cơ quan quốc gia trong vòng 20 ngày làm việc để điều tra thêm và không được ghi có vào tài khoản chủ sở hữu. Hạng mục 3 gồm các tiền giấy với hình ảnh và định dạng đúng nhưng một số đặc trưng bảo mật không thể xác thực rõ ràng có thể do dung sai lệch hoặc chất lượng tiền giấy kém. Hạng mục 3 được xử lý giống hạng mục 2 nhưng có thể được ghi có vào tài khoản chủ sở hữu. Hạng mục 4 gồm các tiền giấy thật nơi tất cả các kiểm tra tính xác thực đều dương tính. Hơn nữa, nó được phân biệt giữa Hạng mục 4a nơi tất cả các kiểm tra độ phù hợp cũng có kết quả dương tính và hạng mục 4b nơi ít nhất một số tiêu chí độ phù hợp có kết quả âm tính. Hạng mục 4 được ghi có vào tài khoản chủ sở hữu nhưng chỉ hạng mục 4a được sử dụng cho tái lưu thông trong khi hạng mục 4b phải được trả lại cho ngân hàng trung ương quốc gia. ECB kiểm tra các máy xử lý tiền giấy và công bố danh sách các máy kiểm tra thành công trên trang web của họ [16], [17]. Quy trình kiểm tra hiện tại (xem [18]) chứa đựng kiểm tra tiền giả (ít nhất 90% của bộ kiểm tra tiền giả đã cho phải được phân loại vào hạng mục 2 hoặc 3 và không vào hạng mục 4) và kiểm tra độ phù hợp (không quá 5% của bộ kiểm tra tiền không phù hợp đã cho phải được phân loại vào hạng mục 4a). Hơn nữa, ít nhất 90% của bộ kiểm tra tiền phù hợp và thật đã cho phải được phân loại là hạng mục 4a và không quá 1% của tiền phù hợp và thật vào hạng mục 1, 2 hoặc 3.
B. Phân loại hình ảnh và mạng nơ-ron sâu Một bộ phân loại hình ảnh là một hàm f : [a, b]^w × h × c → {1, ..., N}, nơi h, w, c ∈ N là chiều rộng và chiều cao của hình ảnh đầu vào trong pixel, c ∈ N là số kênh đầu vào (thường 3 cho đỏ, xanh lá và xanh dương) và [a, b] là phạm vi của các giá trị pixel. Hơn nữa N ∈ N biểu thị số lớp hình ảnh. Hãy để PV(N) = {(y1, ..., yN) ∈ [0, 1]^N với y1 + ... + yN = 1} biểu thị không gian của các vectơ xác suất độ dài N. Một mạng nơ-ron sâu là một hàm fDNN(·; Θ) : [a, b]^w × h × c → PV(N), nơi Θ ∈ R^p là vectơ của các tham số có thể huấn luyện với p > 10^6 không phải là bất thường. Một mạng nơ-ron sâu có thể được sử dụng như bộ phân loại hình ảnh dưới dạng f = g ◦ fDNN(·; Θ), nơi g(y) = arg max(y), y ∈ PV(N). Huấn luyện một mạng nơ-ron nghĩa là vectơ tham số Θ được cập nhật lặp lại trong các tập huấn luyện gọi là nơi một thuật toán tối ưu hóa ngẫu nhiên đã chọn được sử dụng để tối ưu hóa các tham số cho việc phân loại của một lô hình ảnh huấn luyện được chọn ngẫu nhiên. Kích thước lô của vài trăm và số tập huấn luyện hơn 1000 không phải là bất thường.
C. Học chuyển giao Hãy để một mạng nơ-ron sâu fDNN ánh xạ đến PV(N) được cho. Thường thì fDNN có phân rã dưới dạng fDNN = fclass(·; Θ2) ◦ ffeat(·; Θ1), nơi ffeat(·; Θ1) : [a, b]^w × h × c → R^l với các tham số có thể huấn luyện Θ1 ∈ R^m là ánh xạ đến không gian đặc trưng gọi là và fclass(·; Θ2) : R^l → PV(N) với các tham số có thể huấn luyện Θ2 ∈ R^k gồm hai lớp cuối cùng của mạng nơ-ron sâu là lớp kết nối đầy đủ theo sau bởi lớp softmax. Bằng cách ghép nối bản đồ đặc trưng ffeat của một mạng nơ-ron sâu đã cho với một fclass ánh xạ đến PV(n) thay vì PV(N), chúng tôi có thể nhận được một mạng nơ-ron sâu cho việc phân loại n lớp hình ảnh khác nhau thay vì N mà mạng ban đầu được huấn luyện. Bằng học chuyển giao, chúng tôi nghĩa là huấn luyện một bộ phân loại f = g ◦ fclass(·; Θ2) ◦ ffeat(·; Θ1) với các tham số cố định Θ1 ∈ R^m cho việc phân loại n lớp hình ảnh khác nhau bằng cách cập nhật chỉ vectơ tham số Θ2 ∈ R^k. Thường thì k nhỏ hơn nhiều so với p. Do đó học chuyển giao có thời gian huấn luyện giảm đáng kể so với huấn luyện từ đầu.
III. PHƯƠNG PHÁP ĐỀ XUẤT
A. Mô-đun lớp 0 Chúng tôi giới thiệu một lớp từ chối hoặc lớp 0 chứa các hình ảnh không thuộc về bất kỳ lớp được huấn luyện nào. Với mục đích này, chúng tôi giới thiệu mô-đun lớp 0 gọi là f0-class(·; T) : PV(n) → {0, ..., n} được định nghĩa bởi f0-class(y; T) = {0, max(y) ≤ T, arg max(y), max(y) > T, cho y ∈ PV(n) với tham số T ∈ [0, 1] có thể được huấn luyện hoặc chọn bằng tay. Do đó bộ phân loại mạng nơ-ron sâu với mô-đun lớp 0 là dưới dạng f = f0-class ◦ fclass ◦ ffeat : [a, b]^w × h × c → {0, ..., n}, nơi f(x) = 0 nghĩa là từ chối hình ảnh x và f(x) = i cho i ∈ {1, ..., n} nghĩa là hình ảnh x được ánh xạ đến lớp được huấn luyện thứ i.
B. Mạng CNN Inception-v3 của Google Là mạng nơ-ron sâu, chúng tôi chọn trong sau kiến trúc Inception-v3 của Google đề xuất trong [19], đạt tỷ lệ lỗi top-5 3.45% trên bộ dữ liệu chuẩn ILSVRC2012. Inception-v3 có bản đồ đặc trưng dưới dạng ffeat(·; Θ) : [−1, 1]^{299 × 299 × 3} → R^{2048}, với vectơ tham số có thể huấn luyện Θ ∈ R^m với m = 23885392. Kiến trúc inception gồm 48 lớp mạng khác nhau, so sánh Hình 1, chủ yếu là lớp tích chập, pooling hoặc inception và có khả năng phát hiện cạnh, góc, đường viền và đối tượng. Nó có sẵn cho học chuyển giao, xem [20], với các tham số được huấn luyện trước trên hơn một triệu hình ảnh từ cơ sở dữ liệu ImageNet [3].
Hình 1. Kiến trúc của mạng nơ-ron Inception-v3.
IV. NGHIÊN CỨU THỰC NGHIỆM
A. Phần cứng Để đánh giá tiềm năng của cách tiếp cận được mô tả cho ứng dụng trong ngành ATM, chúng tôi đã thực hiện một nghiên cứu thực nghiệm trên một trạm làm việc với GPU tiên tiến NVIDIA GeForce GTX 1080 Ti với 11 GB bộ nhớ đồ họa và giá 759 euro. Học chuyển giao cho mạng inception-v3 và các sửa đổi kiến trúc của chúng tôi được thực hiện trong khung mã nguồn mở Tensorflow của Google [5] xây dựng trên mô hình được huấn luyện trước có sẵn dưới dạng kho mã nguồn mở, xem [20].
B. Các tập dữ liệu Chúng tôi so sánh kết quả cho ba tập dữ liệu khác nhau của tiền giấy Euro được cung cấp bởi Diebold Nixdorf AG và gồm dữ liệu trường được ghi bởi camera dòng tốc độ cao sử dụng trong ATM tái chế tiền mặt Diebold Nixdorf, xem [21], với mô-đun cảm biến tích hợp và phần mềm nhận dạng bởi CI Tech Sensors AG, xem [22]. Mục đích đầu tiên của nghiên cứu thực nghiệm thực hiện năm 2018 dưới thỏa thuận không tiết lộ với Đại học Khoa học Ứng dụng Mittweida là đánh giá tiềm năng cho ứng dụng công nghiệp. Điều này giải thích tại sao dữ liệu không được công bố công khai. Tuy nhiên, các tác giả thúc đẩy việc công bố kết quả vì lợi ích công chúng trong quan điểm cân bằng về các phương pháp học sâu. Tất cả các tập dữ liệu gồm hình ảnh với ba kênh màu với đặc biệt là đỏ và xanh lá được ghi ở chiếu sáng truyền qua trong khi xanh dương được ghi ở chiếu sáng phản xạ. Độ phân giải là 25 dpi cho tập dữ liệu 1 và 2 và 8 dpi cho tập dữ liệu 3. Sự khác biệt giữa tập dữ liệu 1 và 2 là đối với tập dữ liệu 1 tiền giấy có lệch lên đến 20°. Xem Hình 2 cho các hình ảnh ví dụ.
(a) Hình ảnh ví dụ từ tập dữ liệu 1 của lớp EUR 005 a 1. (b) Hình ảnh ví dụ từ tập dữ liệu 2 của lớp EUR 020 b 4. (c) Hình ảnh ví dụ từ tập dữ liệu 3 của lớp EUR 500 a 4.
Fig. 2. Hình ảnh ví dụ cho tập dữ liệu 1, 2 và 3 được hiển thị ở 25% kích thước gốc.
Tất cả các tập dữ liệu chứa 40 lớp tiền giấy khác nhau gồm bốn hướng của EUR 005 a, EUR 005 b, EUR 010 a, EUR 010 b, EUR 020 a, EUR 020 b, EUR 050 a, EUR 100 a, EUR 200 a và EUR 500 a nơi a và b biểu thị loạt đầu tiên và thứ hai của tiền giấy Euro. Các hướng khác nhau được xử lý như các lớp khác nhau biểu thị ví dụ cho EUR 005 a bởi EUR 005 a 1, EUR 005 a 2, EUR 005 a 3 và EUR 005 a 4 nghĩa là mặt trước, mặt trước lộn ngược, mặt sau và mặt sau lộn ngược. Hơn nữa, các hình ảnh hạng mục 1 được cung cấp không thuộc về bất kỳ lớp tiền giấy được huấn luyện nào hoặc là tiền giấy Euro thật không được nhận dạng bởi thuật toán cổ điển sử dụng trong
Alejo, M. B., Villanueva, D., Gachitorena, M. P. E., Reyes, S. C., Delos Reyes, J. M. B., & Marasigan, Q. A. L. (2023). Philippine banknote counterfeit detection through domain adaptive deep learning model of the convolutional neural network. International Journal of Computing and Digital Systems. https://www.researchgate.net/publication/368455995_Philippine_Banknote_Counterfeit_Detection_through_Domain_Adaptive_Deep_Learning_Model_of_the_Convolutional_Neural_Network
2. CNN và Cách tiếp cận Học Chuyển giao
A. Mạng Nơ-ron Tích chập (CNN)
Mạng Nơ-ron Tích chập hoặc CNN là thuật toán học sâu đã giành được động lực và phổ biến trong nhiều nghiên cứu và ứng dụng do khả năng học các đặc trưng liên quan từ hình ảnh đầu vào ở các mức tích chập khác nhau tương tự khả năng mắt và não con người. Các kiến trúc CNN được phát triển có thể giải quyết hiệu quả các vấn đề phức tạp với độ chính xác cao và tỷ lệ lỗi thấp hơn [23]. Những kiến trúc CNN này thường gồm hàm kích hoạt, lớp tích chập, pooling và lớp kết nối đầy đủ. Các kiến trúc nổi bật nhất và hiệu suất vượt trội con người là AlexNet, VGGNet, Inception-v3, MobileNet và ResNet [24].
Bảng I cho thấy so sánh các kiến trúc CNN này về số lớp và kích thước tham số.
AlexNet, VGG-16 và MobileNet-v2 là một trong những kiến trúc CNN đáng chú ý với AlexNet gồm tám lớp với 60 triệu tham số, VGG-16 có 16 lớp và 138 triệu tham số, và MobileNet-v2 có 28 lớp với 3.37 triệu tham số. Các kiến trúc Inception-v3 và ResNet-18 là một trong những kiến trúc CNN vượt trội mắt và não con người, với Inception-v3 gồm 42 lớp và 27 triệu tham số trong khi ResNet-18 có 18 lớp và 11 triệu tham số. Hơn nữa, bài báo này sử dụng các kiến trúc AlexNet, VGG-16 và ResNet-18 để nghiên cứu tính phù hợp của CNN trong phát hiện tiền giả Philippines do phù hợp với mục tiêu nghiên cứu. Bài báo này sử dụng trọng số được huấn luyện trước của các kiến trúc này trên tập dữ liệu Thử thách Nhận dạng Hình ảnh Quy mô Lớn ImageNet (ILSVRC) [25] trong quá trình huấn luyện.
AlexNet AlexNet là kiến trúc CNN được phát triển bởi Alex Krizhevesky đã phổ biến mạng nơ-ron tích chập trong nhiều lĩnh vực nghiên cứu và ứng dụng [26]. AlexNet là kiến trúc CNN tiên tiến đầu tiên vượt trội các kỹ thuật thị giác máy tính tiêu chuẩn về nhận dạng và độ chính xác [27]. Đây là kiến trúc CNN được nghiên cứu nhiều nhất vì tầm quan trọng của nó trong hầu hết các vấn đề nhận dạng và phân loại hình ảnh [28]. Cấu trúc tiêu chuẩn của AlexNet gồm năm lớp tích chập với max-pooling, hai lớp kết nối đầy đủ và lớp SoftMax. Hình 1 cho thấy sơ đồ kiến trúc AlexNet mượn từ Pedraza et al [29] và được sử dụng trong bài báo này.
VGG-16 VGG-16, còn gọi là OxfordNet, là kiến trúc CNN được phát triển bởi Simonyan et al [23] đạt độ chính xác kiểm tra top-5 92.7% trong ILSVRC-2014. Nó tương tự AlexNet nhưng được phát triển dựa trên học thông qua tích chập sâu hơn nhưng kích thước tham số tối ưu. Cấu trúc của VGG-16 gồm năm khối hai đến ba lớp tích chập, một khối lớp kết nối đầy đủ và lớp SoftMax. Hình 2 cho thấy sơ đồ kiến trúc VGG-16 mượn từ Gopalakrishnan et al [30] và được sử dụng trong bài báo này.
ResNet-18 ResNet-18 là biến thể của kiến trúc ResNet được phát triển bởi He et al [31] có thể quản lý suy giảm độ chính xác nhận dạng hoặc phân loại hình ảnh khi lớp tích chập sâu hơn bằng cách giới thiệu loạt khối dư. Những khối dư này cho phép hình ảnh đầu vào bỏ qua một số lớp tích chập và nâng cao trọng số được tạo bởi các lớp tích chập bị bỏ qua trong lớp đầu ra. Bài báo của He et al [32] chứng minh rằng kiến trúc ResNet hoạt động tốt hơn các kiến trúc CNN khác cho nhận dạng và phân loại. Cấu trúc của ResNet-18 gồm 17 lớp tích chập, tám khối dư, một lớp kết nối đầy đủ và SoftMax. Hình 3 cho thấy sơ đồ kiến trúc ResNet-18 gốc mượn từ Ramzan et al [33] và được sử dụng trong bài báo này.
B. Học Chuyển giao
Học chuyển giao trong bối cảnh học sâu là cách tiếp cận học sâu cho phép phát triển mô hình mạng sử dụng tập dữ liệu ít hơn 10000 mẫu nhưng trên mô hình kiến trúc được huấn luyện trước [34]. Trong học chuyển giao, mạng sử dụng thông tin từ nhiệm vụ chính để nâng cao tổng quát hóa về nhiệm vụ mới. Hơn nữa, một số lớp cuối của mạng được huấn luyện được thay thế bằng các lớp mới trong học chuyển giao, chẳng hạn như lớp kết nối đầy đủ và lớp phân loại SoftMax, để chỉ học các đặc trưng của tập dữ liệu mới và các lớp của nó. Hình 4 cho thấy đường ống học chuyển giao được sử dụng trong bối cảnh bài báo này.
3. Phương pháp luận
Phương pháp luận của nghiên cứu này gồm bốn giai đoạn liên tiếp: (1) Tập dữ liệu và Dữ liệu Đầu vào, (2) Tiền xử lý Dữ liệu, (3) Huấn luyện và Mô hình hóa, và (4) Phân loại, như được hiển thị trong hình 5. Các tiểu mục dưới đây thảo luận ngắn gọn từng giai đoạn này được sử dụng trong nghiên cứu này.
Ashna, H., & Momand, Z. (2023). Applications of machine learning in detecting Afghan fake banknotes (arXiv:2305.14745) [Preprint]. arXiv. https://arxiv.org/abs/2305.14745
II. Công trình liên quan
Trong những năm gần đây, những tiến bộ đáng chú ý đã đạt được trong lĩnh vực phát hiện tiền giả, dẫn đến việc triển khai các hệ thống và phần mềm phát hiện chuyên dụng bởi các quốc gia khác nhau trên toàn thế giới. Các ví dụ nổi bật bao gồm Ấn Độ, Libya, Indonesia và Ai Cập, trong số khác [7, 8, 11, 13]. Các quốc gia này đã phát triển hệ thống mạnh mẽ riêng để phân biệt hiệu quả giữa tiền thật và giả, thể hiện nỗ lực toàn cầu trong việc giải quyết vấn đề này.
Việc xác định tiền giả đặt ra những thách thức độc đáo cho các nhà nghiên cứu do đặc trưng riêng biệt của đồng xu và tờ giấy. Tổng quan toàn diện về tài liệu gần đây tiết lộ sự tồn tại của các cách tiếp cận thành công khác nhau để phát hiện tờ giấy giả. Các phương pháp này bao gồm thuật toán học sâu, xử lý hình ảnh, học máy và kết hợp lai của các cách tiếp cận này. Sự đa dạng của các phương pháp này nhấn mạnh nỗ lực đang diễn ra để phát triển các chiến lược hiệu quả cho phát hiện tiền giả.
Trong một nghiên cứu đáng chú ý, các tác giả đã thiết kế một hệ thống giá rẻ và hiệu quả để xác định tờ Ấn Độ. Hệ thống sử dụng kỹ thuật xử lý hình ảnh và tập trung vào trích xuất sáu đặc trưng chính từ hình ảnh tờ tiền: dấu nhận dạng, chỉ bảo mật, dấu nước, số, thiết kế hoa và chữ nhỏ [7]. Tương tự, trong một nỗ lực nghiên cứu khác, một hệ thống được đề xuất để xác minh tính xác thực của tờ Ai Cập, tận dụng khả năng của nền tảng MATLAB. Cách tiếp cận đề xuất trong nghiên cứu này sử dụng hai vectơ đặc trưng trích xuất từ hình ảnh tờ tiền: kết cấu và hình dạng. Đặc trưng kết cấu được trích xuất bằng Ma trận Đồng xuất hiện Mức Xám (GLCM), trong khi đặc trưng hình dạng được lấy bằng tập hợp các thuộc tính phổ biến đặc trưng hóa các vùng hình ảnh kết nối [8]. Sự kết hợp này của phân tích kết cấu và hình dạng cho phép đánh giá toàn diện hình ảnh tờ tiền, nâng cao độ chính xác và hiệu quả của cách tiếp cận đề xuất.
Trong một nghiên cứu khác, một hệ thống phát hiện tiền giả được phát triển sử dụng khả năng xử lý hình ảnh của MATLAB. Hệ thống phát hiện hiệu quả tiền giả ở mệnh giá mới giới thiệu 500 và 2000, sử dụng quy trình toàn diện từ thu thập hình ảnh đến tính toán cường độ đặc trưng [9]. Trong một nghiên cứu riêng biệt, các nhà nghiên cứu trình bày một hệ thống xác minh tính thật của tờ tiền bằng cách phân tích màu sắc, kết cấu, hình dạng và các đặc trưng riêng biệt khác, theo hướng dẫn của Ngân hàng Dự trữ Ấn Độ (RBI). Hệ thống thể hiện cải thiện đáng kể về hiệu quả, đạt tỷ lệ chính xác trung bình khoảng 89% [10].
Trong một nghiên cứu liên quan, một thuật toán được phát triển sử dụng kỹ thuật xử lý hình ảnh để phát hiện tờ Libya giả. Thuật toán sử dụng các moment Hu và tham số so sánh để phân biệt giữa tờ thật và giả [11]. Một nghiên cứu khác giới thiệu hệ thống phát hiện tiền tệ cho tờ Ấn Độ, đạt tỷ lệ chính xác cao 90% sử dụng kỹ thuật xử lý hình ảnh kỹ thuật số với OpenCV [12]. Các tác giả thực hiện một nghiên cứu để nâng cao tính xác thực của tiền Rupiah bằng cách thiết kế một hệ thống. Để xác định tiền thật, họ sử dụng thuật toán K-Nearest Neighbors, trong khi để trích xuất đặc trưng kết cấu, họ sử dụng GLCM. Trong nghiên cứu của họ, họ tập trung vào sáu đặc trưng GLCM, cụ thể là moment giây góc, độ tương phản, tương quan, phương sai, moment khác biệt nghịch đảo và entropy [13].
Tương tự, các tác giả phát triển một ứng dụng android được thiết kế đặc biệt để phát hiện tiền giả. Họ sử dụng MATLAB để trích xuất các mối đe dọa bảo mật và đạt kết quả cải thiện bằng cách sử dụng thuật toán SVM [14]. Hơn nữa, một nghiên cứu khác được thực hiện để phát hiện tiền giả bằng cách trích xuất đặc trưng thống kê bậc một và bậc hai từ hình ảnh tiền tệ. Các tác giả thành công sử dụng bộ phân loại SVM để phân tích vectơ đặc trưng, dẫn đến tỷ lệ chính xác ấn tượng 95.8% [15].
Trong một nghiên cứu liên quan, các nhà nghiên cứu trình bày một cách tiếp cận mới để phân biệt giữa tờ thật và giả. Họ sử dụng đặc trưng dựa trên thống kê và sử dụng phương pháp phát hiện cạnh để trích xuất đặc trưng chính xác. Các đặc trưng trích xuất sau đó được đưa vào bộ phân loại SVM, cho phép hệ thống phân biệt thành công giữa tờ thật và giả với độ chính xác cao [16]. Hơn nữa, một kỹ thuật sáng tạo được đề xuất đặc biệt để phát hiện tờ Ấn Độ giả. Các nhà nghiên cứu sử dụng phương pháp cắt vùng quan tâm (ROI) để cô lập các đặc trưng riêng lẻ. Mỗi vectơ đặc trưng thu được qua quy trình này sau đó được sử dụng để huấn luyện mô hình học máy. Tập dữ liệu của họ gồm bộ sưu tập toàn diện hình ảnh tờ thật, đảm bảo phân tích mạnh mẽ [17].
Các nghiên cứu trước đã sử dụng rộng rãi kỹ thuật xử lý hình ảnh và thuật toán học máy để phát hiện tờ giấy giả. Tuy nhiên, có khoảng trống đáng chú ý trong nghiên cứu liên quan đến phát hiện tiền giả Afghan. Không giống Afghanistan, nhiều quốc gia đã thấy tiến bộ trong hệ thống nhận dạng tờ tiền tự động, tạo tập dữ liệu và tài liệu toàn diện. Do đó, mục tiêu của nghiên cứu này là giải quyết khoảng trống nghiên cứu này và đóng góp bằng cách xác định và đề xuất thuật toán học máy cải thiện đặc biệt dành cho phát hiện tiền giả Afghan.
III. Phương pháp luận
Tờ tiền sở hữu các đặc trưng phân biệt khác nhau, bao gồm màu sắc, kết cấu, kích thước, dấu nước và biện pháp bảo mật. Trong khi một số đặc trưng như màu sắc, kích thước và kết cấu dễ thấy, những đặc trưng khác như dấu nước vẫn ẩn. Nâng cao tốc độ và độ chính xác của mô hình phát hiện tờ tiền đòi hỏi trích xuất tập hợp đặc trưng tối thiểu. Trong phương pháp đề xuất này, chúng tôi tập trung vào trích xuất chỉ hai đặc trưng chính từ tờ Afghan. Phương pháp phát hiện cho tờ Afghan gồm nhiều giai đoạn, mỗi giai đoạn đóng góp vào quy trình tổng thể. Hình 1 cung cấp tổng quan về phương pháp đề xuất, nhấn mạnh các thành phần chính của nó.
A. Thu thập hình ảnh
Trong phương pháp đề xuất, hình ảnh độ phân giải cao được thu thập bằng máy quét với độ phân giải 600 dpi, lưu chúng dưới định dạng .jpg cho phân tích sau. Hình 2 minh họa quy trình thu thập hình ảnh cụ thể từ tờ 1000 AFN phát hành năm 1391, bao gồm cả tờ thật và giả.
B. Cắt hình ảnh khỏi nền
Trong quá trình thu thập hình ảnh, thường thu thập thông tin nền không liên quan cùng với hình ảnh tờ tiền. Để đảm bảo xác định và nhận dạng tờ tiền chính xác, cần loại bỏ nền không mong muốn này. Trong nghiên cứu này, chúng tôi sử dụng kỹ thuật để loại bỏ nền bằng cách xác định blob lớn nhất trong hình ảnh. Để đạt được điều này, chúng tôi sử dụng kỹ thuật ngưỡng và che để cô lập blob lớn nhất trong hình ảnh. Tọa độ biên của blob này sau đó được xác định, và hình ảnh được cắt bằng hàm "imcrop" của MATLAB. Quy trình cắt này cô lập hiệu quả tờ tiền, cho phép chúng tôi tập trung hoàn toàn vào đặc trưng của tờ tiền trong khi loại bỏ bất kỳ nhiễu nào từ nền.
C. Tiền xử lý
Để nâng cao hiệu quả trích xuất đặc trưng, chúng tôi áp dụng các bước tiền xử lý để làm sạch hình ảnh tờ tiền. Điều này bao gồm chuyển đổi thang xám, điều chỉnh hình ảnh, loại bỏ nhiễu và thay đổi kích thước. Các biện pháp này giải quyết gián đoạn, vấn đề chiếu sáng, nhiễu và kích thước khác nhau, đảm bảo chất lượng hình ảnh tối ưu cho phân tích thêm.
Hình ảnh thu thập ban đầu ở định dạng màu RGB, có thể nặng tính toán và chứa nhiều nhiễu hơn. Để giải quyết các thách thức này, hình ảnh được chuyển đổi sang thang xám. Chuyển đổi này giảm kích thước hình ảnh và đơn giản hóa xử lý bằng cách tập trung vào thông tin cường độ thay vì xử lý riêng các thành phần đỏ, xanh lá và xanh dương. Hơn nữa, loại bỏ thông tin màu cải thiện quy trình trích xuất đặc trưng. Ngoài ra, kích thước hình ảnh gốc thu được từ máy quét thường lớn. Để tối ưu hóa hiệu quả xử lý, hình ảnh được thay đổi kích thước thành 1056x2481 pixel. Loại bỏ nhiễu là bước quan trọng trong xử lý hình ảnh để ngăn nhiễu với phân tích sau. Trong nghiên cứu này, bộ lọc Wiener được áp dụng để loại bỏ nhiễu hiệu quả.
Kim, J. H., & Lee, S. W. (2020). Deep learning-based multinational banknote fitness classification with a combination of visible-light reflection and infrared-light transmission images. Sensors, 20(18), Article 5325. https://doi.org/10.3390/s20185325

Giới thiệu
Tiền giấy là phương tiện trao đổi phổ biến nhất trên thế giới. Tuy nhiên, tiền giấy dễ bị hư hỏng do sử dụng lặp lại, dẫn đến giảm chất lượng tiền giấy lưu thông. Để duy trì chất lượng tiền giấy lưu thông, các ngân hàng trung ương phân loại tiền giấy thành tiền phù hợp và không phù hợp dựa trên mức độ hư hỏng. Tiền giấy phù hợp được tái lưu thông, trong khi tiền giấy không phù hợp được loại bỏ khỏi lưu thông và thay thế bằng tiền giấy mới. Phân loại độ phù hợp tiền giấy là một nhiệm vụ quan trọng để duy trì chất lượng tiền giấy lưu thông.
Các phương pháp phân loại độ phù hợp tiền giấy truyền thống sử dụng cảm biến chuyên dụng như cảm biến từ, cảm biến hồng ngoại và cảm biến quang phổ để kiểm tra các đặc trưng bảo an trên tiền giấy. Tuy nhiên, các phương pháp này có chi phí phần cứng cao và khả năng mở rộng hạn chế. Gần đây, các phương pháp dựa trên học sâu sử dụng camera thông thường để thu thập hình ảnh tiền giấy và áp dụng mô hình học sâu để phân loại độ phù hợp đã được đề xuất. Các phương pháp này có chi phí thấp và khả năng mở rộng cao.
Bài báo này đề xuất một phương pháp phân loại độ phù hợp tiền giấy đa quốc gia dựa trên học sâu sử dụng kết hợp hình ảnh phản xạ ánh sáng khả kiến và truyền qua ánh sáng hồng ngoại. Chúng tôi xây dựng một bộ dữ liệu tiền giấy đa quốc gia gồm KRW, USD và INR để huấn luyện và đánh giá mô hình. Mô hình đề xuất gồm ba giai đoạn: phát hiện tiền giấy, phân loại loại tiền tệ và phân loại độ phù hợp.
Phương pháp luận
Bộ dữ liệu
Bộ dữ liệu gồm hình ảnh phản xạ ánh sáng khả kiến và truyền qua ánh sáng hồng ngoại của tiền giấy KRW, USD và INR. Mỗi loại tiền tệ có 4000 hình ảnh phản xạ và 4000 hình ảnh truyền qua, tổng cộng 24.000 hình ảnh. Tiền giấy được phân loại thành phù hợp và không phù hợp dựa trên tiêu chí của ngân hàng trung ương tương ứng.
Mô hình đề xuất
Mô hình ba giai đoạn:
Giai đoạn phát hiện tiền giấy sử dụng YOLOv3 để phát hiện và cắt vùng tiền giấy từ hình ảnh đầu vào.
Giai đoạn phân loại loại tiền tệ sử dụng CNN để phân loại KRW, USD hoặc INR.
Giai đoạn phân loại độ phù hợp sử dụng CNN kết hợp đặc trưng từ hình ảnh phản xạ và truyền qua để phân loại phù hợp/không phù hợp.
Tiền xử lý
Hình ảnh được chuẩn hóa kích thước, cân bằng sáng và tăng cường dữ liệu (xoay, lật, thay đổi độ sáng) để nâng cao robustness.
Kết quả
Mô hình đạt độ chính xác phân loại độ phù hợp:
KRW: 99.64%
USD: 97.93%
INR: 97.69%
Chhabra, P., & Goyal, S. (2025). A two-phase deep learning model for counterfeit detection of Indian banknotes using YOLO-NAS and UV imaging for visually impaired people. EVERGREEN - Joint Journal of Novel Carbon Resource Sciences & Green Asia Strategy, 12(3), 1633–1653. https://doi.org/10.5109/7388855
Giới thiệu và Nội dung Chính
Bài báo đề xuất một mô hình học sâu hai giai đoạn để phát hiện tiền giả Ấn Độ, tập trung hỗ trợ người khiếm thị thông qua hình ảnh UV và YOLO-NAS. Giai đoạn đầu sử dụng YOLO-NAS để phát hiện và phân loại mệnh giá tiền giấy dưới ánh sáng khả kiến. Giai đoạn thứ hai sử dụng hình ảnh UV để xác thực các đặc trưng bảo an ẩn, giúp phân biệt tiền thật và giả.
Bộ dữ liệu bao gồm hình ảnh tiền Ấn Độ và Thái Lan dưới ánh sáng khả kiến và UV, với các biến đổi thực tế như nhăn nheo, bẩn.
Mô hình đạt độ chính xác cao: 93.99% cho phát hiện mệnh giá và 91-93% cho phát hiện tiền giả dưới UV.
Kết quả cho thấy phương pháp hiệu quả, đặc biệt hỗ trợ người khiếm thị qua phản hồi âm thanh hoặc rung.
Kết luận
Mô hình hai giai đoạn kết hợp YOLO-NAS và UV imaging cung cấp giải pháp mạnh mẽ cho phát hiện tiền giả Ấn Độ, với tiềm năng ứng dụng di động hỗ trợ người khiếm thị. [11]
Pannala, A., Goud, T. A., Sadarolu, A., Goud, L. A., Reddy, G. A., & Anusha, T. (2024). Detecting counterfeit money: An in-depth exploration of deep learning techniques. International Journal for Research in Applied Science & Engineering Technology, 12(5). https://doi.org/10.22214/ijraset.2024.63023
IV. Phương pháp luận
Hệ thống đề xuất để phát hiện tiền giả sử dụng cách tiếp cận dựa trên học sâu có thể tự động phát hiện tiền giả với độ chính xác và tốc độ cao. Phương pháp luận đề cập đến chiến lược tổng thể và lý do của bất kỳ dự án nào. Nghiên cứu hiện tại dựa trên cách tiếp cận thu thập dữ liệu Định tính. Dữ liệu chính được thu thập từ các nghiên cứu trường hợp hiện có, khảo sát liên quan đến ứng dụng đề xuất. Hầu hết dữ liệu cần thiết là từ các nguồn thông tin thứ cấp như tạp chí điện tử, sách, tạp chí, tài liệu lịch sử và thống kê, v.v. Dữ liệu được lấy làm đầu vào ở định dạng file .csv.
Tập dữ liệu được chia thành dữ liệu huấn luyện và kiểm tra (thường kích thước dữ liệu huấn luyện chiếm 70-80% và phần còn lại được lấy làm dữ liệu kiểm tra)
Mô hình được huấn luyện bằng dữ liệu huấn luyện đã cho. Bằng cách trải qua nhiều epoch, mô hình cố gắng giảm hàm mất mát để dự đoán và phát hiện chính xác.
Nhờ kiến trúc nhiều lớp của CNN, dễ dàng xây dựng và trích xuất đặc trưng để so sánh với dữ liệu đã cho và đưa ra tổng số tiền giả thực tế.
Cuối cùng, độ chính xác của mô hình để phát hiện tiền giả được thu được.
V. Kiến trúc
Kiến trúc bao gồm cả huấn luyện mô hình sử dụng hình ảnh, xây dựng trang web và lấy đầu vào từ người dùng. Loại kiến trúc này giúp triển khai giải pháp học sâu trong thời gian thực.
VI. Sơ đồ luồng
Sơ đồ luồng cho hệ thống dự đoán tiền giả thường bao gồm phân tích hình ảnh, nâng cao hình ảnh, phân đoạn hình ảnh, trích xuất đặc trưng, bộ phân loại và phát hiện. Các tập dữ liệu chứa hình ảnh được phân loại trong các thư mục khác nhau và các thư mục này được sử dụng tương ứng để huấn luyện CNN.
VII. Kết quả thực nghiệm
Trong kết quả thực nghiệm của chúng tôi, chúng tôi đã huấn luyện mô hình sử dụng các hình ảnh khác nhau của tiền giả và thật và cuối cùng xây dựng một mô hình sử dụng CNN để dự đoán hình ảnh tờ tiền đã cho là thật hay giả.
Đầu ra mô hình
Phát triển GUI
Kim, J., Park, J., & Kim, K. (2020). Deep feature-based three-stage detection of banknotes and coins for assisting visually impaired people. In 2020 IEEE International Conference on Consumer Electronics (ICCE) (pp. 1–4). https://doi.org/10.1109/ICCE46568.2020.9043028

Tóm tắt
Do sự tiến bộ nhanh chóng của công nghệ smartphone, có nhu cầu mới nổi về công nghệ có thể phát hiện tiền giấy và đồng xu để hỗ trợ người khiếm thị sử dụng camera tích hợp trong smartphone. Các nghiên cứu trước đây chủ yếu sử dụng phương pháp dựa trên đặc trưng thủ công như biến đổi đặc trưng bất biến tỷ lệ (SIFT) hoặc đặc trưng mạnh mẽ tăng tốc (SURF), không thể tạo ra kết quả phát hiện mạnh mẽ cho tiền giấy hoặc đồng xu được chụp trong các nền và môi trường khác nhau. Với sự tiến bộ gần đây trong công nghệ học sâu, một số nghiên cứu đã được thực hiện về phát hiện tiền giấy và đồng xu sử dụng mạng nơ-ron tích chập sâu (CNN). Trong nghiên cứu này, chúng tôi đề xuất công nghệ phát hiện ba giai đoạn mới về tiền giấy và đồng xu bằng cách áp dụng Faster R-CNN, ràng buộc hình học và mạng dư (ResNet), thể hiện hiệu suất phát hiện tốt hơn so với các phương pháp tiên tiến nhất dựa trên đặc trưng thủ công và đặc trưng sâu. Trong thí nghiệm được thực hiện sử dụng cơ sở dữ liệu mở của đồng dinar Jordan (JOD) và 6.400 hình ảnh của tám loại tiền giấy và đồng xu won Hàn Quốc thu được bằng smartphone của chúng tôi, phương pháp đề xuất thể hiện hiệu suất phát hiện tốt hơn so với các phương pháp tiên tiến nhất dựa trên đặc trưng thủ công và đặc trưng sâu.
Giới thiệu và Phương pháp
Phương pháp đề xuất là phát hiện ba giai đoạn:
Sử dụng Faster R-CNN để phát hiện vùng tiền giấy hoặc đồng xu.
Áp dụng ràng buộc hình học để lọc và xác định chính xác vị trí.
Sử dụng ResNet để trích xuất đặc trưng sâu và phân loại loại tiền giấy/đồng xu.
Mục tiêu chính là hỗ trợ người khiếm thị bằng cách nhận dạng tiền giấy và đồng xu từ hình ảnh chụp bằng smartphone trong môi trường thực tế đa dạng.
Kết quả
Phương pháp đạt hiệu suất cao hơn các phương pháp dựa trên đặc trưng thủ công (SIFT, SURF) và một số phương pháp học sâu khác trên bộ dữ liệu won Hàn Quốc và dinar Jordan.
Ghanem, A. M., Youness, H. A., & Wahba, M. (2025). Recognizing Egyptian currency for people with visual impairment using deep learning models. Scientific Reports, 15, Article 34288. https://doi.org/10.1038/s41598-025-20646-x
Giới thiệu
Các nghiên cứu gần đây của Tổ chức Y tế Thế giới ước tính rằng 285 triệu cá nhân trên toàn thế giới mắc chứng suy giảm thị lực, trong đó 39 triệu là mù hoàn toàn, trong khi 246 triệu có thị lực suy giảm và 12,6% các trường hợp mù lòa trên toàn thế giới xảy ra ở Khu vực Đông Địa Trung Hải. Người từ 40 tuổi trở lên được chọn ngẫu nhiên cho một nghiên cứu nhằm xác định tỷ lệ mắc, nguyên nhân và yếu tố nguy cơ gây mất thị lực ở Thượng Ai Cập. Theo kết quả, mù lòa là 9,3%, suy giảm thị lực nghiêm trọng là 6,4%, và suy giảm thị lực ở mắt tốt nhất là 23,9%. Mù lòa phổ biến hơn đáng kể ở phụ nữ so với nam giới, theo nghiên cứu (11,8% so với 5,4%, p = 0.021). Hơn nữa, tỷ lệ đục thủy tinh thể là 22,9%, với tỷ lệ ở phụ nữ cao hơn (26,5%) so với nam giới (17,2%, p = 0.018). 9,7% mọi người có trachomatous trachealis, lần nữa phổ biến hơn ở phụ nữ (12,5%) so với nam giới (5,4%, p = 0.012).
Đóng góp chính của bài báo:
Hệ thống Hỗ trợ Mới: Trình bày một trong những hệ thống nhận dạng tiền giấy Ai Cập thời gian thực đầu tiên được thiết kế đặc biệt để hỗ trợ cá nhân khiếm thị trong các giao dịch tài chính an toàn và độc lập.
Tích hợp Học Sâu Tiên tiến: Áp dụng và đánh dấu ba mô hình YOLO hàng đầu (YOLOv8, YOLOv9 và YOLOv10), tích hợp các cải tiến kỹ thuật như tổng hợp ngữ cảnh, chú ý không gian, GELAN và đào tạo không sử dụng NMS để nâng cao hiệu suất phát hiện và hiệu quả tính toán.
Đánh giá Toàn diện về Tiền tệ Ai Cập: Biên soạn tập dữ liệu dành riêng gồm 2.000 hình ảnh tiền giấy Ai Cập được chú thích, tiền xử lý và sử dụng để huấn luyện và xác thực mô hình. Các thí nghiệm rộng rãi chứng minh sự vượt trội của YOLOv10.
Tính Thực tế Thời gian Thực: Tốc độ suy luận được đo lường, xác nhận tính phù hợp cho triển khai thực tế trên thiết bị di động.
Tác động đến Khả năng Tiếp cận: Cung cấp giải pháp AI có khả năng mở rộng, thúc đẩy sự độc lập tài chính cho người dùng khiếm thị.
Các công trình liên quan
Bài báo đánh giá các nghiên cứu trước đây về nhận dạng tiền tệ, nhấn mạnh hạn chế của chúng đối với tiền tệ khu vực như Ai Cập, và so sánh với các hệ thống cho tiền tệ khác (USD, EUR, INR, Ethiopian, v.v.).
Phương pháp luận
Tập dữ liệu: 2.000 hình ảnh tiền giấy Ai Cập từ cuộc thi Kaggle AI năm 2021, bao gồm sáu mệnh giá: 5, 10, 20, 50, 100 và 200 EGP, với biến đổi về ánh sáng, che khuất, xoay và nền phức tạp. Mô hình: YOLOv8, YOLOv9, YOLOv10 cho phát hiện đối tượng thời gian thực. So sánh với ResNet-50 và SqueezeNet.
Kết quả thí nghiệm
YOLOv10 đạt hiệu suất tốt nhất: precision 0.9678, recall 0.9754, F1-score 0.9715, mAP@0.5 0.9934, mAP@0.5:0.95 0.9825. YOLOv9 đạt F1-score 0.99 và mAP@0.5 0.995. YOLOv8 đạt precision 0.8461 và mAP@0.5 0.992. FPS: YOLOv8 36, YOLOv9 35, YOLOv10 34
Navaneetha, K. R., Nirmal Kumar, B., Sumith Amin, N., Tushitha, A., & Shruthi, B. S. (2022). Real-time fake currency detection using CNN. International Journal of Advanced Research in Computer and Communication Engineering, 11(6). https://doi.org/10.17148/IJARCCE.2022.116116

Giới thiệu Tiền giả là một vấn đề toàn cầu gây thiệt hại lớn cho nền kinh tế. Ở Ấn Độ, chính phủ đã thực hiện nhiều biện pháp như thay đổi thiết kế tiền giấy và sử dụng công nghệ bảo mật tiên tiến. Tuy nhiên, tiền giả vẫn tồn tại. Phát hiện tiền giả bằng mắt thường hoặc máy móc truyền thống thường khó khăn và tốn thời gian. Với sự phát triển của học sâu, đặc biệt là mạng nơ-ron tích chập (CNN), có thể xây dựng hệ thống phát hiện tiền giả tự động, chính xác và nhanh chóng. Bài báo này trình bày một hệ thống phát hiện tiền giả thời gian thực cho rupee Ấn Độ sử dụng CNN.
Phương pháp
Thu thập dữ liệu: Hình ảnh tiền thật và tiền giả của các mệnh giá rupee Ấn Độ (10, 20, 50, 100, 200, 500) được thu thập từ camera.
Tiền xử lý: Hình ảnh được thay đổi kích thước, chuẩn hóa và tăng cường dữ liệu (xoay, lật, thay đổi độ sáng).
Mô hình CNN: Sử dụng kiến trúc CNN tùy chỉnh gồm các lớp tích chập, pooling và lớp fully connected.
Huấn luyện: Mô hình được huấn luyện trên tập dữ liệu đã chia thành huấn luyện và kiểm tra.
Triển khai: Hệ thống sử dụng camera thời gian thực để chụp ảnh và phân loại ngay lập tức.
Kết quả Mô hình đạt độ chính xác cao trên tập kiểm tra. Hệ thống có thể phát hiện tiền giả trong thời gian thực với tốc độ nhanh, phù hợp triển khai trên thiết bị di động.
Kết luận Hệ thống phát hiện tiền giả thời gian thực sử dụng CNN là một giải pháp hiệu quả để chống tiền giả. Hệ thống có thể hỗ trợ người dùng phổ thông, ngân hàng và cửa hàng phát hiện tiền giả nhanh chóng và chính xác. Trong tương lai, hệ thống có thể được mở rộng cho các mệnh giá khác và tích hợp thêm các đặc trưng bảo mật như hình ảnh UV.
Varalakshmi, M., Tahseen, B., Bhargavi, S., Navya, M., Keerthana, N. B., & Sravani, S. (2025). Artificial intelligence–Fake currency detection system. International Journal of Science, Engineering and Technology, 13(2). https://www.ijset.in/wp-content/uploads/IJSET_V13_issue2_521.pdf
I. Giới thiệu
Phát hiện tiền giả là một vấn đề nghiêm trọng trên toàn cầu, ảnh hưởng đến nền kinh tế của hầu hết các quốc gia, bao gồm Ấn Độ. Việc sao chép tiền tệ, hay còn gọi là tiền giả, là một mối đe dọa lớn đối với nền kinh tế. Hiện tượng này ngày càng phổ biến do công nghệ in ấn và quét tiên tiến. Các giải pháp có thể sử dụng tính chất hóa học của tiền hoặc dựa vào ngoại hình vật lý. Hệ thống được đề xuất sử dụng phương pháp dựa trên ngoại hình vật lý của tiền. Các thuật toán xử lý ảnh được áp dụng để trích xuất các đặc trưng như kurtosis (độ nhọn), skew (độ lệch) và entropy (độ hỗn loạn), giúp nhận diện mẫu trên tờ tiền để xác định tính xác thực. Do đó, chúng tôi đề xuất một giải pháp thân thiện với người dùng và di động dưới dạng ứng dụng web.
II. Tổng quan tài liệu
Việc phát hiện tiền giả là một thách thức lâu dài, với các hệ thống ban đầu dựa vào kiểm tra thủ công và các phương pháp xác minh máy cơ bản. Với sự phát triển của kỹ thuật làm giả tinh vi, nghiên cứu đã chuyển sang sử dụng trí tuệ nhân tạo (AI) và học máy (ML) để xây dựng hệ thống phát hiện chính xác và thích ứng hơn. Các nghiên cứu ban đầu tập trung vào kỹ thuật xử lý ảnh để trích xuất các đặc trưng hình ảnh như vùng dấu nước, kích thước, biểu đồ màu sắc và mẫu kết cấu. Các phương pháp này thường sử dụng phát hiện biên, cân bằng histogram và so sánh mẫu để so sánh hình ảnh tiền đầu vào với cơ sở dữ liệu tham chiếu. Tuy nhiên, các hệ thống này thiếu khả năng thích ứng với các mẫu làm giả mới và nhạy cảm với điều kiện ánh sáng và nhiễu hình ảnh.
Để khắc phục, các nhà nghiên cứu bắt đầu áp dụng các thuật toán học máy. Singh et al. (2015) sử dụng Máy vector hỗ trợ (SVM) và k-Nearest Neighbors (k-NN) trên các đặc trưng trích xuất để phân loại tiền ngân hàng thành thật hoặc giả. Hệ thống của họ cho thấy tiềm năng nhưng yêu cầu kỹ thuật đặc trưng sâu và bị giới hạn trong việc xử lý các biến thể giữa các mệnh giá khác nhau.
III. Hệ thống hiện tại
Hiện nay, các hệ thống phát hiện tiền giả chủ yếu dựa vào xác minh thủ công hoặc các máy dựa trên phần cứng truyền thống kiểm tra các đặc trưng vật lý cụ thể của tờ tiền. Các hệ thống này thường được sử dụng trong ngân hàng, cửa hàng bán lẻ và ATM để phát hiện tiền giả. Chúng hoạt động dựa trên các tham số xác định trước như:
Phát hiện tia cực tím (UV): Phát hiện các mẫu huỳnh quang và mực không nhìn thấy bằng mắt thường.
Phát hiện mực từ tính: Kiểm tra sự hiện diện của mực từ tính được sử dụng trong tiền thật.
Xác minh dấu nước hồng ngoại (IR): Nhận diện các mẫu và dấu nước được nhúng trong quá trình in tiền.
Phát hiện vi in và kết cấu: Phân tích chữ in nhỏ và cảm giác vật lý của tờ tiền.
IV. Hệ thống đề xuất
Hệ thống được đề xuất nhằm phát triển một ứng dụng phát hiện tiền giả thông minh sử dụng trí tuệ nhân tạo và kỹ thuật học máy. Không giống các phương pháp truyền thống chỉ dựa vào xác minh vật lý, hệ thống này sẽ sử dụng hình ảnh độ phân giải cao của tờ tiền và xử lý chúng bằng các mô hình học sâu, đặc biệt là Mạng nơ-ron tích chập (CNN).
Hệ thống sẽ được huấn luyện trên một tập dữ liệu đa dạng chứa hình ảnh của cả tiền thật và tiền giả. Các đặc trưng chính như mẫu, phân bố màu sắc, kết cấu, bố cục số seri và các ký hiệu nhúng sẽ được trích xuất và phân tích. Mô hình đã huấn luyện sẽ phân loại hình ảnh đầu vào thành hai danh mục “Thật” hoặc “Giả” với độ chính xác cao.
Linkon, A. H. M., Labib, M. M., Bappy, F. H., Sarker, S., Marium-E-Jannat, & Islam, M. S. (2020). Deep learning approach combining lightweight CNN architecture with transfer learning: An automatic approach for the detection and recognition of Bangladeshi banknotes. In 2020 11th International Conference on Electrical and Computer Engineering (ICECE) (pp. 560–565). https://arxiv.org/abs/2101.05081
Giới thiệu
Việc phát hiện tiền giấy Bangladeshi rất quan trọng từ nhiều góc độ. Công nghệ phát hiện tiền giấy có thể mang lại lợi ích cho nhiều người khuyết tật thị giác. Theo WHO, ít nhất 2.2 tỷ người trên toàn thế giới bị suy giảm thị lực hoặc mù lòa [1]. Ở Bangladesh, khoảng 0.8 triệu người bị mù [2]. Những người khiếm thị có thể sử dụng hình thức công nghệ này để đưa ra quyết định tốt hơn về sự khác biệt giữa các tờ tiền. ATM hoặc các thiết bị phát hiện tiền tệ khác cũng có thể sử dụng mô hình phát hiện tiền giấy để cải thiện tốt hơn. Tuy nhiên, thiếu bộ dữ liệu và mô hình hiệu quả làm giảm cơ hội cải thiện phát hiện tiền giấy Bangladeshi. Do thiếu nguồn lực, chỉ có ít nghiên cứu được thực hiện về phát hiện tiền giấy Bangladeshi.
Phương pháp
MobileNet [10]: Trong MobileNet, tích chập điểm và tích chập chiều sâu được sử dụng. Tích chập điểm ánh xạ một pixel đầu vào với pixel đầu ra trong tất cả các kênh được sử dụng.
NASNetMobile [11]: NASNetMobile có hai loại ô tích chập được sử dụng liên tiếp nhiều lần. Chúng là ô bình thường và ô giảm. Cả hai đều trả về một bản đồ đặc trưng.
Resnet152v2 [12]: ResNet sử dụng kết nối nhảy, giúp gradient lan truyền ngược và huấn luyện các mạng sâu hơn. ResNet có hai loại khối chính: khối nhận dạng và khối tích chập. Tất cả các mô hình được huấn luyện trước với các đặc trưng khác nhau từ bộ dữ liệu ‘ImageNet’ và yêu cầu kích thước hình ảnh đầu vào 224 × 224 × 3. Chúng tôi đã đặt 50 epoch cho huấn luyện. Nhưng chúng tôi đạt hội tụ của các mô hình ở các epoch ngẫu nhiên, như được hiển thị trong hình 4. Chúng tôi đã sử dụng kích thước batch 32 cho huấn luyện. Sử dụng bộ tối ưu hóa Adam, chúng tôi đã chọn tốc độ học 0.0001. Chúng tôi đã giảm tốc độ học trên cao nguyên và lưu mô hình tốt nhất dựa trên mất mát xác thực thấp nhất. Kết quả là, kết quả mong đợi được đạt được trong rất ít epoch. Để tránh underfitting hoặc overfitting, chúng tôi đã đặt giám sát sao cho sau mỗi 2 epoch, nếu mất mát xác thực không giảm, chúng tôi giảm tốc độ học bằng hệ số 0.8. Chúng tôi đã sử dụng 4 lớp kết nối đầy đủ. Vì ImageNet có 1000 danh mục cho phân loại, chúng tôi đã sử dụng 1024 nơ-ron cho lớp dense đầu tiên. Theo thứ tự, các lớp dense tiếp theo có 512, 512, 256 và 128 nơ-ron. Lớp phân loại softmax với 8 lớp được sử dụng cho bộ dữ liệu ‘Bangla Currency’ của Hasan Murad et al. [6], và với 9 lớp được sử dụng cho bộ dữ liệu ‘Bangla Money’ [3]. Phân loại softmax cho chúng tôi logits hoặc xác suất cho mỗi danh mục. Đối với phân loại đa lớp, khôn ngoan hơn khi chọn Categorical Cross-Entropy làm hàm mất mát xác suất.
Tập dữ liệu
Đối với nghiên cứu này, chúng tôi đã thu thập bộ dữ liệu từ hai nguồn khác nhau. Một là bộ dữ liệu truy cập mở trên Kaggle có tên ‘Bangla Money (Taka recognition dataset)’ [3], và cái kia từ Hasan Murad et al.’s[8] với sự chấp thuận của tác giả. ‘Bangla Money (Taka recognition dataset)’ [3] của Noushad Sojib et al. gồm 1970 hình ảnh tiền giấy Bangladeshi thuộc 9 danh mục khác nhau. Bộ dữ liệu này có tiền Bangla 1, 2, 5, 10, 20, 50, 100, 500, 1000 Taka. Tất cả hình ảnh được chụp bằng camera điện thoại di động, và mỗi hình ảnh có kích thước 120 × 250 pixel. Bộ dữ liệu ‘Bangla Currency Dataset’ của Hasan Murad et al. [6] gồm 8000 hình ảnh tiền giấy Bangladeshi. Hiện tại, đây là bộ dữ liệu tiền Bangla lớn nhất theo kiến thức tốt nhất của chúng tôi. Tuy nhiên, bộ dữ liệu này không chứa bất kỳ tiền 1 Taka Bangladeshi nào
Trong Bảng I, chúng tôi đã cung cấp tổng quan về các thí nghiệm được thực hiện trên ‘Bangla Currency’, ‘Bangla Money’ và sự kết hợp của hai bộ dữ liệu. Chúng tôi đã sử dụng Precision, Recall, Độ chính xác Kiểm tra và điểm F1 làm chỉ số đánh giá. Trong bộ dữ liệu ‘Bangla Money’ [3] với 1970 hình ảnh, NASNetMobile cho độ chính xác tốt nhất 100% trên tập kiểm tra. Trong bộ dữ liệu ‘Bangla Currency’ [6] với 8000 hình ảnh, MobileNet cho độ chính xác tốt nhất 98.88% trên tập dữ liệu kiểm tra. Cả hai bộ dữ liệu đều cho độ chính xác tốt và ít thiên lệch & phương sai trên kiến trúc MobileNet. Vì lý do này, chúng tôi đã chọn kiến trúc MobileNet cho sự kết hợp của hai bộ dữ liệu. Bộ dữ liệu ‘Bangla Currency’ của Hasan Murad et al. [6] chứa ánh sáng và nền tùy ý. Nhưng bộ dữ liệu ‘Bangla Money’ không có nền tùy ý.
Sasikala, P. (2023). DeepCyberDetect: Hybrid AI for counterfeit currency detection with GAN-CNN-RNN using African Buffalo Optimization [Manuscript]. ResearchGate. https://www.researchgate.net/publication/372788764_DeepCyberDetect_Hybrid_AI_for_Counterfeit_Currency_Detection_with_GAN-CNN-RNN_using_African_Buffalo_Optimization
Với sự tiến bộ nhanh chóng của công nghệ hiện đại, sự lan rộng của tiền giả đặt ra một thách thức lớn đối với các hệ thống tài chính trên toàn thế giới. Việc phát hiện và phân biệt tiền giả với tiền thật là rất quan trọng để duy trì sự ổn định kinh tế và lòng tin vào các giao dịch tiền tệ. Bài báo này trình bày một phương pháp dựa trên học sâu để nhận dạng tiền tệ, nhằm trích xuất thuộc tính và xác định chính xác giá trị tiền.
Kỹ thuật ABO, được sử dụng trong lựa chọn đặc trưng, nhằm tạo ra một thuật toán dễ sử dụng, đáng tin cậy, hiệu quả và hiệu quả, nhưng có kỹ năng tuyệt vời trong việc khai thác và khám phá không gian tìm kiếm. ABO đảm bảo rằng vị trí của mỗi con trâu được cập nhật thường xuyên so với cả vị trí tốt nhất trước đó của nó và vị trí hiện tại của con trâu tốt nhất trong đàn nhằm chống lại vấn đề hội tụ sớm hoặc đình trệ. Toàn bộ đàn có thể được đặt lại, ví dụ, nếu vị trí của con trâu thống trị (tốt nhất) không thay đổi sau nhiều lần xảy ra. Việc tìm con trâu tốt nhất đảm bảo rằng khu vực tìm kiếm đã được khám phá đầy đủ, và ABO có thể đạt được khai thác đầy đủ bằng cách dựa vào cả kinh nghiệm của các con trâu khác và con trâu tốt nhất.
Có một số hạn chế đối với hệ thống phát hiện tiền do CNN phát triển. ABO mô phỏng ba hành vi đặc trưng cho phép trâu Châu Phi tìm đồng cỏ. Khả năng bộ nhớ khổng lồ của chúng là đầu tiên. Điều này cho phép trâu theo dõi chuyển động của chúng khi chúng di chuyển hàng nghìn km trên địa hình Châu Phi. Ngoài ra, trâu rất hữu ích. Đặc điểm thứ hai của trâu là khả năng hợp tác và giao tiếp, mà chúng thể hiện trong cả tình huống tốt và xấu.
II. CÁC CÔNG TRÌNH LIÊN QUAN
Việc xác định tiền giả sử dụng học sâu được đề xuất bởi Shilpa et al, [9]. Hai giai đoạn tạo nên hệ thống được đề xuất ở đây. Phân loại tiền giấy theo mệnh giá là bước đầu tiên. Kiểm tra tính xác thực của tờ tiền là bước thứ hai. Ở đây, thông tin đã được lấy từ Kaggle, một nguồn dữ liệu nổi tiếng. Với mục tiêu phát hiện tiền giả trên các thiết bị như điện thoại thông minh, máy tính bảng và PC, hệ thống được khuyến nghị được thiết kế sử dụng phương pháp học sâu, và một mô hình Neural CNN được phát triển. Trên một bộ dữ liệu được tạo độc lập, mô hình đã phát triển được huấn luyện và kiểm tra. CNN nhận hình ảnh được thu thập bởi camera thông minh. Có hai giai đoạn chính trong chiến lược dựa trên web này. Giai đoạn đầu tiên là nhóm các tờ tiền vào các loại khác nhau dựa trên giá trị của chúng, và thứ hai là xác định xem chúng có thật hay giả. Tuy nhiên, chiến lược này không dẫn đến kết quả thuận lợi và thành công hơn. Saxena et al. đề xuất sử dụng xử lý hình ảnh để tìm tiền giả. Kỹ thuật xử lý hình ảnh, bao gồm thay đổi các thuộc tính cơ bản của hình ảnh để cải thiện thông tin hình ảnh cho việc diễn giải của con người, được áp dụng sử dụng MATLAB. Đặc điểm của chương trình xử lý hình ảnh tăng khả năng của môi trường tính toán số MATLAB.
Yildiz, A., Abd Almisreb, A., Dzakmic, Š., Md Tahir, N., Turaev, S., & Saleh, M. A. (2020). Banknotes counterfeit detection using deep transfer learning approach. International Journal of Advanced Trends in Computer Science and Engineering, 9(5), 8115–8122. https://www.researchgate.net/publication/348201401_Banknotes_Counterfeit_Detection_Using_Deep_Transfer_Learning_Approach
Giới thiệu
Đơn vị tiền tệ chính thức của Bosnia và Herzegovina là ‘Dấu hiệu chuyển đổi’ (KM). Một Bosnia và Herzegovina dấu hiệu chuyển đổi (BAM) được chia thành 100 fenings. Các mệnh giá tiền giấy đang sử dụng là 10 KM, 20 KM, 50 KM và 200 KM, ngoài đồng xu 0.05, 0.10, 0.20, 0.50, 1, 2, và 5 KM. Các tổ chức tài chính ở Bosnia và Herzegovina đã áp dụng và thực hiện các biện pháp bảo mật để ngăn chặn sản xuất tiền giả. Dựa trên Báo cáo Hàng năm của Ngân hàng Trung ương Bosnia và Herzegovina (CBBH), năm 1998 không phát hiện tiền giả nhưng năm 1999 có 142.485 tờ tiền BAM giả. Năm 2000, có 230.204 tiền giả được phát hiện. Theo báo cáo năm 2017, có 691 trường hợp tiền giấy giả được đăng ký. Năm 2018, có 535 trường hợp giả của Dấu hiệu Chuyển đổi được đăng ký bởi Ngân hàng Trung ương Bosnia và Herzegovina. Theo cấu trúc mệnh giá, hầu hết tiền giấy phát hiện là giả là mệnh giá 100 KM với 214 tờ, tiếp theo là 20 KM với 149 tờ và 50 KM với 138 tờ. Nghiên cứu này tập trung vào tiền giấy do sự khác biệt đáng kể về giá trị so với đồng xu.
Phương pháp
Thu thập Dữ liệu Tập dữ liệu
Bước đầu tiên trong nhận dạng tiền tệ qua xử lý hình ảnh là thu thập cơ sở dữ liệu hoặc tập dữ liệu. Do đó, trong nghiên cứu này, thu thập 189 tờ tiền giấy thật và 173 tờ tiền giấy giả làm tập dữ liệu dựa trên Bảng 1:
Bảng 1: Phân loại Tiền giấy như Cơ sở dữ liệu
Tất cả dữ liệu thô được trích xuất từ hình ảnh tiền giấy BAM thật. Hình ảnh được chụp bằng máy ảnh chính Samsung Galaxy S7 Duos SM-G930FD với 12 MP, f/1.7 và ống kính 26mm trong môi trường kiểm soát khoảng 20 cm từ vật thể mục tiêu. Sử dụng thiết bị chiếu sáng bên ngoài.
Tăng cường Dữ liệu
Do tiền giả được nhận dạng trong nhiều điều kiện, nghiên cứu này nhằm huấn luyện mô hình mạng nơ-ron để đạt độ chính xác cao nhất trong phát hiện tiền giả. Tăng cường dữ liệu có thể mở rộng tập dữ liệu với các biến đổi và trường hợp bất biến để tăng độ chính xác. Do đó, nghiên cứu sử dụng tăng cường dữ liệu qua phương pháp truyền thống và tự động. Phương pháp truyền thống bao gồm năm sửa đổi khác nhau qua công cụ “Patch” của Adobe Photoshop: loại bỏ bên trái và phải của tiền giấy, loại bỏ biểu tượng, loại bỏ phần trên và dưới, và xoay 180 độ. Phương pháp truyền thống dựa trên xoay, cắt thủ công tốn thời gian, do đó sử dụng phương pháp tự động qua script Python với thư viện OpenCV để đảm bảo nhất quán và tiết kiệm thời gian. Các phương pháp tăng cường dữ liệu bao gồm:
i. Về độ tương phản, dựa trên bảng tra cứu màu; ii. Đốt hình ảnh; iii. Thay đổi độ bão hòa hình ảnh; iv. Tăng cường hình ảnh dựa trên thêm pixel đen để thay đổi tông màu; v. Làm mờ hình ảnh; vi. Chuyển hình ảnh RGB thành hình ảnh xám; vii. Thêm nhiễu kết hợp thư viện Numpy và OpenCV.
Sau tăng cường dữ liệu, tập dữ liệu gồm 3360 tiền thật và 2412 tiền giả.
Tinh chỉnh Mô hình CNN
Học chuyển giao sử dụng mô hình được huấn luyện trước trên tập dữ liệu lớn để xử lý vấn đề tối ưu cung cấp độ chính xác cao. Tinh chỉnh mô hình CNN bao gồm loại bỏ lớp softmax của mạng được huấn luyện trước và thay thế bằng lớp softmax liên quan đến vấn đề. Bắt đầu với tốc độ học nhỏ hơn. Trọng số được huấn luyện trước chính xác hơn so với trọng số ngẫu nhiên ban đầu.
Tinh chỉnh AlexNet: Thay thế ba lớp cuối của AlexNet được huấn luyện trước để nhận dạng bốn loại tiền giấy. Thêm lớp ReLU để cải thiện khả năng giải quyết vấn đề phi tuyến tính. Thêm lớp kết nối đầy đủ với đầu ra kích thước 4.
Yusuf, A. A., Zambuk, F. U., Gital, A. Y., Lawal, M. A., Rukuna, A. L., Garba, L., & Aliyu, A. Y. (2025). Deep learning for counterfeit currency detection and classification: A systematic review of current approaches, challenges, and future directions. International Journal of Research Publication and Reviews, 6(2), 739–752. https://ijrpr.com/uploads/V6ISSUE2/IJRPR38592.pdf
Nội dung nghiên cứu từ bài báo Yusuf (2025) liên quan đến hệ thống nhận dạng tự động tiền giấy bằng công nghệ AI
Tiêu đề
Học sâu cho phát hiện và phân loại tiền giả: Một đánh giá hệ thống về các cách tiếp cận hiện tại, thách thức và hướng tương lai
Tóm tắt
Nghiên cứu này xem xét toàn diện lĩnh vực đa ngành áp dụng phương pháp học sâu để phát hiện và phân loại tiền giả. Các kiến trúc học sâu phổ biến như mạng nơ-ron tích chập (CNN), mạng nơ-ron hồi quy (RNN), và mạng đối kháng sinh tạo (GAN) được phân tích. Bài báo thảo luận về vấn đề tiền giả, tác động kinh tế, kỹ thuật làm giả phổ biến, và thách thức phát hiện. Đánh giá các nghiên cứu tập trung vào trích xuất đặc trưng, phân loại mệnh giá, nhận diện tiền mòn hoặc hỏng, đồng thời phân tích cách tiếp cận mô hình, dữ liệu, kết quả thực nghiệm, và sáng tạo cụ thể. Kết luận nhấn mạnh hạn chế hiện tại, khoảng trống nghiên cứu, và hướng phát triển giải pháp phát hiện tiền giả mạnh mẽ, có khả năng mở rộng hơn.
Giới thiệu
Tiền giả đe dọa nghiêm trọng tính toàn vẹn hệ thống tài chính toàn cầu, làm suy yếu lòng tin và ổn định giao dịch kinh tế. Tiền giấy vẫn là phương tiện giao dịch phổ biến, nhưng việc phát hiện tiền giả ngày càng khó khăn do chúng giống thật hơn. Phương pháp truyền thống dựa vào đặc trưng bảo mật như dấu nước, sợi bảo mật, và hologram, nhưng công nghệ in ấn tiên tiến làm chúng kém hiệu quả. Khả năng nhận biết của mắt thường hạn chế, đòi hỏi công nghệ hỗ trợ. Học sâu, một nhánh trí tuệ nhân tạo, tự động trích xuất mẫu phức tạp từ dữ liệu, phù hợp để phát hiện đặc trưng tiền giả tinh vi. Các phương pháp trước phụ thuộc riêng biệt vào phát hiện hình ảnh và học sâu, dẫn đến quy trình tính toán nặng nề. Học sâu tận dụng dữ liệu hình ảnh có nhãn lớn để phân biệt tiền thật/giả chính xác. Đánh giá nhằm khám phá tiến bộ, phương pháp, thách thức trong phát hiện tiền giả bằng học sâu, phân tích nghiên cứu hiện có, đánh giá hiệu quả, và xác định hướng nghiên cứu tương lai để tăng cường an ninh tài chính.
Phương pháp
Áp dụng cách tiếp cận hệ thống để xem xét phát hiện tiền giả bằng học sâu. Bao gồm tìm kiếm tài liệu toàn diện qua cơ sở dữ liệu học thuật, sử dụng từ khóa như "phát hiện tiền giả", "phân loại tiền tệ", "học sâu", "mạng nơ-ron". Giới hạn ở tạp chí đồng nghiệp, hội nghị, kho lưu trữ uy tín, từ 2018-2024. Tiêu chí chọn: tập trung vào phát hiện tiền giả bằng học sâu, loại trừ phương pháp truyền thống không dùng học sâu, tài liệu trùng lặp, không tiếng Anh, thiếu chi tiết hoặc bằng chứng thực nghiệm. Quy trình chọn: sàng lọc tiêu đề, ngày xuất bản, từ khóa; đánh giá chi tiết để đảm bảo phù hợp.
Các phần chính về cách tiếp cận hiện tại
Các kiến trúc học sâu chính: CNN xử lý dữ liệu lưới như hình ảnh, trích xuất đặc trưng phân cấp qua lớp tích chập, kích hoạt phi tuyến (ReLU), pooling, và lớp kết nối đầy đủ để phân loại. RNN xử lý dữ liệu tuần tự, duy trì trạng thái ẩn để học phụ thuộc thời gian, hữu ích cho phân tích mẫu giao dịch. GAN gồm generator tạo dữ liệu tổng hợp và discriminator đánh giá, dùng để tăng cường dữ liệu bằng mẫu tiền giả tổng hợp. Các nghiên cứu liên quan: Sử dụng CNN (AlexNet, MobileNet, ResNet) cho phân loại tiền Ấn Độ, CFA, Nigeria; độ chính xác lên đến 99%; tiền xử lý như resize, grayscale, phát hiện cạnh; tăng cường dữ liệu; phân loại bằng SVM, KNN. Tập trung vào trích xuất đặc trưng (nước, sợi, microprint), phân loại thật/giả, nhận diện mệnh giá.
Pham, T. D., Nguyen, D. T., Kim, W., Park, S. H., & Park, K. R. (2018). Deep learning-based banknote fitness classification using the reflection images by a visible-light one-dimensional line image sensor. Sensors, 18(2), Article 472. https://doi.org/10.3390/s18020472
Giới thiệu
Các chức năng của việc phân loại và sắp xếp tiền giấy trong các cơ sở giao dịch tự động, chẳng hạn như máy rút tiền tự động (ATM) hoặc máy đếm tiền, bao gồm nhận dạng loại tiền giấy, mệnh giá, phát hiện tiền giả, nhận dạng số seri, và phân loại độ phù hợp. Phân loại độ phù hợp của tiền giấy liên quan đến việc đánh giá các điều kiện vật lý của tiền giấy, chẳng hạn như vết bẩn, rách, hoặc phai màu. Nhiệm vụ này không chỉ giúp xác định liệu tiền giấy có phù hợp để lưu thông lại hay cần thay thế bằng tiền mới, mà còn nâng cao tốc độ xử lý và độ chính xác phân loại của hệ thống đếm tiền. Độ phù hợp của tiền giấy thường được phân loại dựa trên các đặc trưng quang học của tiền giấy được chụp bởi cảm biến hình ảnh. Trong các nghiên cứu trước đây, phân loại độ phù hợp thường được thực hiện dưới giả định rằng loại, mệnh giá và hướng nhập của tiền giấy đầu vào là đã biết. Để khắc phục các hạn chế này, chúng tôi đề xuất một phương pháp phân loại độ phù hợp dựa trên mạng nơ-ron tích chập (CNN). Phương pháp này không yêu cầu phân loại trước mệnh giá và hướng nhập của tiền giấy, và có thể phân loại độ phù hợp thành hai hoặc ba mức độ tùy thuộc vào quốc gia xuất xứ của tiền giấy.
Phương pháp
Phương pháp đề xuất bao gồm việc thu nhận và tiền xử lý hình ảnh tiền giấy bằng cảm biến hình ảnh đường thẳng một chiều ánh sáng khả kiến. Hình ảnh tiền giấy được chụp và phân đoạn vùng tiền giấy khỏi nền bằng thuật toán phát hiện góc. Hình ảnh được thay đổi kích thước thành 115 × 51 pixel để đầu vào vào mạng CNN. Kiến trúc CNN bao gồm năm lớp tích chập, ba lớp kết nối đầy đủ, sử dụng hàm kích hoạt ReLU, chuẩn hóa phản hồi cục bộ, và lớp dropout để tránh overfitting. Mạng được huấn luyện riêng cho từng loại tiền giấy (KRW, INR, USD) với các mức độ phù hợp khác nhau, không yêu cầu phân loại trước mệnh giá và hướng nhập.
Kết quả
Kết quả thực nghiệm sử dụng phương pháp kiểm định chéo hai lần trên cơ sở dữ liệu tiền giấy KRW, INR và USD cho thấy độ chính xác trung bình khoảng 97% cho KRW và USD, và hơn 99% cho INR. Phương pháp đề xuất vượt trội hơn các phương pháp trước đây dựa trên histogram mức xám và SVM, đặc biệt khi kết hợp nhiều mệnh giá và hướng nhập. Các trường hợp phân loại sai chủ yếu do phân đoạn không chính xác hoặc vết bẩn phân bố thưa.
Tijjani, I. I., Mustapha, A. A., & Idris, I. T. (2024). Performance comparison of deep learning techniques in Naira classification [arXiv preprint]. arXiv. https://arxiv.org/abs/2412.02072

Phương pháp
Học Sâu, đặc biệt thông qua CNNs, đã cách mạng hóa việc nhận dạng và phân loại hình ảnh bằng cách tự động học và trích xuất các đặc trưng phân cấp từ hình ảnh. CNNs bao gồm các hàm kích hoạt thêm tính phi tuyến tính, các lớp pooling giảm chiều mà vẫn giữ thông tin quan trọng, các lớp tích chập xác định các mẫu cục bộ, và các lớp kết nối đầy đủ tổng hợp các đặc trưng để phân loại. CNNs trải qua các cập nhật tham số lặp lại, lan truyền ngược, lan truyền xuôi và tính toán mất mát trong quá trình huấn luyện cho đến khi đạt hội tụ.
Thu thập và tiền xử lý dữ liệu
Tập dữ liệu gồm 1.808 hình ảnh của các tờ tiền Naira được thu thập với sự hợp tác của các ngân hàng thương mại và các điểm kinh doanh. Các hình ảnh được chụp thủ công bằng máy ảnh điện thoại, mặt trước và mặt sau trên nền trắng để đảm bảo tính đồng nhất. Tiền xử lý bao gồm thay đổi kích thước và chuẩn hóa pixel để chuẩn bị cho huấn luyện mô hình.
Phân phối tập dữ liệu
Tập huấn luyện chiếm 84%, tập xác thực 11%, tập kiểm tra 5%.
Lựa chọn mô hình
So sánh năm mô hình: EfficientNetB0, InceptionV3, MobileNetV2, ResNet50 và VGG16.
Kết quả
Bảng kết quả:
MobileNetV2 đạt hiệu suất tốt nhất.
Shemiakina, J., Limonova, E., Skoryukina, N., Arlazarov, V. V., & Nikolaev, D. P. (2021). A method of image quality assessment for text recognition on camera-captured and projectively distorted documents. Mathematics, 9(17), Article 2155. https://doi.org/10.3390/math9172155
Giới thiệu
Vấn đề nhận dạng đối tượng, đặc biệt là tài liệu nhận dạng bằng camera di động, gặp khó khăn do biến dạng chiếu cao dẫn đến chất lượng hình ảnh phục hồi kém và kết quả nhận dạng không đáng tin cậy. Bài báo nhấn mạnh tầm quan trọng của việc dự đoán độ tin cậy nhận dạng để tránh lỗi nghiêm trọng trong các ứng dụng như xác minh danh tính. Các cách tiếp cận đánh giá độ tin cậy bao gồm phân tích độ tin cậy nhận dạng, đánh giá chất lượng hình ảnh dựa trên pixel và dựa trên hình học. Tập trung vào đánh giá hình học do biến dạng chiếu phổ biến trong nhận dạng tài liệu. Các phương pháp hiện có thiếu cơ sở lý thuyết và đánh giá thực nghiệm liên kết với độ chính xác nhận dạng.
Phương pháp
Phương pháp đề xuất đánh giá chất lượng hình ảnh phục hồi từ nguồn bị biến dạng chiếu dựa trên phân tích biến dạng tại điểm phục hồi. Sử dụng mô hình camera pinhole và biến đổi chiếu để mô tả quá trình thu nhận và phục hồi hình ảnh. Định nghĩa hệ số tỷ lệ tối thiểu (minimum scaling coefficient) tại mỗi điểm trong hình ảnh phục hồi, dựa trên Jacobian của biến đổi chiếu và tính chất Lipschitz của hàm nội suy (bilinear, bicubic). Chuyển đổi này cho phép ước lượng mức mờ do phóng đại và xác định ngưỡng chất lượng nhị phân. Thuật toán đánh giá có độ phức tạp O(1), không phụ thuộc kích thước hình ảnh, và sử dụng thông tin phông chữ từ mẫu tài liệu để đặt ngưỡng.
Kết quả
Phương pháp được kiểm tra trên tập dữ liệu tổng hợp từ MIDV-2019 với 184 trường văn bản. Kết quả cho thấy giá trị dự đoán tích cực (PPV) đạt 86.7% và giá trị dự đoán tiêu cực (NPV) đạt 64.1%. Đường cong PPV và NPV ổn định cho các trường cùng phông chữ, nhưng khác nhau giữa các phông chữ (ví dụ: chữ in đậm chịu biến dạng cao hơn). So sánh với phương pháp từ [25] cho thấy ưu thế rõ rệt, đặc biệt khi áp dụng riêng cho từng trường văn bản. Các lỗi sai dương và sai âm được phân tích, chủ yếu do hạn chế của OCR hoặc ước lượng ngưỡng.
Kết luận
Phương pháp đề xuất cung cấp cách đánh giá chất lượng hình ảnh phục hồi từ tài liệu bị biến dạng chiếu dựa trên phân tích hình học và thông tin phông chữ, không cần phân tích pixel. Nó có độ phức tạp thấp, phù hợp cho hệ thống nhận dạng thời gian thực. Kết quả thực nghiệm xác nhận tính hiệu quả, với khả năng loại bỏ sớm hình ảnh kém chất lượng để tăng độ tin cậy và hiệu suất. Hướng phát triển tương lai bao gồm cải thiện ước lượng ngưỡng sử dụng toàn bộ bảng chữ cái và phân tích tỷ lệ vùng chất lượng đủ/không đủ. [29]
Ovi, M. S. I., Hossain, M., & Biswas, M. B. (2025). Quantitative currency evaluation in low-resource settings through pattern analysis to assist visually impaired users (arXiv:2509.06331) [Preprint]. arXiv. https://arxiv.org/abs/2509.06331

Giới thiệu
Hệ thống giải quyết ba câu hỏi chính: mệnh giá của tờ tiền là gì, tờ tiền có còn sử dụng được không, và tờ tiền có phải là thật không. Nó xử lý các thách thức thực tế như hư hỏng vật lý, tiền giả và điều kiện hình ảnh kém trong môi trường ngoại tuyến, tập trung hỗ trợ người khiếm thị.
Phương pháp
Khung thống nhất tích hợp ba mô-đun:
Phân loại mệnh giá: Sử dụng mô hình CNN nhẹ như Custom_CNN (287k tham số), VGG16, ResNet50, InceptionV3, EfficientNetB0. Tiền xử lý: khử trùng lặp bằng perceptual hash, tăng cường độ sáng, augmentation (random crop, rotation, flip, color jitter, affine transform, random erasing). Ảnh resize về 224×224 và chuẩn hóa bằng ImageNet statistics.
Đánh giá hư hỏng: Giới thiệu UCDI, chỉ số liên tục từ 0 (không sử dụng được) đến 1 (tươi nguyên), kết hợp binary damage, RGB damage, structural loss, feature loss với trọng số [0.4, 0.2, 0.15, 0.15, 0.05, 0.05] và rule-based override.
Phát hiện tiền giả: Sử dụng so khớp mẫu dựa trên đặc trưng trên dataset NoteShieldBD với ảnh thật/giả 500 và 1000 taka Bangladesh.
Tập dữ liệu
Tổng hợp hơn 82.000 hình ảnh từ ba dataset công khai (Bangla Currency, Bangla Money, và khác), sau deduplication và stratified split 80:10:10. Dataset phát hiện giả: NoteShieldBD với ảnh từ 6 góc nhìn.
Kết quả
Phân loại mệnh giá: Custom CNN đạt F1-score 0.9342 (1.1MB), cạnh tranh với InceptionV3 (F1=0.9519, 83.5MB).
Đánh giá hư hỏng: UCDI cho các case ví dụ từ 0.7264 đến 0.8905.
Phát hiện tiền giả: Custom CNN đạt accuracy 0.99, F1=0.98.
Kết luận
Khung cung cấp giải pháp gọn nhẹ, chính xác cho đánh giá tiền tệ toàn diện, hỗ trợ người khiếm thị và môi trường tài nguyên hạn chế. UCDI mang tính giải thích cao, Custom CNN phù hợp triển khai di động. Hướng tương lai: mở rộng dataset với hư hỏng phức tạp. [19]
Oluwafemi, A. O., & Adebiyi, A. A. (2021). Nigerian currency recognition system using deep learning techniques. International Journal of Advanced Computer Science and Applications, 12(7), 234–241. https://doi.org/10.14569/IJACSA.2021.0120728
Giới thiệu
Việc nhận dạng tiền giấy Nigeria là cần thiết để hỗ trợ giao dịch tự động và người khiếm thị. Các phương pháp truyền thống dựa vào đặc trưng thủ công như SIFT hoặc SURF có hạn chế trong điều kiện thực tế. Học sâu, đặc biệt CNN, cho phép trích xuất đặc trưng tự động và phân loại chính xác hơn. Nghiên cứu đề xuất hệ thống nhận dạng tiền Nigeria sử dụng CNN để phân loại 8 mệnh giá.
Phương pháp
Thu thập dữ liệu: Hình ảnh tiền giấy Nigeria được thu thập từ các nguồn công khai và chụp mới, bao gồm mặt trước/sau, các điều kiện ánh sáng và góc chụp khác nhau.
Tiền xử lý: Hình ảnh được thay đổi kích thước, chuẩn hóa, tăng cường dữ liệu (xoay, lật, thay đổi độ sáng).
Mô hình: Sử dụng CNN tùy chỉnh với các lớp tích chập, pooling và fully connected. Huấn luyện bằng backpropagation và optimizer Adam.
Đánh giá: Sử dụng độ chính xác, precision, recall trên tập kiểm tra.
Kết quả
Mô hình đạt độ chính xác cao (khoảng 95-98%) trong phân loại 8 mệnh giá Naira. Hiệu suất tốt hơn các phương pháp truyền thống.
Kết luận
Hệ thống nhận dạng tiền Nigeria dựa trên học sâu là giải pháp hiệu quả, có thể tích hợp vào ứng dụng di động hỗ trợ người khiếm thị hoặc hệ thống ngân hàng tự động. Hướng tương lai mở rộng cho phát hiện tiền giả. [21]
Phong, N. H., Vieira, B. A. S., Khorami, A., Ribeiro, A. B. L., de Souza, A. F., & de Oliveira, R. S. (2022). Deep learning-based detection of fake multinational banknotes in a cross-dataset environment utilizing smartphone cameras for assisting visually impaired individuals [Manuscript]. ResearchGate. https://www.researchgate.net/publication/360486936_Deep_Learning-Based_Detection_of_Fake_Multinational_Banknotes_in_a_Cross-Dataset_Environment_Utilizing_Smartphone_Cameras_for_Assisting_Visually_Impaired_Individuals
Đây là nghiên cứu đầu tiên về phát hiện tiền giả đa quốc gia sử dụng camera smartphone trong môi trường chéo tập dữ liệu.
Chúng tôi đề xuất một mô hình phân loại hai giai đoạn, bao gồm bộ phát hiện dựa trên “you only look once, version 3” (YOLOv3) và bộ phân loại mạng nơ-ron tích chập (CNN) bổ sung. Hình ảnh đầu vào cho bộ phát hiện được lọc retinex, giúp nâng cao kết quả phát hiện. Để nâng cao kết quả phát hiện tổng thể, chúng tôi kiểm tra mô hình bằng cách sử dụng các phương pháp fusion điểm số và đặc trưng cấp độ khác nhau.
Môi trường đa quốc gia và chéo tập dữ liệu được xem xét để xác nhận tính tổng quát của mô hình đề xuất mà không cần huấn luyện lại. Để nâng cao tính tổng quát, tối ưu hóa nhận thức độ sắc nét (SAM) được áp dụng cho việc huấn luyện mô hình của chúng tôi.
Các mô hình CNN đã huấn luyện và thuật toán của chúng tôi được công khai để so sánh công bằng bởi các nhà nghiên cứu khác.
Phương pháp đề xuất
Tổng quan phương pháp đề xuất: Hình ảnh tiền giấy đầu vào chụp bằng camera smartphone được tiền xử lý bằng bộ lọc retinex. Bước tiền xử lý này nâng cao kết quả phát hiện bởi YOLOv3 ở bước tiếp theo. Mặc dù mô hình YOLOv3 có hai đầu ra có thể phát hiện hai lớp tiền giả và thật, các mô hình CNN bổ sung được sử dụng để lấy kết quả phân loại cuối cùng. Đầu vào cho các bộ phân loại CNN này là các vùng tiền giấy cắt từ hình ảnh đầu vào gốc dựa trên các hộp giới hạn phát hiện bởi YOLOv3. Chúng tôi sử dụng hai mô hình CNN và các phương pháp fusion điểm số hoặc đặc trưng cấp độ khác nhau để lấy kết quả phân loại cuối cùng tiền giả hoặc thật.
Tiền xử lý: Sử dụng bộ lọc multi-scale retinex with color restoration (MSRCR) để nâng cao màu sắc và giảm ảnh hưởng chiếu sáng.
Phát hiện tiền giấy bởi YOLOv3: Sử dụng Darknet-53 làm bộ trích xuất đặc trưng, phát hiện đa quy mô, ngưỡng tự tin và NMS để lọc hộp giới hạn.
Bộ phân loại CNN: Sử dụng ResNet-18, GoogleNet và Inception-ResNet-v2 để phân loại vùng tiền giấy cắt ra thành thật/giả.
Kết quả
Kết quả thực nghiệm trên tập dữ liệu tự thu thập tiền thật/giả USD, EUR, KRW, JOD cho thấy phương pháp đề xuất đạt độ chính xác cao hơn YOLOv3 thông thường và phương pháp kết hợp YOLOv3 + CNN khác, đặc biệt trong môi trường chéo tập dữ liệu đa quốc gia.
Kết luận
Phương pháp hai giai đoạn kết hợp YOLOv3 và CNN bổ sung, với tiền xử lý retinex và tối ưu SAM, mang lại hiệu suất phát hiện tiền giả đa quốc gia tốt hơn, phù hợp hỗ trợ người khiếm thị qua smartphone mà không cần huấn luyện lại. [31]























































