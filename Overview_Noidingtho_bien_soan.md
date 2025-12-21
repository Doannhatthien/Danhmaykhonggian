# Overview (biên soạn từ Noidungtho.md)

> Ghi chú: Bản tóm lược này được sắp xếp theo 5 mục: **Product**, **Framework/Library/Sourcecode**, **Research**, **Dataset**, **Metric**. Trích dẫn dùng định dạng **tác giả-năm** và **không dùng “et al.”**.

## 1) Product

- **Mục tiêu sản phẩm**: xây dựng hệ thống/ứng dụng nhận dạng hoặc khám phá mẫu trong **đám mây điểm 3D** (point cloud) với các tác vụ điển hình như phân loại, phân đoạn, phát hiện/định vị đối tượng.
- **Đầu vào/đầu ra**:
  - Đầu vào: point cloud (XYZ, có thể kèm RGB/Intensity), đôi khi kèm metadata từ LiDAR.
  - Đầu ra: nhãn lớp (classification), nhãn từng điểm (segmentation), hoặc hộp bao 3D (3D detection).
- **Bối cảnh ứng dụng**: thị giác máy tính 3D cho robot, xe tự hành, bản đồ số, mô hình hoá không gian.

## 2) Framework/Library/Sourcecode

- **PyTorch**: nền tảng deep learning phổ biến cho các mô hình xử lý point cloud.
- **Open3D**: hỗ trợ đọc/ghi, trực quan hoá, xử lý hình học 3D cơ bản.
- **MinkowskiEngine (Sparse Convolution)**: phục vụ các kiến trúc CNN thưa (sparse CNN) cho dữ liệu 3D dạng voxel/sparse tensor.
- **MMDetection3D / OpenMMLab**: framework cho 3D detection/segmentation, thuận lợi cho cấu hình pipeline và benchmark.
- **Nguồn code tham khảo** (theo hướng mô hình phổ biến):
  - PointNet/PointNet++ (Qi, Su, Mo, Guibas 2017; Qi, Yi, Su, Guibas 2017)
  - DGCNN (Wang, Sun, Liu, Sarma, Bronstein, Solomon 2019)
  - RandLA-Net (Hu, Yang, Xie, Li 2020)
  - KPConv (Thomas, Qi, Deschaud, Marcotegui, Goulette, Guibas 2019)

## 3) Research

### 3.1 Các hướng tiếp cận chính cho point cloud

- **Point-based**: làm việc trực tiếp trên tập điểm; tiêu biểu là PointNet và PointNet++ (Qi, Su, Mo, Guibas 2017; Qi, Yi, Su, Guibas 2017).
- **Graph-based / Edge-based**: xây dựng đồ thị k-NN động và học đặc trưng cạnh; tiêu biểu là DGCNN (Wang, Sun, Liu, Sarma, Bronstein, Solomon 2019).
- **Voxel-based / Sparse convolution**: lượng tử hoá không gian 3D thành voxel, dùng tích chập thưa để giảm chi phí; thường triển khai qua MinkowskiEngine.
- **Projection/Multi-view**: chiếu 3D sang 2D (range image/multi-view) để tận dụng CNN 2D, sau đó ánh xạ lại 3D.

### 3.2 Vấn đề nghiên cứu trọng tâm

- **Tính bất biến theo hoán vị và biến đổi hình học**: point cloud không có thứ tự; mô hình cần ổn định với phép quay, tịnh tiến, nhiễu.
- **Mật độ điểm không đồng đều & che khuất**: LiDAR thường thưa ở xa; cần chiến lược sampling/aggregation robust.
- **Hiệu năng tính toán**: point cloud lớn gây chi phí cao; sparse conv, downsampling, và attention hiệu quả là hướng quan trọng.
- **Khả năng tổng quát hoá miền (domain shift)**: khác biệt cảm biến/môi trường; thường cần augmentation, adaptation.

## 4) Dataset

