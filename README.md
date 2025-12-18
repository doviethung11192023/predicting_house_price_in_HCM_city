# 🏠 Dự Đoán Giá Nhà Tại Thành Phố Hồ Chí Minh

Dự án machine learning toàn diện để dự đoán giá bất động sản nhà ở tại TP. Hồ Chí Minh sử dụng phương pháp ensemble nâng cao và kỹ thuật chia dữ liệu phân tầng (stratified split).

## 🎯 Tổng Quan Dự Án

Dự án này nhằm xây dựng mô hình dự đoán giá nhà chính xác cho thị trường bất động sản TP. Hồ Chí Minh. Sử dụng dữ liệu thu thập từ các trang web bất động sản và các kỹ thuật machine learning tiên tiến, chúng tôi đã đạt được **MAPE 14.90%** trên tập test thông qua phương pháp stacking ensemble theo từng phân khúc giá.

### Thành Tựu Chính

- **MAPE 14.90%** trên tập test (cải thiện 27% so với baseline)
- **R² Score: 0.678** - Hiệu suất dự đoán mạnh mẽ
- **Cải thiện 53.74%** trên phân khúc giá thấp (<2 tỷ VNĐ)
- **Chia dữ liệu phân tầng** với độ lệch tối đa chỉ 0.04% giữa các quận
- **47 đặc trưng được thiết kế** bao gồm đặc trưng hình học, vị trí và pháp lý

## 📊 Bộ Dữ Liệu

- **Tổng số mẫu**: 12,892 tin đăng bán nhà
- **Phủ sóng**: 18 quận tại TP. Hồ Chí Minh
- **Khoảng giá**: 100 triệu - 595 tỷ VNĐ
- **Đặc trưng**: Kích thước bất động sản, tọa độ vị trí, tình trạng pháp lý, loại hình, tiện nghi
- **Biến mục tiêu**: GiaVND (Giá nhà tính bằng Việt Nam Đồng)

### Phân Bố Theo Quận
Dữ liệu được phân tầng đều khắp các quận với độ lệch tối thiểu, đảm bảo đại diện cân bằng cho đặc điểm riêng của từng khu vực.

## 🗂️ Cấu Trúc Dự Án

```
predicting_house_price_in_HCM_city/
│
├── crawler.ipynb                    # Thu thập dữ liệu bất động sản từ web
├── DataPreparation_03.ipynb         # Làm sạch và tiền xử lý dữ liệu
├── eda3_better.ipynb                # Phân tích dữ liệu khám phá (EDA)
├── final.ipynb                      # Phân tích chính và huấn luyện mô hình
│
├── batch_23.csv                     # Dữ liệu thô đã crawl
├── batch_23_no_leakage.csv          # Dữ liệu đã làm sạch, loại bỏ data leakage
├── xgboost_best_params.csv          # Siêu tham số đã điều chỉnh bằng Optuna
│
└── DataSet_Stratified_LogOnly/      # Tập train/val/test đã phân tầng
    ├── X_train.csv                  # Đặc trưng tập huấn luyện
    ├── X_val.csv                    # Đặc trưng tập validation
    ├── X_test.csv                   # Đặc trưng tập test
    ├── y_train_log.csv              # Biến mục tiêu đã log transform (train)
    ├── y_val_log.csv                # Biến mục tiêu đã log transform (val)
    ├── y_test_log.csv               # Biến mục tiêu đã log transform (test)
    ├── y_train_original.csv         # Biến mục tiêu gốc (train)
    ├── y_val_original.csv           # Biến mục tiêu gốc (val)
    ├── y_test_original.csv          # Biến mục tiêu gốc (test)
    ├── quan_distribution_comparison.csv  # Kiểm tra phân tầng theo quận
    └── summary_statistics.csv       # Thống kê bộ dữ liệu
```

## 🔧 Quy Trình Kỹ Thuật

### 1. Thu Thập Dữ Liệu (`crawler.ipynb`)
- Thu thập dữ liệu từ các trang web bất động sản Việt Nam
- Thu thập thông tin: kích thước, vị trí, giá, tình trạng pháp lý, tiện nghi
- Dữ liệu thô: 12,892 tin đăng trên toàn TP.HCM

