# UET.MAT1052 · Xác suất thống kê

**ThS. Hoàng Hữu Bách**<br>
BM. Khoa học & Kỹ thuật tính toán - Khoa Công nghệ Thông tin, VNU-UET

**Bản Matplotlib và Plotly** · [Bắt đầu từ tuần 01](./W1_CauHoiVaDuLieu.ipynb) · [Tải toàn bộ học liệu (.zip)](https://github.com/h2bach/UET.MAT1052-Labs-Materials/archive/refs/heads/matplotlib-plotly.zip) · [Hướng dẫn vẽ biểu đồ](./HUONG_DAN_PLOT.md)

Từ một bảng dữ liệu, ta có thể mô tả những gì đã quan sát, ước lượng một đặc trưng của tổng thể, đánh giá tác động của một can thiệp hoặc dự đoán kết quả mới. Mỗi mục tiêu đòi hỏi một cách phân tích và một cách kiểm tra kết luận riêng.

## Bài thực hành theo tuần

Kho học liệu có 14 bài theo tuần và một bài bổ sung về TFT. Ta chọn **tên bài** để đọc trên GitHub hoặc **Mở** để thực hành trên Google Colab. Khi bắt đầu một phiên Colab mới, ta cần [nạp dữ liệu đi kèm](#google-colab) trước khi chạy bài.

| Tuần | Bài thực hành | Câu hỏi trọng tâm | Colab |
|:---:|---|---|:---:|
| 01 | [Câu hỏi và dữ liệu](./W1_CauHoiVaDuLieu.ipynb) | Từ bảng giấy phép thú cưng ở Seattle, ta có thể kết luận điều gì về số thú cưng trong thành phố? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W1_CauHoiVaDuLieu.ipynb) |
| 02 | [Tóm tắt dữ liệu](./W2_TomTatDuLieu.ipynb) | Khi nào trung vị mô tả một giá trị điển hình tốt hơn trung bình? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W2_TomTatDuLieu.ipynb) |
| 03 | [Ngữ pháp đồ họa và điều kiện hóa](./W3_NguPhapDoHoaVaDieuKienHoa.ipynb) | Vì sao mối liên hệ trên toàn bộ dữ liệu có thể đảo chiều khi ta phân tích từng nhóm? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W3_NguPhapDoHoaVaDieuKienHoa.ipynb) |
| 03+ | [Thực hành bổ sung với TFT](./W3_TFT_NguPhapDoHoaVaDieuKienHoa.ipynb) | Ta so sánh kết quả giữa các nhóm trong dữ liệu trận đấu mô phỏng như thế nào? [Giải thích từng ô mã](./W3_TFT_GiaiThichTungCell.md) | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W3_TFT_NguPhapDoHoaVaDieuKienHoa.ipynb) |
| 04 | [Tương quan và hồi quy tuyến tính](./W4_TuongQuanVaHoiQuyTuyenTinh.ipynb) | Hệ số góc và phần dư cho biết điều gì về mối liên hệ giữa hai biến? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W4_TuongQuanVaHoiQuyTuyenTinh.ipynb) |
| 05 | [Xác suất và biến cố](./W5_NenTangVaTinhToanXacSuat.ipynb) | Thông tin về một biến cố làm thay đổi xác suất của biến cố khác như thế nào? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W5_NenTangVaTinhToanXacSuat.ipynb) |
| 06 | [Phân phối và biến ngẫu nhiên](./W6_PhanPhoiVaBienNgauNhien.ipynb) | Khi lấy mẫu có hoàn lại và không hoàn lại, ta chọn phân phối nào để mô tả số lần thành công? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W6_PhanPhoiVaBienNgauNhien.ipynb) |
| 07 | [Kỳ vọng, phương sai và xấp xỉ chuẩn](./W7_KyVongPhuongSaiVaXapXiChuan.ipynb) | Khi tăng cỡ mẫu, độ phân tán của tổng và của trung bình thay đổi ra sao? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W7_KyVongPhuongSaiVaXapXiChuan.ipynb) |
| 08 | **Kiểm tra giữa kỳ** | Ôn tập kiến thức tuần 01–07. Tuần này không có notebook riêng. | — |
| 09 | [Lấy mẫu và khoảng tin cậy](./W9_TuMauDenTongTheVaKhoangTinCay.ipynb) | Việc hỏi thêm sinh viên ở hàng đầu có khắc phục được sai lệch khi ước lượng trung bình của cả lớp không? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W9_TuMauDenTongTheVaKhoangTinCay.ipynb) |
| 10 | [Bootstrap và kiểm định giả thuyết](./W10_BootstrapVaMoDauKiemDinh.ipynb) | Với 62 trong 100 linh kiện đạt chuẩn, vì sao ta dùng hai phân phối khác nhau để ước lượng sai số và tính giá trị p? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W10_BootstrapVaMoDauKiemDinh.ipynb) |
| 11 | [Kiểm định hai mẫu và χ²](./W11_KiemDinhHaiMauVaChiBinhPhuong.ipynb) | Khi nào ta so sánh hai mẫu độc lập, khi nào ta tính hiệu theo cặp và khi nào ta dùng bảng tần số? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W11_KiemDinhHaiMauVaChiBinhPhuong.ipynb) |
| 12 | [Kết quả tiềm năng và tác động trung bình](./W12_QuanHeNhanQua.ipynb) | Vì sao chênh lệch huyết áp giữa hai nhóm có thể trái dấu với tác động của việc thay thuốc? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W12_QuanHeNhanQua.ipynb) |
| 13 | [Thiết kế thí nghiệm và nghiên cứu quan sát](./W13_ThietKeThiNghiemVaNghienCuuQuanSat.ipynb) | Khi mỗi trường áp dụng một chương trình chung, vì sao 400 học sinh ở 8 trường không tương đương 400 quan sát độc lập? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W13_ThietKeThiNghiemVaNghienCuuQuanSat.ipynb) |
| 14 | [Đánh giá mô hình hồi quy](./W14_DanhGiaVaCaiThienDuDoan.ipynb) | Một hệ số góc có ý nghĩa thống kê có đủ để dự đoán chính xác quãng đường dừng xe không? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W14_DanhGiaVaCaiThienDuDoan.ipynb) |
| 15 | [Quá khớp và hồi quy logistic](./W15_QuaKhopVaHoiQuyLogistic.ipynb) | Vì sao mô hình dự đoán đúng 98% vẫn có thể bỏ sót mọi sản phẩm lỗi? | [Mở](https://colab.research.google.com/github/h2bach/UET.MAT1052-Labs-Materials/blob/matplotlib-plotly/W15_QuaKhopVaHoiQuyLogistic.ipynb) |

[Hướng dẫn tuần 09–15](./README_W09_W15.md) · [Tra cứu ví dụ và bài tập theo trang bài giảng](./SOURCE_ALIGNMENT.md) · [Danh mục 22 tệp dữ liệu](./datasets/README.md)

## Chọn phiên bản

Hai phiên bản dùng chung kiến thức thống kê, dữ liệu và bài tập. Ta chọn một phiên bản theo thư viện vẽ đang sử dụng.

| Phiên bản | Nhánh GitHub | Tải trọn bộ |
|---|---|---|
| Plotnine | [main](https://github.com/h2bach/UET.MAT1052-Labs-Materials/tree/main) và [plotnine](https://github.com/h2bach/UET.MAT1052-Labs-Materials/tree/plotnine) có cùng nội dung | [ZIP Plotnine](https://github.com/h2bach/UET.MAT1052-Labs-Materials/archive/refs/heads/main.zip) |
| Matplotlib và Plotly | [matplotlib-plotly](https://github.com/h2bach/UET.MAT1052-Labs-Materials/tree/matplotlib-plotly) | [ZIP Matplotlib và Plotly](https://github.com/h2bach/UET.MAT1052-Labs-Materials/archive/refs/heads/matplotlib-plotly.zip) |

Ta dùng Matplotlib để dựng hình tĩnh và Plotly để khảo sát các giá trị khác nhau bằng thanh trượt. Ba ví dụ ở tuần 09, 14 và 15 lần lượt minh họa cỡ mẫu, đòn bẩy và ngưỡng phân loại.

## Google Colab

1. Ta chọn **Mở** ở hàng tương ứng với tuần học. Để lưu bài làm, ta chọn **File → Save a copy in Drive** và làm việc trên bản sao.
2. Liên kết mở từng notebook riêng lẻ. Để có cả hai thư mục `datasets/` và `figures/`, ta thêm một ô mã ở đầu bài và chạy đoạn sau trong mỗi phiên mới.

```python
from pathlib import Path
import os
import subprocess

thu_muc = Path("/content/mat1052-matplotlib-plotly")
if not thu_muc.exists():
    subprocess.run([
        "git", "clone", "--depth", "1", "--branch", "matplotlib-plotly",
        "https://github.com/h2bach/UET.MAT1052-Labs-Materials.git", str(thu_muc)
    ], check=True)

os.chdir(thu_muc)
print("Số tệp CSV:", len(list(Path("datasets").glob("*.csv"))))
```

Khi kết quả là `Số tệp CSV: 22`, ta chạy các ô của bài theo thứ tự bằng `Shift + Enter`. Nếu phiên làm việc thiếu thư viện, ta chạy lệnh sau trong một ô riêng.

```python
%pip install -q numpy pandas scipy statsmodels matplotlib plotly
```

Trước khi kết thúc phiên, ta lưu bản đã chỉnh sửa vào Google Drive hoặc tải tệp về máy. Ô chuẩn bị dữ liệu chỉ cần có trong bản dùng trên Colab.

## JupyterLab trên máy cá nhân

Ta có thể [tải bản Matplotlib và Plotly](https://github.com/h2bach/UET.MAT1052-Labs-Materials/archive/refs/heads/matplotlib-plotly.zip) rồi giải nén. Thư mục làm việc là nơi chứa đồng thời các tệp `.ipynb`, `requirements.txt`, `datasets/` và `figures/`.

<details>
<summary><strong>Windows · Cài Anaconda và mở thư mục học liệu</strong></summary>

1. Ta tải [Anaconda Distribution](https://www.anaconda.com/download) và cài đặt theo [hướng dẫn cho Windows](https://www.anaconda.com/docs/getting-started/anaconda/install/windows-gui-install).
2. Ta mở **Anaconda Prompt** từ trình đơn Start. Lệnh `conda --version` cho biết phiên bản Conda đang dùng.
3. Nếu đã giải nén vào Downloads, ta chuyển đến thư mục chứa notebook bằng lệnh dưới đây. Nếu vị trí giải nén khác, ta thay đường dẫn trong dấu ngoặc kép bằng đường dẫn thực tế.

```bat
cd /d "%USERPROFILE%\Downloads\UET.MAT1052-Labs-Materials-matplotlib-plotly"
dir requirements.txt
```

</details>

<details>
<summary><strong>macOS · Cài Anaconda và mở thư mục học liệu</strong></summary>

1. Trong **About This Mac**, ta kiểm tra loại bộ xử lý để chọn [bộ cài Anaconda](https://www.anaconda.com/download) phù hợp. Ta thực hiện theo [hướng dẫn cho macOS](https://www.anaconda.com/docs/getting-started/anaconda/install/mac-gui-install).
2. Ta mở **Terminal**, chạy `conda --version` rồi chuyển đến thư mục học liệu. Ví dụ dưới đây dùng thư mục Downloads.

```bash
cd "$HOME/Downloads/UET.MAT1052-Labs-Materials-matplotlib-plotly"
ls requirements.txt
```

</details>

<details>
<summary><strong>Tải bằng Git thay cho tệp ZIP</strong></summary>

Từ thư mục muốn lưu học liệu, ta chạy hai lệnh sau để tải đúng phiên bản và chuyển vào thư mục vừa tạo.

```bash
git clone --branch matplotlib-plotly --single-branch https://github.com/h2bach/UET.MAT1052-Labs-Materials.git UET.MAT1052-Labs-Materials-matplotlib-plotly
cd UET.MAT1052-Labs-Materials-matplotlib-plotly
```

</details>

**Lần đầu sử dụng**, ta tạo một môi trường Python riêng cho học phần, cài các thư viện trong [requirements.txt](./requirements.txt) và mở JupyterLab.

```bash
conda create -n mat1052-matplotlib-plotly python=3.12 pip
conda activate mat1052-matplotlib-plotly
python -m pip install -r requirements.txt
jupyter lab
```

**Từ lần học sau**, ta mở cửa sổ lệnh tại thư mục học liệu và chạy hai lệnh sau.

```bash
conda activate mat1052-matplotlib-plotly
jupyter lab
```

Ta mở bài trong danh sách tệp bên trái và giữ cửa sổ lệnh hoạt động trong suốt buổi thực hành. Để tính lại từ đầu, ta chọn **Kernel → Restart Kernel and Run All Cells**. Nếu cần đối chiếu phiên bản thư viện riêng cho tuần 09–15, ta xem [danh sách phiên bản của các bài này](./requirements_w09_w15.txt).

## Đọc và kiểm tra kết quả

Ở tuần 10, mẫu gồm 100 linh kiện có 62 linh kiện đạt chuẩn. Muốn ước lượng độ bất định của tỉ lệ mẫu, ta lấy mẫu lại từ 100 linh kiện đã quan sát. Muốn kiểm định giả thuyết tỉ lệ đạt là 50%, ta tính xác suất theo mốc 0,50. Cùng một số đếm ban đầu dẫn đến hai cách tính vì câu hỏi nghiên cứu đã thay đổi.

Khi tự luyện, ta ghi rõ câu hỏi, đơn vị quan sát và giả định trước khi tính. Sau đó, ta đối chiếu phép tính bằng tay với kết quả Python, giải thích ý nghĩa của con số trong bối cảnh bài toán rồi mới mở lời giải.

## Xử lý lỗi thường gặp

| Hiện tượng | Cách kiểm tra |
|---|---|
| Không tìm thấy tệp dữ liệu | Ta chạy `%pwd` trong một ô mã. Thư mục hiện tại cần chứa `datasets/` và `figures/`. Trên Colab, ta chạy lại ô chuẩn bị dữ liệu. |
| Thiếu thư viện hoặc dùng sai nhân Python | Ta chạy `import sys` rồi `print(sys.executable)` để kiểm tra môi trường. Trong JupyterLab, ta chọn **Kernel → Change Kernel** và chọn nhân của môi trường vừa cài. |
| Lệnh `conda` không được nhận diện | Trên Windows, ta mở Anaconda Prompt. Trên macOS, ta mở lại Terminal sau khi hoàn tất cài đặt. |
| Hình không thay đổi khi sửa tham số | Ta chạy lại ô tạo dữ liệu trước ô vẽ. Với đồ thị Plotly, ta chạy lại ô dựng hình trong JupyterLab hoặc Colab để sử dụng thanh trượt. |
| Kết quả khác lời giải sau khi chạy nhiều lần | Ta khôi phục tham số ban đầu và thực thi toàn bộ bài từ đầu để đặt lại trạng thái của bộ sinh số ngẫu nhiên. |

## Nguồn học liệu

Nội dung bám theo học phần UET.MAT1052 và tài liệu do TS. Hoàng Thị Điệp, TS. Nghiêm Nguyễn Việt Dũng và TS. Lê Thị Hường, Khoa Công nghệ Thông tin, Trường Đại học Công nghệ, ĐHQGHN biên dịch. Cách tổ chức chủ đề có tham khảo *Stat 20 — Introduction to Probability and Statistics* của UC Berkeley.

Ta có thể tra cứu [nguồn của từng bộ dữ liệu](./datasets/README.md), [hướng dẫn cài đặt JupyterLab](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html) và [các câu hỏi thường gặp về Google Colab](https://research.google.com/colaboratory/faq.html).