- **ModelNet40**: benchmark phân loại đối tượng 3D, thường dùng cho đánh giá classification (Wu, Song, Khosla, Yu, Zhang, Tang, Xiao 2015).
- **ShapeNet**: tập dữ liệu hình dạng 3D lớn, hay dùng cho segmentation/part segmentation (Chang, Funkhouser, Guibas, Hanrahan, Huang, Li, Savarese, Savva, Song, Su, Xiao, Yi, Yu 2015).
- **S3DIS (Stanford Large-Scale 3D Indoor Spaces)**: segmentation trong nhà (Armeni, Sener, Zamir, Jiang, Brilakis, Fischer, Savarese 2016).
- **ScanNet**: quét 3D trong nhà, hỗ trợ semantic/instance segmentation và 3D perception (Dai, Chang, Savva, Halber, Funkhouser, Niessner 2017).
- **KITTI**: LiDAR/vision cho xe tự hành, thường dùng cho 3D detection (Geiger, Lenz, Urtasun 2012).
- **nuScenes**: dữ liệu đa cảm biến quy mô lớn cho autonomous driving (Caesar, Bankiti, Lang, Vora, Liong, Xu, Krishnan, Pan, Baldan, Beijbom 2020).
- **SemanticKITTI**: semantic segmentation LiDAR theo chuỗi thời gian, chuẩn hoá từ KITTI odometry (Behley, Garbade, Milioto, Quenzel, Behnke, Stachniss, Gall 2019).
- **Waymo Open Dataset**: dữ liệu xe tự hành lớn cho detection/tracking (Sun, Kretzschmar, Dotiwalla, Chouard, Patnaik, Tsui, Guo, Zhou, Chai, Caine, Vasudevan, Han, Ngiam, Vasconcelos, Wang, Undurti, Yi, Bansal, Athalye 2020).

## 5) Metric

Tùy tác vụ, các thước đo thường dùng:

- **Classification**:
  - Overall Accuracy (OA)
  - Mean Class Accuracy (mAcc)
- **Semantic Segmentation**:
  - mIoU (mean Intersection over Union)
  - OA, per-class IoU
- **3D Object Detection**:
  - AP / mAP theo IoU threshold (ví dụ 0.25/0.5 với 3D, hoặc chuẩn riêng của KITTI/nuScenes)
  - NDS (nuScenes Detection Score) (Caesar, Bankiti, Lang, Vora, Liong, Xu, Krishnan, Pan, Baldan, Beijbom 2020)
- **Instance Segmentation / Panoptic 3D** (nếu có):
  - mAP instance
  - PQ (Panoptic Quality)

---

## Tài liệu tham khảo (trích dẫn tác giả-năm)

- Armeni, I., Sener, O., Zamir, A. R., Jiang, H., Brilakis, I., Fischer, M., Savarese, S. (2016). S3DIS.
- Behley, J., Garbade, M., Milioto, A., Quenzel, J., Behnke, S., Stachniss, C., Gall, J. (2019). SemanticKITTI.
- Caesar, H., Bankiti, V., Lang, A. H., Vora, S., Liong, V. E., Xu, Q., Krishnan, A., Pan, Y., Baldan, G., Beijbom, O. (2020). nuScenes.
- Chang, A. X., Funkhouser, T., Guibas, L., Hanrahan, P., Huang, Q., Li, Z., Savarese, S., Savva, M., Song, S., Su, H., Xiao, J., Yi, L., Yu, F. (2015). ShapeNet.
- Dai, A., Chang, A. X., Savva, M., Halber, M., Funkhouser, T., Niessner, M. (2017). ScanNet.
- Geiger, A., Lenz, P., Urtasun, R. (2012). KITTI.
- Hu, Q., Yang, B., Xie, L., Li, S. (2020). RandLA-Net.
- Qi, C. R., Su, H., Mo, K., Guibas, L. J. (2017). PointNet.
- Qi, C. R., Yi, L., Su, H., Guibas, L. J. (2017). PointNet++.
- Sun, P., Kretzschmar, H., Dotiwalla, X., Chouard, A., Patnaik, V., Tsui, P., Guo, J., Zhou, Y., Chai, Y., Caine, B., Vasudevan, V., Han, W., Ngiam, J., Vasconcelos, N., Wang, P., Undurti, A., Yi, P., Bansal, D., Athalye, A. (2020). Waymo Open Dataset.
- Thomas, H., Qi, C. R., Deschaud, J. E., Marcotegui, B., Goulette, F., Guibas, L. J. (2019). KPConv.
- Wang, Y., Sun, Y., Liu, Z., Sarma, S. E., Bronstein, M. M., Solomon, J. M. (2019). DGCNN.
- Wu, Z., Song, S., Khosla, A., Yu, F., Zhang, L., Tang, X., Xiao, J. (2015). ModelNet.