### 2. Tiền Xử Lý Dữ Liệu (`DataPreparation_03.ipynb`)
- Xử lý giá trị thiếu
- Phát hiện outlier (giữ lại toàn bộ dữ liệu để tối đa hóa học tập)
- Chuyển đổi và làm sạch kiểu dữ liệu
- Loại bỏ các đặc trưng gây data leakage (Gia, Gia_m2, PC1, PC2, các cột zscore)

### 3. Phân Tích Dữ Liệu Khám Phá (`eda3_better.ipynb`)
- Phân tích phân bố giá (lệch phải nặng: skewness = 17.89)
- Mô hình giá theo từng quận
- Phân tích tương quan giữa các đặc trưng
- Nhận diện nhu cầu log transformation và chia dữ liệu phân tầng

### 4. Chia Dữ Liệu Phân Tầng
**Vấn đề**: Chia ngẫu nhiên gây mất cân bằng quận, khả năng tổng quát hóa kém

**Giải pháp**: Chia phân tầng theo 'Quận'
- **Tỷ lệ chia**: 70% train / 15% validation / 15% test
- **Độ lệch tối đa**: 0.04% giữa các quận
- **Kiểm định**: Chi-square test p-value > 0.98 (phân tầng xuất sắc)

### 5. Biến Đổi Logarit
**Động lực**: Phân bố giá gốc lệch phải cực kỳ nghiêm trọng (17.89)

**Kết quả**:
- Skewness: 17.89 → 0.001 (giảm 99.99%)
- Hội tụ mô hình tốt hơn
- Độ ổn định dự đoán được cải thiện

### 6. Thiết Kế Đặc Trưng (`final.ipynb`)

Tạo ra **47 đặc trưng** từ dữ liệu thô:

#### Đặc Trưng Hình Học
- `Shape_ratio`: Tỷ lệ chiều rộng/chiều dài (hiệu quả hình dạng công trình)
- `Utilization_rate`: Diện tích sử dụng / Tổng diện tích
- `Area_per_floor`: Tổng diện tích / (Số tầng + 1)
- `Total_rooms`: Tổng số phòng ngủ + phòng tắm
- `DienTich_squared`: Diện tích bình phương cho mối quan hệ phi tuyến
- `Bedroom_ratio`: Phòng ngủ / Tổng số phòng

#### Đặc Trưng Vị Trí
- `dist_to_center_km`: Khoảng cách đến trung tâm Q1 (10.7750°N, 106.6900°E)
- `dist_to_nearest_metro`: Khoảng cách tối thiểu đến 11 trạm metro
- `is_near_center`: Chỉ số Boolean cho vị trí trung tâm
- `District_group`: Phân loại Quận trung tâm/nội thành/ngoại thành

#### Đặc Trưng Pháp Lý & Tình Trạng
- `Legal_status`: Sổ đỏ/Có thể sang tên/Rủi ro (từ cột GiayTo)
- `Furnished`: Đầy đủ/Cao cấp/Cơ bản/Bàn giao thô (từ TinhTrangNoiThat)
- `Property_type`: Nhà hẻm/Nhà mặt tiền/Nhà phố liền kề/Biệt thự

#### Đặc Trưng Thống Kê
- Biến đổi Log: `log_DienTich_num`, `log_KhoangCachDenTrungTam_num`
- `is_large_house`: Boolean cho nhà có >5 phòng
- `is_premium_type`: Boolean cho Biệt thự hoặc Nhà mặt tiền

### 7. Huấn Luyện Mô Hình

#### Mô Hình Baseline: XGBoost
- **Hiệu suất ban đầu**: Test MAPE 20.52%, R² 0.628
- **Vấn đề**: Overfitting (train R² 0.97, val R² 0.66, gap 0.31)
- **Giải pháp**: Regularization (max_depth 4-5, reg_lambda 2-10)

#### Điều Chỉnh Siêu Tham Số
Sử dụng Optuna để tối ưu hóa:
```
n_estimators: 1400
max_depth: 7 (sau đó giảm xuống 4-5 để chống overfitting)
learning_rate: 0.024
reg_lambda: 1.71 (sau đó tăng lên 2-10)
subsample: 0.80
```

