# Robot Color Sorting – Python Machine Vision → LabVIEW (UDP) → PLC Mitsubishi (OPC)

Mô phỏng một **trạm phân loại sản phẩm theo màu**:
- Chương trình **Python (OpenCV + Tkinter)** đọc camera, nhận diện vật **đỏ / xanh lá / xanh dương** bằng thị giác máy cổ điển (không dùng deep learning) rồi quyết định thùng đích.
- Kết quả gửi sang **LabVIEW qua UDP**, đồng thời gửi **JSON qua TCP** cho một dịch vụ lưu cơ sở dữ liệu.
- Phía LabVIEW hiển thị trên giao diện **cánh tay robot / chọn giỏ** và trao đổi biến với **PLC Mitsubishi** qua **OPC** (thư viện `GX3OPC.lvlib`).

---

## 👥 Sinh viên thực hiện

| STT | Họ và tên | GitHub |
|:-:|---|---|
| 1 | Lại Đỗ Minh Quân | [@MinhQuan1411](https://github.com/MinhQuan1411) |
| 2 | Nguyễn Vũ Thanh | [@JustStarbon112](https://github.com/JustStarbon112) |
| 3 | Hồ Ấn Triệu | [@HoAnTrieu](https://github.com/HoAnTrieu) |
| 4 | Nguyễn Thị Thủy Tiên | [@ohgum998-max](https://github.com/ohgum998-max) |

## 1. Kiến trúc

```mermaid
flowchart TB
    subgraph PY["🐍 python/camera.py – Robot Sorting Simulator 640×360"]
        direction LR
        W["📷 Webcam"] --> GB["GaussianBlur 5×5<br/>→ HSV"] --> IR["inRange<br/>đỏ ×2 dải · xanh lá · xanh dương"] --> MO["OR 3 mask<br/>Open ×1 + Close ×2 (5×5)"] --> CT["Contour lớn nhất<br/>≥ 1 % ảnh"] --> CL["Màu = mask nhiều điểm ảnh nhất<br/>→ confidence → thùng đích"]
    end
    subgraph LV["🧩 labview/PythonToLabview.vi – LabVIEW 2019"]
        UR["UDP Read<br/>Scan From String"]
        GUI["🖥️ Giao diện<br/>CanhTay.ctl · Sel-basket.ctl · POWER-button.ctl"]
        SV["Shared Variables OPC1/Dev04/BaiTap<br/>DECISION · STATUS · OPERATE · ERRO-CODE"]
    end
    DB["🗄️ DB service :9100<br/>không có trong repo"]
    PLC["🏭 PLC"]
    CL -->|"UDP :9000 · mỗi 2 giây"| UR
    CL -->|"TCP JSON :9100"| DB
    UR --> GUI
    UR --> SV --> PLC

    classDef input fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    classDef ctrl fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
    classDef comm fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#E65100
    classDef proc fill:#EDE7F6,stroke:#5E35B1,stroke-width:2px,color:#311B92
    classDef store fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064
    classDef out fill:#FFEBEE,stroke:#E53935,stroke-width:2px,color:#B71C1C
    class W input
    class GB,IR,MO,CT,CL proc
    class UR,SV comm
    class GUI out
    class DB store
    class PLC ctrl
    style PY fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style LV fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
```

Định dạng gói tin:

| Kênh | Ví dụ |
|---|---|
| UDP → LabVIEW :9000 | `R01 2026-03-11_15:46:00 SORTING red red_bin success 0.99` |
| LabVIEW `Scan From String` | `%s %<%Y-%m-%d_%H:%M:%S>T %s %s %s %s %f` |
| TCP → DB service :9100 | `{"robot_id":"R01", ..., "confidence":0.99}\n` |

<sub>🟦 Đầu vào / cảm biến · 🟩 Vi điều khiển / bộ điều khiển · 🟨 Truyền thông · 🟪 Xử lý / AI · 🩵 Lưu trữ / Cloud · 🟥 Đầu ra / cơ cấu chấp hành</sub>

### Ngưỡng HSV (OpenCV: H 0–180)
| Màu | H | S | V |
|---|---|---|---|
| Đỏ | 0–10 **và** 170–180 | 110–255 | 70–255 |
| Xanh lá | 40–85 | 70–255 | 70–255 |
| Xanh dương | 95–140 | 80–255 | 60–255 |

- **Độ tin cậy** = 0.7 × (tỉ lệ điểm ảnh của màu trội) + 0.3 × min(1.5 × độ lấp đầy bbox, 1), giới hạn tối đa 0.99.
- **Logic quyết định:**
  - red → `red_bin`, green → `green_bin`, blue → `blue_bin`, màu khác → `reject_bin`;
  - không có vật → trạng thái `WAIT_OBJECT`;
  - bấm nút **FAIL** → trạng thái `ERROR` / `fail` để giả lập robot gặp lỗi.

### Gói tin
| Kênh | Nội dung |
|---|---|
| UDP → LabVIEW | `robot_id timestamp status color target_bin action_result confidence`, khớp với format `Scan From String` ở trên |
| TCP → DB | JSON 1 dòng: `robot_id, timestamp, status, object_color_detected, target_bin, action_result, confidence` |

## 📊 Dữ liệu & tiền xử lý ảnh

### Dữ liệu đầu vào

| Mục | Giá trị |
|---|---|
| Nguồn | Webcam `CAMERA_INDEX = 0`, đặt độ phân giải **640 × 360** (`cv2.CAP_PROP_FRAME_WIDTH/HEIGHT`) |
| Định dạng | Ảnh màu BGR 8 bit, xử lý **từng khung** trong vòng lặp giao diện |
| Bộ dữ liệu huấn luyện | **Không có**: phương pháp dùng **ngưỡng màu HSV cố định**, không phải học máy |
| Dữ liệu kiểm thử | Ảnh mô phỏng 640 × 360 (nền xám, khối màu đặc) ở mục 2 |
| Dữ liệu xuất | Gói UDP gửi LabVIEW và JSON gửi dịch vụ DB, mỗi `SEND_INTERVAL = 2` giây |

### Các bước tiền xử lý (`detect_object_and_color`)

```mermaid
flowchart LR
    F["📷 Khung BGR<br/>640 × 360 × 3"] --> B["🌫️ Gaussian Blur 5×5"] --> H["🎨 BGR → HSV<br/>H 0–180 · S, V 0–255"]
    subgraph MASK["🧪 Mặt nạ màu · cv2.inRange"]
        MR["🔴 Đỏ<br/>H 0–10 ∪ 170–180"]
        MG["🟢 Xanh lá<br/>H 40–85"]
        MB["🔵 Xanh dương<br/>H 95–140"]
    end
    U["➕ Hợp 3 mặt nạ<br/>bitwise_or"] --> MO["🧹 OPEN ×1 → CLOSE ×2<br/>kernel 5×5"] --> C["🔲 findContours<br/>chọn vùng lớn nhất<br/>> 1 % khung (2.304 px)"]
    C --> CNT["🔢 Đếm điểm ảnh từng màu<br/>trong hình chữ nhật bao"] --> OUT["🎯 Màu trội · bbox<br/>độ tin cậy 0–0,99"]
    H --> MR & MG & MB --> U
    classDef input fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    classDef ctrl fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
    classDef comm fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#E65100
    classDef proc fill:#EDE7F6,stroke:#5E35B1,stroke-width:2px,color:#311B92
    classDef store fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064
    classDef out fill:#FFEBEE,stroke:#E53935,stroke-width:2px,color:#B71C1C
    class F input
    class B,H,MR,MG,MB,U,MO comm
    class C,CNT proc
    class OUT out
    style MASK fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
```

<sub>🟦 Dữ liệu vào · 🟨 Tiền xử lý · 🟪 Trích đặc trưng / mô hình · 🩵 Lưu trữ · 🟥 Đầu ra</sub>

| # | Việc làm | Code | Lý do | Kết quả |
|:-:|---|---|---|---|
| 1 | **Gaussian Blur 5×5** | `cv2.GaussianBlur(frame, (5,5), 0)` | Giảm nhiễu hạt của webcam để mặt nạ màu ít lốm đốm | Ảnh mượt 640×360×3 |
| 2 | **Đổi BGR → HSV** | `cv2.cvtColor(blur, COLOR_BGR2HSV)` | Trong HSV, **màu sắc (H)** tách khỏi **độ sáng (V)**, nên ngưỡng màu ít bị ảnh hưởng bởi ánh sáng hơn so với RGB | 3 kênh H, S, V |
| 3 | **Phân ngưỡng từng màu** | `cv2.inRange` với 3 dải ở bảng trên; màu đỏ dùng **2 dải** (0–10 và 170–180) rồi `bitwise_or` | Màu đỏ nằm ở cả hai đầu vòng Hue. Ngưỡng S, V tối thiểu (60–110) loại vùng xám, trắng và quá tối | 3 mặt nạ nhị phân |
| 4 | **Hợp 3 mặt nạ** | `bitwise_or` | Tìm vật bất kể màu nào trong 3 màu | 1 mặt nạ chung |
| 5 | **Lọc nhiễu hình thái học** | `MORPH_OPEN` ×1 rồi `MORPH_CLOSE` ×2, kernel 5×5 | OPEN xoá đốm nhỏ; CLOSE lấp lỗ hổng bên trong vật | Vùng vật liền khối |
| 6 | **Tìm đường bao, chọn vật lớn nhất** | `findContours(RETR_EXTERNAL)`; diện tích > 1 % khung | Bỏ vùng nhiễu còn sót; chỉ xử lý 1 vật mỗi khung | 1 hình chữ nhật bao `(x, y, w, h)` |
| 7 | **Bỏ phiếu màu trội** | `countNonZero` của từng mặt nạ màu trong hình chữ nhật bao; lấy màu có nhiều điểm ảnh nhất | Vật có thể có vùng phản chiếu hoặc bóng mang màu khác | Màu + độ tin cậy = 0,7 × tỉ lệ màu trội + 0,3 × min(1,5 × độ lấp đầy, 1) |

### 🎯 Đầu vào → đầu ra

| Thành phần | Mô tả |
|---|---|
| **Đầu vào** | 1 khung ảnh **640 × 360 × 3** (≈ 691.000 giá trị) |
| **Đầu ra nhận diện** | `found` (có/không có vật) · `bbox` (4 số) · `color` ∈ {red, green, blue, unknown} · `confidence` (0–0,99) |
| **Đầu ra điều khiển** | `target_bin` ∈ {red_bin, green_bin, blue_bin, reject_bin} · `status` ∈ {SORTING, WAIT_OBJECT, ERROR} · `action_result` → gói UDP 7 trường gửi LabVIEW |

**Vì sao giảm từ hàng trăm nghìn giá trị xuống vài trường:**
- PLC chỉ cần biết **đưa vật vào thùng nào**, nên toàn bộ khung ảnh được rút gọn thành **1 nhãn màu** và **1 vị trí**.
- Dùng **ngưỡng HSV thay cho học máy** vì chỉ cần phân biệt 3 màu cơ bản tương phản cao. Cách này không cần dữ liệu huấn luyện và chạy nhanh trên CPU, đủ để LabVIEW nhận gói tin mỗi 2 giây.

## 2. Kết quả kiểm thử logic nhận diện
Chạy hàm `detect_object_and_color` trên ảnh mô phỏng 640×360 (nền xám, khối màu đặc):

| Đầu vào | Màu | Conf | Trạng thái | Gói UDP |
|---|---|---|---|---|
| Khối đỏ 120×120 | red | 0.99 | SORTING | `R01 … SORTING red red_bin success 0.99` |
| Khối xanh lá 120×120 | green | 0.99 | SORTING | `… green green_bin success 0.99` |
| Khối xanh dương 120×120 | blue | 0.99 | SORTING | `… blue blue_bin success 0.99` |
| Khối **vàng** 120×120 | unknown | 0.00 | WAIT_OBJECT | `… unknown reject_bin waiting 0.00` |
| Khối đỏ **30×30** (< 1 % khung hình) | unknown | 0.00 | WAIT_OBJECT | vật quá nhỏ bị bỏ qua |
| Khối đỏ 50×50 | red | 0.99 | SORTING | ngưỡng diện tích tối thiểu là 2 304 px |
| Khối đỏ + nút FAIL | red | 0.99 | ERROR | `… ERROR red red_bin fail 0.99` |

## 3. Cài đặt và chạy

```bash
cd python
python -m venv venv && venv\Scripts\activate        # Linux: source venv/bin/activate
pip install -r requirements.txt                      # numpy 1.26.4, opencv-python 4.10, Pillow 10.4
python camera.py
```
1. Mở `labview/PythonToLabview.lvproj` bằng **LabVIEW 2019** trở lên. Cần module **DSC** để dùng Shared Variable OPC, và OPC server của Mitsubishi (MX OPC) đã cấu hình `Dev04`.
2. Chạy `PythonToLabview.vi` để mở cổng UDP 9000.
3. Trong giao diện Python, nhập **IP máy chạy LabVIEW** và cổng (mặc định 9000), IP/cổng dịch vụ DB (mặc định 9100).

## 4. Ưu điểm
- **Tách lớp rõ ràng**: thị giác máy (Python) → giám sát và điều khiển (LabVIEW) → thiết bị (PLC qua OPC), giống kiến trúc SCADA thực tế.
- Thuật toán nhẹ, không cần GPU hay dữ liệu huấn luyện. Xử lý màu đỏ ở hai đầu dải Hue. Morphology lọc nhiễu, có ngưỡng diện tích tối thiểu.
- Định dạng UDP được thiết kế **khớp sẵn với `Scan From String`** của LabVIEW. Có thêm JSON cho cơ sở dữ liệu, dễ mở rộng.
- Giao diện Tkinter gọn: khung camera có vẽ bbox và trạng thái, ô gói tin vừa gửi, lịch sử gửi, nút FAIL để kiểm thử xử lý lỗi.
- Đóng camera và socket an toàn khi thoát (`on_close`).

## 5. Nhược điểm / hạn chế
1. **IP mặc định `0.0.0.0`**: trên Windows, gửi UDP hoặc kết nối TCP tới 0.0.0.0 sẽ báo lỗi. Phải nhập IP thật mới chạy được.
2. Kết nối TCP (timeout 0.25 s) và gửi UDP chạy **ngay trong luồng giao diện**. Khi dịch vụ DB không chạy, mỗi 2 giây giao diện bị khựng. Repo **không có chương trình nhận TCP và lưu DB** ở cổng 9100.
3. Ngưỡng HSV cố định, **nhạy với ánh sáng và cân bằng trắng** của camera. Chỉ xử lý **một vật lớn nhất** mỗi khung. Không theo dõi vật qua các khung, nên cùng một vật được gửi lặp lại mỗi 2 giây.
4. Độ tin cậy là **công thức heuristic**, thường bão hoà ở 0.99, không phải xác suất thật.
5. Ở chế độ FAIL vẫn gửi `target_bin` theo màu (ví dụ `red_bin`). Phía nhận phải dựa vào `status` để không thực thi lệnh.
6. Ô nhập cổng trên giao diện chỉ rộng 24 px nên khó đọc. Thông số (ROBOT_ID, chu kỳ gửi) phải sửa trong code.
7. File `.vi` là nhị phân của LabVIEW 2019, chỉ mở được bằng LabVIEW. Shared Variable OPC cần DSC và OPC server đúng cấu hình `Dev04`.
8. **Vật màu khác không bao giờ vào `reject_bin`**: mặt nạ chung chỉ gồm đỏ, xanh lá, xanh dương, nên vật màu vàng, cam hay tím **không được phát hiện** và hệ thống báo `WAIT_OBJECT` (đúng như kết quả kiểm thử khối vàng ở mục 2). Nhánh "màu khác → `reject_bin`" vì vậy không xảy ra với vật thật. Muốn loại vật lạ cần tách nền (theo độ bão hoà hoặc so với ảnh nền) rồi mới phân loại màu.
9. **Đếm màu trên mặt nạ chưa lọc nhiễu và trên cả hình chữ nhật bao**: `roi_red/green/blue` lấy từ mặt nạ **trước** bước OPEN/CLOSE, và tính trên toàn bộ hình chữ nhật thay vì chỉ trong đường bao vật. Điểm nhiễu hoặc một vật khác nằm trong hình chữ nhật cũng được tính phiếu. Nên dùng mặt nạ của chính đường bao (`drawContours` lấp đầy) khi đếm.

## 6. Hướng khắc phục & tối ưu
- Đặt IP mặc định `127.0.0.1`. Chuyển gửi mạng sang **thread/queue** riêng, kiểm tra IP và cổng hợp lệ. Bổ sung `db_server.py` (socketserver nhận JSON, ghi MySQL/SQLite).
- **Hiệu chỉnh HSV bằng thanh trượt** và lưu file cấu hình. Thêm cân bằng trắng hoặc CLAHE trên kênh V. Xử lý **nhiều vật** và theo dõi bằng centroid để chỉ gửi **một lần cho mỗi vật**. Thêm vùng quan tâm (ROI) trên băng tải.
- Gửi kèm **toạ độ tâm vật** (đổi sang mm nhờ hiệu chuẩn camera) để PLC hoặc robot tự gắp. Gửi `target_bin = none` khi có lỗi.
- Phía LabVIEW: thêm ACK/heartbeat và timeout mất kết nối. Ghi log sự kiện. Có thể thay OPC DA bằng **OPC UA** hoặc MC Protocol.
- Nâng cấp nhận diện: thêm hình dạng (approxPolyDP), hoặc YOLO-nano khi vật không phân biệt được chỉ bằng màu.

## 🔐 Lỗ hổng còn tồn tại & hướng khắc phục (dành cho người tải về sử dụng)

> Đánh giá tĩnh mã nguồn ngày 13/12/2026. Dự án phục vụ **học tập**, chưa được kiểm thử bảo mật để dùng trong môi trường thật. Nếu tải về sử dụng, hãy đọc bảng dưới và khắc phục các mục 🔴 trước khi triển khai.

| # | Lỗ hổng | Vị trí | Mức | Rủi ro | Cách khắc phục |
|:-:|---|---|:-:|---|---|
| 1 | OPC (`GX3OPC.lvlib`) không phân quyền, PLC điều khiển cơ cấu thật | `labview/` | 🔴 Cao | Ai truy cập được máy LabVIEW/OPC có thể ghi `OPERATE`/`DECISION` cho PLC | Giữ LabVIEW + OPC trên máy riêng, mạng riêng; thêm E-STOP phần cứng cho băng tải |
| 2 | Gói UDP gửi quyết định phân loại không xác thực | `python/camera.py` (`sendto` → cổng 9000) | 🟠 Trung bình | Máy khác trong mạng gửi gói UDP giả tới LabVIEW là đổi được thùng phân loại / kích hoạt PLC | LabVIEW chỉ nhận gói từ IP của máy Python; thêm mã bí mật/HMAC và số thứ tự vào gói |
| 3 | Chế độ *FAIL* gửi `ERROR` nhưng PLC có thể bỏ qua | `camera.py` + ladder PLC | 🟠 Trung bình | Nếu PLC không xử lý mã lỗi, sản phẩm vẫn đi vào thùng mặc định | PLC đưa sản phẩm vào thùng loại bỏ khi nhận lỗi hoặc khi quá thời gian không có gói |
| 4 | Địa chỉ đích mặc định `0.0.0.0` | `python/camera.py` (`DEFAULT_UDP_IP`, `DEFAULT_DB_IP`) | 🟡 Thấp | `0.0.0.0` không phải địa chỉ đích hợp lệ → gửi lỗi nếu quên sửa | Đặt mặc định `127.0.0.1` hoặc IP thật của máy LabVIEW |

### ✅ Checklist trước khi chạy

- [ ] Sửa IP đích UDP/TCP cho đúng máy LabVIEW.
- [ ] Chạy trong mạng riêng của dây chuyền, có E-STOP.

---
*Bài tập/đồ án tích hợp Python – LabVIEW – PLC · Python 3, OpenCV, Tkinter, UDP/TCP, LabVIEW 2019 DSC, Mitsubishi OPC.*
