# Dữ liệu thực hành MAT1052

[Mục lục học phần](../README.md) · [Ví dụ và bài tập tuần 09–15](../README_W09_W15.md) · [Thông tin nguồn và cách xử lý dữ liệu tuần 09–15](./W09_W15_SOURCE_MANIFEST.json)

Từ thư mục chứa notebook, ta đọc dữ liệu theo đường dẫn `datasets/<tên tệp>`. Chẳng hạn, để kiểm tra một hàng trong bảng dữ liệu về quãng đường dừng xe, ta chạy đoạn mã sau.

```python
import pandas as pd

cars = pd.read_csv("datasets/cars.csv")
display(cars.head(1))
```

Mỗi hàng trong `cars.csv` biểu thị một lần thử xe. Cột `speed` ghi tốc độ và cột `dist` ghi quãng đường dừng. Số hàng trong các bảng dưới đây không bao gồm dòng tiêu đề. Khi một cột có giá trị thiếu, số quan sát dùng trong phép tính có thể nhỏ hơn số hàng của tệp.

## Tuần 01–04

| Tuần | Tệp CSV | Số hàng | Đơn vị quan sát | Nguồn |
|---|---|---:|---|---|
| 01 | [`email50.csv`](./email50.csv) | 50 | Một thư điện tử | Gói R `openintro` |
| 01 | [`mcu_films.csv`](./mcu_films.csv) | 23 | Một phim MCU | Gói R `openintro` |
| 01 | [`seattlepets.csv`](./seattlepets.csv) | 52.519 | Một giấy phép thú cưng (3 cột trích) | Gói R `openintro`, cổng dữ liệu mở Seattle |
| 01, 02 | [`loan50.csv`](./loan50.csv) | 50 | Một khoản vay | Gói R `openintro`, dữ liệu Lending Club |
| 01, 02, 03 | [`penguins.csv`](./penguins.csv) | 344 | Một chim cánh cụt được đo | Gorman, Williams & Fraser (2014). Gói R `palmerpenguins` (Horst, Hill & Gorman), CC0 |
| 02 | [`loans.csv`](./loans.csv) | 10.000 | Một khoản vay (4 cột trích từ `loans_full_schema`) | Gói R `openintro` |
| 02 | [`gpa_study_hours.csv`](./gpa_study_hours.csv) | 193 | Một sinh viên với điểm trung bình tích lũy và số giờ tự học mỗi tuần | Gói R `openintro` |
| 03 | [`arbuthnot.csv`](./arbuthnot.csv) | 82 | Một năm trong giai đoạn 1629–1710, kèm số trẻ được rửa tội ở London | Gói R `openintro` |
| 03 | [`msleep.csv`](./msleep.csv) | 83 | Một loài động vật có vú | Gói R `ggplot2`, theo Savage & West (2007) |
| 04 | [`allbacks.csv`](./allbacks.csv) | 15 | Một cuốn sách với thông tin về thể tích, khối lượng và loại bìa | Gói R `DAAG` |
| 04 | [`zagat.csv`](./zagat.csv) | 168 | Một nhà hàng Ý ở Manhattan | Gói R `openintro` (`nyc`), đánh giá Zagat |
| 04 | [`poverty_mo_phong.csv`](./poverty_mo_phong.csv) | 51 | Một khu vực trong bảng mô phỏng | **Dữ liệu mô phỏng** khớp thống kê tóm tắt đã công bố của dữ liệu nghèo đói–tốt nghiệp (OpenIntro, STAT 20). California và Rhode Island giữ giá trị như trong nguồn |

## Tuần 09–15

| Tuần | Tệp CSV | Số hàng | Đơn vị quan sát | Nguồn |
|---|---|---:|---|---|
| 09 | [`nycflights.csv`](./nycflights.csv) | 32.735 | Một chuyến bay khởi hành từ New York năm 2013. Thời gian bay tính bằng phút. | OpenIntro |
| 09 | [`ames.csv`](./ames.csv) | 2.930 | Một giao dịch nhà ở Ames. Giá bán tính bằng USD. | OpenIntro |
| 09 | [`ncbirths.csv`](./ncbirths.csv) | 1.000 | Một ca sinh ở North Carolina năm 2004. Cân nặng tính bằng pound. | OpenIntro |
| 09 | [`offshore_drilling.csv`](./offshore_drilling.csv) | 827 | Một câu trả lời về việc khoan dầu ngoài khơi. Mẫu số bao gồm cả nhóm chưa có ý kiến. | OpenIntro |
| 09 | [`smoking.csv`](./smoking.csv) | 1.691 | Một người tham gia khảo sát về hút thuốc tại Anh. | OpenIntro |
| 10 | [`kristen_gilbert_reconstructed.csv`](./kristen_gilbert_reconstructed.csv) | 1.641 | Một ca trực tái dựng từ bảng tần số 2 × 2. Mã dòng không biểu thị thứ tự thời gian. | Bài giảng tuần 10 |
| 12, 13 | [`grad_job.csv`](./grad_job.csv) | 20 | Một hồ sơ minh họa về việc làm. Đây là bảng tổng hợp phục vụ giảng dạy. | STAT 20 |
| 13 | [`checkout_prepost.csv`](./checkout_prepost.csv) | 4 | Một siêu thị với số gói bán được trước và sau khi áp dụng chính sách. | Bài giảng tuần 13 |
| 14 | [`cars.csv`](./cars.csv) | 50 | Một lần thử xe. Tốc độ tính bằng dặm/giờ và quãng đường dừng tính bằng feet. | R, gói `datasets` |
| 14 | [`stackloss.csv`](./stackloss.csv) | 21 | Một quan sát về điều kiện vận hành và mức thất thoát trong quá trình sản xuất. | Statsmodels |

## Cách sử dụng và ghi nguồn

Các bài về xác suất và một số thí nghiệm ở các tuần sau tạo dữ liệu trực tiếp trong notebook. Khi diễn giải, ta phân biệt dữ liệu quan sát với dữ liệu mô phỏng hoặc tái dựng. Ví dụ, `poverty_mo_phong.csv` minh họa các thống kê đã công bố. Các điểm trong bảng này không thể thay thế số liệu gốc của từng bang.

Dữ liệu từ gói `openintro` được dùng cho mục đích giảng dạy, ghi nguồn theo *OpenIntro Statistics* (ấn bản thứ tư) và *Introduction to Modern Statistics* (ấn bản thứ hai).