#### Chiến Lược Trọng Số Mẫu
- Trọng số nghịch đảo tần suất cho các quận thiểu số
- Trọng số thích ứng MAPE cho các phân khúc giá khó
- Phương pháp kết hợp cân bằng cả hai chiến lược

### 8. Ensemble Stacking Theo Từng Phân Khúc

**Đổi mới chính**: Các mô hình khác nhau được tối ưu hóa cho các phân khúc giá khác nhau

#### Các Phân Khúc Giá
1. **<2 Tỷ VNĐ** (Nhà giá rẻ): 2,489 mẫu
2. **2-5 Tỷ VNĐ** (Tầm trung): 5,347 mẫu
3. **5-10 Tỷ VNĐ** (Cao cấp): 3,433 mẫu
4. **>10 Tỷ VNĐ** (Sang trọng): 1,623 mẫu

#### Các Mô Hình Cơ Sở (mỗi phân khúc)
Mỗi phân khúc có 4 mô hình cơ sở:
- **XGBoost**: Gradient boosting với regularization
- **LightGBM**: Gradient boosting nhanh
- **CatBoost**: Xử lý đặc trưng phân loại tự nhiên
- **Gradient Boosting / Random Forest / Ridge**: Phụ thuộc vào phân khúc

**Tổng cộng**: 16 mô hình cơ sở (4 phân khúc × 4 mô hình)

#### Siêu Tham Số Theo Từng Phân Khúc

**Phân khúc 0 (<2 Tỷ)**: Regularization cao, độ sâu bảo thủ
- `max_depth: 3`, `learning_rate: 0.03`
- `reg_lambda: 3.0`, Regularization mạnh cho dữ liệu giá thấp nhiễu

**Phân khúc 1 (2-5 Tỷ)**: Tham số cân bằng
- `max_depth: 5`, `learning_rate: 0.025`
- `reg_lambda: 1.5`, Regularization vừa phải

**Phân khúc 2 (5-10 Tỷ)**: Cây sâu, nhiều dữ liệu hơn
- `max_depth: 6`, `learning_rate: 0.02`
- `reg_lambda: 1.0`, Regularization thấp hơn

**Phân khúc 3 (>10 Tỷ)**: Bảo thủ, xử lý phương sai cao
- `max_depth: 4`, `learning_rate: 0.03`
- `reg_lambda: 2.0`, Regularization mạnh cho mẫu nhỏ

#### Meta-Learner: Ridge Regression
- **Đầu vào**: Dự đoán từ 16 mô hình cơ sở
- **Đầu ra**: Dự đoán ensemble cuối cùng
- **Alpha**: 1.0 (ngăn overfitting với dự đoán mô hình cơ sở)

### 9. Sơ Đồ Kiến Trúc Mô Hình

```
Đặc trưng đầu vào (47 đặc trưng)
        |
        v
    Preprocessor (ColumnTransformer)
        |
        |-----> Phân khúc 0 (<2T): [XGBoost, LightGBM, CatBoost, Ridge]
        |-----> Phân khúc 1 (2-5T): [XGBoost, LightGBM, CatBoost, GBM]
        |-----> Phân khúc 2 (5-10T): [XGBoost, LightGBM, CatBoost, GBM]
        |-----> Phân khúc 3 (>10T): [XGBoost, LightGBM, CatBoost, Ridge]
        |
        v
  Meta-Features (16 dự đoán)
        |
        v
  Ridge Meta-Learner
        |
        v
  Dự đoán cuối cùng (thang log)
        |
        v
  Biến đổi ngược: exp(log_pred) → Giá (VNĐ)
```

## 📈 Kết Quả

### Hiệu Suất Tổng Thể

| Chỉ số | Tập Test |
|--------|----------|
| **MAPE** | **14.90%** |
| **R² Score** | **0.678** |
| **Cải thiện so với Baseline** | **27%** |

### Hiệu Suất Theo Từng Phân Khúc

| Phân Khúc Giá | MAPE (%) | Số Mẫu | Cải Thiện so với Baseline |
|--------------|----------|---------|---------------------------|
| <2 Tỷ VNĐ | 21.44% | 2,489 | **53.74%** ✨ |
| 2-5 Tỷ VNĐ | 13.80% | 5,347 | 28.15% |
| 5-10 Tỷ VNĐ | 10.94% | 3,433 | 15.32% |
| >10 Tỷ VNĐ | 26.78% | 1,623 | -12.41% ⚠️ |

**Những Phát Hiện Chính**:
- **Hiệu suất tốt nhất**: Phân khúc 5-10 Tỷ (MAPE 10.94%) - dữ liệu lớn nhất, mô hình ổn định
- **Cải thiện lớn nhất**: Phân khúc <2 Tỷ (53.74%) - ensemble xử lý tốt dữ liệu giá thấp nhiễu
- **Thách thức**: Phân khúc >10 Tỷ (MAPE 26.78%) - kích thước mẫu nhỏ, phương sai cao

### So Sánh: Mô Hình Đơn vs Ensemble

| Mô Hình | Test MAPE | Test R² | Chiến Lược Huấn Luyện |
|---------|-----------|---------|----------------------|
| XGBoost Đơn | 20.52% | 0.628 | Regularized, đã điều chỉnh |
| **Ensemble Theo Phân Khúc** | **14.90%** | **0.678** | Theo phân khúc + Stacking |
| **Cải Thiện** | **-27%** | **+0.05** | - |

## 🚀 Cài Đặt

### Yêu Cầu Hệ Thống
```bash
Python 3.8+
Jupyter Notebook
```

### Thư Viện Cần Thiết
```bash
pip install pandas numpy matplotlib seaborn
pip install scikit-learn xgboost lightgbm catboost
pip install geopy optuna
```

### Clone Repository
```bash
git clone <repository-url>
cd predicting_house_price_in_HCM_city
```

## 💻 Hướng Dẫn Sử Dụng

### 1. Thu Thập Dữ Liệu (Tùy chọn)
```bash
jupyter notebook crawler.ipynb
```
Chạy web scraper để thu thập tin đăng mới (dữ liệu đã có sẵn trong `batch_23.csv`)

### 2. Chuẩn Bị Dữ Liệu
```bash
jupyter notebook DataPreparation_03.ipynb
```
Làm sạch dữ liệu và loại bỏ các đặc trưng gây data leakage

### 3. Phân Tích Khám Phá
```bash
jupyter notebook eda3_better.ipynb
```
Trực quan hóa phân bố giá, tương quan, mô hình theo quận

### 4. Quy Trình Đầy Đủ & Mô Hình Hóa
```bash
jupyter notebook final.ipynb
```
Quy trình hoàn chỉnh từ thiết kế đặc trưng đến huấn luyện ensemble

### 5. Thực Hiện Dự Đoán

```python
# Load mô hình đã huấn luyện
from final import predict_with_ensemble, feature_engineering, preprocessor

# Chuẩn bị dữ liệu mới
new_data = pd.DataFrame({
    'DienTich': [100],
    'Quan': ['Quận 1'],
    'Phongngu': [3],
    # ... các đặc trưng khác
})

# Dự đoán
predicted_price = predict_with_ensemble(new_data)
print(f"Giá Dự Đoán: {predicted_price[0]:,.0f} VND")
```

## 🔍 Những Phát Hiện Chính

### 1. Chia Dữ Liệu Phân Tầng Rất Quan Trọng
- Chia ngẫu nhiên: Mất cân bằng quận → Khả năng tổng quát hóa kém
- Chia phân tầng: Độ lệch 0.04% → Hiệu suất ổn định

### 2. Biến Đổi Log Cần Thiết
- Skewness ban đầu: 17.89 (lệch phải nghiêm trọng)
- Sau log: 0.001 (gần như phân bố chuẩn)
- Hội tụ và ổn định mô hình tốt hơn

### 3. Mô Hình Hóa Theo Phân Khúc Hiệu Quả
- Các khoảng giá khác nhau có mô hình khác nhau
- Mô hình tùy chỉnh theo phân khúc: Cải thiện MAPE 27%
- Phương pháp một kích cỡ cho tất cả không đủ

### 4. Thiết Kế Đặc Trưng Quan Trọng
- Đặc trưng hình học (shape_ratio, utilization_rate): Bắt hiệu quả công trình
- Đặc trưng vị trí (dist_to_center, dist_to_metro): Yếu tố chính định giá
- 47 đặc trưng → R² tăng 0.15 so với đặc trưng thô

### 5. Ensemble Tốt Hơn Mô Hình Đơn
- Stacking 16 mô hình: Bắt được các mô hình đa dạng
- Meta-learner: Học tổ hợp tối ưu
- Bền vững với outlier và nhiễu theo phân khúc

## ⚠️ Hạn Chế & Hướng Phát Triển

### Hạn Chế Hiện Tại
1. **Phân khúc >10 Tỷ**: Lỗi cao (MAPE 26.78%) do kích thước mẫu nhỏ
2. **Phạm vi đặc trưng**: Không có chỉ số kinh tế vĩ mô (lãi suất, GDP)
3. **Dữ liệu thời gian**: Không có mô hình hóa chuỗi thời gian cho xu hướng giá
4. **Yếu tố bên ngoài**: Thiếu tiện ích gần đó (trường học, bệnh viện)

### Cải Tiến Trong Tương Lai
1. **Thu thập thêm dữ liệu cao cấp**: Nhắm vào phân khúc >10 Tỷ cụ thể
2. **Tích hợp chuỗi thời gian**: LSTM/Prophet để dự đoán xu hướng giá
3. **Đặc trưng không gian địa lý**: Mật độ POI, điểm khả năng tiếp cận giao thông
4. **Deep Learning**: Ensemble mạng neural cho tương tác phi tuyến
5. **Chỉ số thị trường**: Bao gồm các biến kinh tế vĩ mô
6. **Cập nhật thời gian thực**: Pipeline huấn luyện lại tự động

## 🛠️ Công Nghệ Sử Dụng

| Danh Mục | Công Cụ |
|----------|---------|
| **Ngôn ngữ** | Python 3.8+ |
| **Xử lý dữ liệu** | pandas, numpy |
| **Trực quan hóa** | matplotlib, seaborn |
| **Machine Learning** | scikit-learn, xgboost, lightgbm, catboost |
| **Điều chỉnh siêu tham số** | optuna |
| **Không gian địa lý** | geopy |
| **Môi trường** | Jupyter Notebook |

## 📝 Tóm Tắt Phương Pháp

1. **Thu thập dữ liệu**: Web scraping → 12,892 mẫu
2. **Làm sạch**: Loại bỏ leakage, xử lý giá trị thiếu
3. **EDA**: Xác định độ lệch, mô hình theo quận
4. **Chia phân tầng**: 70/15/15 theo quận (độ lệch max: 0.04%)
5. **Biến đổi Log**: Skewness 17.89 → 0.001
6. **Thiết kế đặc trưng**: 47 đặc trưng (hình học, vị trí, pháp lý)
7. **Mô hình Baseline**: XGBoost (MAPE 20.52%)
8. **Regularization**: Giảm overfitting (gap 0.31 → 0.11)
9. **Trọng số mẫu**: Kết hợp nghịch đảo tần suất + thích ứng MAPE
10. **Ensemble theo phân khúc**: 4 phân khúc × 4 mô hình = 16 mô hình cơ sở
11. **Meta-Learning**: Ridge stacking (alpha=1.0)
12. **Kết quả cuối cùng**: **MAPE 14.90%, R² 0.678**

## 📚 Tài Liệu Tham Khảo

- **XGBoost**: Chen, T., & Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System
- **LightGBM**: Ke, G., et al. (2017). LightGBM: A Highly Efficient Gradient Boosting Decision Tree
- **CatBoost**: Prokhorenkova, L., et al. (2018). CatBoost: unbiased boosting with categorical features
- **Stacking Ensemble**: Wolpert, D. H. (1992). Stacked Generalization

## 👥 Đóng Góp

- **Nhóm Data Science** - Thu thập dữ liệu, tiền xử lý, mô hình hóa

## 📄 Giấy Phép

Dự án này được phát triển cho mục đích giáo dục như một phần của khóa học Khoa Học Dữ Liệu.

## 📧 Liên Hệ

Để đặt câu hỏi hoặc hợp tác:
- Repository Dự Án: [GitHub Link]
- Email: [Email Của Bạn]

---

**Cập nhật lần cuối**: 2024
**Trạng thái**: ✅ Sẵn Sàng Triển Khai
**Test MAPE**: 14.90%
**Phân khúc tốt nhất**: 5-10 Tỷ VNĐ (MAPE 10.94%)
