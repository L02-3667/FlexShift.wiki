# Home — Project Overview

## 1) Tên dự án
- **Tên dự án:** FlexShift 
- **Khẩu hiệu / Slogan:** Nhận ca nhanh - Duyệt ca rõ - Không còn trôi lịch
- **Dòng mô tả (1 dòng):** Ứng dụng hỗ trợ đăng ký và trao đổi ca làm dành cho sinh viên làm thêm

---

## 2) Mục đích & Mục tiêu

### 2.1 Mục đích
FlexShift Mobile được xây dựng nhằm giải quyết tình trạng quản lý và điều phối ca làm còn rời rạc tại các cửa hàng nhỏ có nhiều nhân viên part-time. Trong thực tế, việc đăng ký ca trống, xin nghỉ hoặc đổi ca thường được thực hiện qua các nhóm chat, khiến thông tin dễ bị trôi, thiếu minh bạch và phát sinh nhầm lẫn về trạng thái xác nhận. FlexShift cung cấp một nền tảng tập trung giúp hiển thị ca trống theo thời gian thực, cho phép nhân viên chủ động nhận ca khi cửa hàng thiếu người, đồng thời gửi và theo dõi yêu cầu đổi ca hoặc xin nghỉ theo một quy trình rõ ràng với trạng thái cụ thể. Ứng dụng hướng đến việc đơn giản hóa quy trình quản lý ca, đảm bảo minh bạch giữa nhân viên và quản lý, và tối ưu hóa trải nghiệm sử dụng cho mô hình cửa hàng nhỏ thay vì tích hợp các chức năng nhân sự phức tạp ngoài phạm vi cần thiết.

### 2.2 Mục tiêu
- G1: Cho phép nhân viên hoàn tất đăng ký lịch làm tuần mới chỉ với 3-5 thao tác chạm trên điện thoại.
- G2: Cung cấp giao diện lịch cá nhân hóa, giúp sinh viên quản lý cân bằng giữa việc học và việc làm ngay trên thiết bị di động.
- G3: Hiển thị danh sách ca làm theo thời gian thực, giúp nhân viên biết chính xác ca nào còn trống, ca nào đã có người đăng ký để tránh trùng lặp.
- G4: Tự động kiểm tra xung đột lịch khi nhân viên đăng ký hoặc nhận ca mới nhằm hạn chế tình trạng trùng ca hoặc vượt quá số ca cho phép.
- G5: Xây dựng quy trình giúp sinh viên tự tìm người thay thế khi có lịch học đột xuất, giảm gánh nặng liên lạc cho chủ quản.
- G6: Tự động gửi thông báo nhắc nhở trước giờ vào ca hoặc khi có thông báo quan trọng từ chủ quán để giảm tình trạng quên ca.
- G7: Cung cấp cơ chế gửi và theo dõi yêu cầu đổi ca hoặc xin nghỉ với trạng thái rõ ràng (Pending / Approved / Rejected) nhằm đảm bảo minh bạch trong quá trình xử lý.
- G8: Lưu trữ lịch sử các lần đổi ca và xác nhận để giải quyết các tranh chấp hoặc hiểu lầm về lịch trình giữa các thành viên.
- G9: Cung cấp bảng tổng kết số giờ đã làm việc trong tuần/tháng giúp sinh viên tự đối soát và quản lý thu nhập cá nhân dễ dàng.
- G10: Đảm bảo mọi thay đổi về ca làm đều được ghi nhận và cập nhật trạng thái rõ ràng trong hệ thống, tránh phụ thuộc vào trao đổi ngoài ứng dụng.

---

## 3) Nghiên cứu thị trường

### 3.1 Tìm 5 sản phẩm tương tự
**3.1.1. When I Work**
* **Nền tảng:** iOS, Android
* **Đối tượng:** Doanh nghiệp nhỏ → vừa
* **Chức năng chính:** Lập lịch ca, đổi ca, đăng ký ca trống, chat nội bộ, chấm công.
* **Đánh giá:** Mạnh về quản lý tổng thể, nhưng nhiều tính năng → phức tạp với quán nhỏ.

**3.1.2. Deputy**
* **Nền tảng:** iOS, Android
* **Đối tượng:** Doanh nghiệp vừa – lớn
* **Chức năng chính:** Sắp lịch thông minh, đăng ký ca, phê duyệt đổi ca, quản lý nhân sự tổng thể.
* **Đánh giá:** Rất mạnh, nhưng quá phức tạp & chi phí cao cho quán nhỏ.

**3.1.3. Homebase**
* **Nền tảng:** iOS, Android
* **Đối tượng:** Quán cà phê, cửa hàng nhỏ
* **Chức năng chính:** Lập lịch, nhắn tin, chấm công, payroll.
* **Đánh giá:** Phù hợp doanh nghiệp nhỏ, nhưng giao diện nặng & nhiều module.

**3.1.4. Sling**
* **Nền tảng:** iOS, Android
* **Đối tượng:** Nhà hàng, bán lẻ
* **Chức năng chính:** Lập lịch, đổi ca, chat, thông báo.
* **Đánh giá:** Bị phản ánh là app phức tạp, nhiều lỗi, UX chưa tốt.

**3.1.5. Zoomshift**
* **Nền tảng:** iOS, Android
* **Đối tượng:** Nhân viên theo giờ
* **Chức năng chính:** Lập lịch, đổi ca, đăng ký ca trống, thông báo.
* **Đánh giá:** Giao diện đơn giản hơn, nhưng chưa tập trung riêng cho mô hình quán nhỏ tại châu Á.

---

### 3.2. Bảng so sánh

| Tiêu chí | When I Work | Homebase | Sling | ZoomShift | Deputy | SmartShift (Đề xuất) |
|---|---|---|---|---|---|---|
| **Nền tảng** | iOS / Android | iOS / Android | iOS / Android | iOS / Android | iOS / Android | **iOS / Android** |
| **Đối tượng mục tiêu** | DN vừa & lớn | SMB tổng quát | Mọi quy mô | Quán nhỏ, F&B | DN lớn | **Quán nhỏ, nhân viên sinh viên** |
| **Xem lịch ca cá nhân** | ✅ | ✅ | ✅ | ✅ | ✅ | **✅** |
| **Nhân viên tự đăng ký ca trống** | ✅ | ✅ | ✅ | ✅ | ✅ | **✅** |
| **Yêu cầu đổi / hủy ca** | ✅ | ✅ | ✅ | ✅ | ✅ | **✅** |
| **Xác nhận ca từ quản lý** | ✅ | ✅ | ✅ | ✅ | ✅ | **✅** |
| **Thông báo** | ✅ | ✅ | ✅ | ✅ | ✅ | **✅** |
| **Giao diện đơn giản, dễ dùng** | ⚠️ Trung bình | ✅ | ✅ | ✅ | ⚠️ Phức tạp | **✅ (ưu tiên)** |
| **Phù hợp quán siêu nhỏ (<10 nhân viên)**| ⚠️ | ✅ | ✅ | ✅ | ❌ | **✅** |
| **Ngôn ngữ tiếng Việt** | ❌ | ❌ | ❌ | ❌ | ❌ | **✅** |
| **Tính năng bảng lương / HR** | ✅ (nặng) | ✅ (nặng) | ⚠️ | ⚠️ | ✅ (nặng) | **❌ (ngoài phạm vi)** |
| **Gói miễn phí** | ⚠️ 14 ngày trial| ✅ | ✅ | ⚠️ 14 ngày trial| ❌ | **✅ (định hướng)** |
| **Giá khởi điểm** | $2.50/user/tháng | Miễn phí | Miễn phí | $15/tháng | $4.5/user/tháng | **—** |

> **Chú thích:** ✅ Có | ⚠️ Có nhưng hạn chế | ❌ Không có

---

### 3.3. Insights - Cơ Hội & Lỗ Hổng Thị Trường

**3.3.1. Insight 1: Thị trường đang thiếu app chuyên cho quán nhỏ, sinh viên**
* **Thực trạng:** Các ứng dụng hiện tại thiết kế cho doanh nghiệp lớn, nhồi nhét nhiều module (payroll, HR, báo cáo) gây quá tải cho quán nhỏ và không tối ưu cho mô hình sinh viên làm part-time linh hoạt.
* **Cơ hội SmartShift:** Tập trung đúng bài toán thực tế: *“Xem ca → Đăng ký → Đổi ca → Chủ quán duyệt → Thông báo”*.

**3.3.2. Insight 2: Quán nhỏ tại Việt Nam vẫn dùng Zalo / Excel / ghi giấy**
* **Thực trạng:** Việc gửi lịch ca qua Zalo, đổi ca bằng cách chat thủ công rất dễ dẫn đến sót ca, thiếu người, nhầm lịch.
* **Cơ hội SmartShift:** Xây dựng quy trình số hóa cực gọn nhẹ, phù hợp thói quen người Việt với UI đơn giản, Flow ngắn, ngôn ngữ thuần Việt.

**3.3.3. Insight 3: Sinh viên cần tính linh hoạt & chủ động**
* **Thực trạng:** Sinh viên có lịch học thay đổi liên tục, phát sinh nhu cầu xem ca nhanh, đăng ký ca trống và đổi ca nhanh.
* **Cơ hội SmartShift:** Giải quyết đúng pain point bằng cách cho phép ca trống hiển thị rõ ràng, 1 chạm đăng ký và quy trình đổi ca minh bạch.

**3.3.4. Insight 4: Lỗ hổng UX trong các app hiện tại**
* **Thực trạng:** Phản hồi từ cộng đồng cho thấy các app hiện tại phức tạp, quá nhiều tính năng không cần thiết, UX nặng nên khó dùng cho nhân viên trẻ.
* **Cơ hội SmartShift:** Định hướng UX theo tiêu chí: *"Minimal – Simple – Fast"*.
---

## 4) Mô hình kinh doanh (Business Model Canvas)

![Business Model](https://github.com/L02-3667/FlexShift/blob/main/wiki_images/Screenshot%202026-03-04%20204952.png)
---

## 5) Tính năng MVP
### 5.1 Danh sách các tính năng MVP
Dựa trên mục tiêu của ứng dụng SmartShift là hỗ trợ nhân viên part-time đăng ký và quản lý ca làm linh hoạt tại các quán nhỏ, các tính năng cốt lõi được xác định cho phiên bản MVP bao gồm:
* Đăng ký / Đăng nhập tài khoản
* Xem lịch ca cá nhân
* Xem danh sách ca trống
* Đăng ký ca làm
* Chủ quán xác nhận yêu cầu đăng ký ca
* Xem lịch ca theo ngày (dành cho chủ quán)

---

### 5.2 Ma trận Impact – Effort
Để xác định mức độ ưu tiên phát triển, các tính năng được đánh giá dựa trên:
* **Impact:** mức độ giải quyết vấn đề quản lý ca làm
* **Effort:** độ phức tạp khi phát triển

| Tính năng | Impact | Effort | Mức ưu tiên |
|---|---|---|---|
| Đăng ký / Đăng nhập | Cao | Thấp | MVP |
| Xem lịch ca cá nhân | Cao | Thấp | MVP |
| Xem ca trống | Cao | Thấp | MVP |
| Đăng ký ca làm | Cao | Thấp | MVP |
| Chủ quán xác nhận ca | Cao | Trung bình | MVP |
| Xem lịch ca theo ngày | Trung bình | Thấp | MVP |
| Đổi ca | Trung bình | Cao | Phiên bản sau |
| Thông báo thay đổi ca | Trung bình | Cao | Phiên bản sau |
| Chat nội bộ | Thấp | Cao | Phiên bản sau |

---

### 5.3 Giải thích lý do chọn các tính năng MVP

Các tính năng được lựa chọn cho phiên bản MVP nhằm giải quyết trực tiếp vấn đề chính của hệ thống là quản lý và đăng ký ca làm cho nhân viên part-time.

* Trước hết, chức năng đăng ký / đăng nhập giúp hệ thống xác định người dùng và phân quyền giữa nhân viên và chủ quán. 
* Chức năng xem lịch ca cá nhân giúp nhân viên theo dõi lịch làm việc của mình và tránh trùng lịch học. 
* Tính năng xem ca trống và đăng ký ca cho phép nhân viên chủ động lựa chọn ca làm phù hợp mà không cần trao đổi qua tin nhắn như cách quản lý truyền thống. 
* Bên cạnh đó, chức năng chủ quán xác nhận ca đảm bảo việc phân công ca làm được kiểm soát và tránh tình trạng thiếu hoặc dư nhân sự. 
* Các tính năng như đổi ca, thông báo thay đổi ca hoặc chat nội bộ được xem là các tính năng mở rộng và sẽ được phát triển trong các phiên bản sau do yêu cầu kỹ thuật phức tạp hơn.
## 6) User Flows (2 luồng chính)
**User Interaction Flow – Approve Shift Request**

Quy trình này mô tả cách chủ quán phê duyệt yêu cầu đăng ký ca làm từ nhân viên.
```mermaid
graph TD
    A["Bắt đầu"] --> B["Mở ứng dụng FlexShift"]
    B --> C["Đăng nhập"]
    C --> D["Trang quản lý ca"]
    D --> E["Xem danh sách yêu cầu đăng ký ca"]
    E --> F["Chọn yêu cầu"]
    F --> G["Kiểm tra lịch làm"]
    G --> H{"Phê duyệt yêu cầu?"}
    H -- "Đồng ý" --> I["Cập nhật lịch ca"]
    H -- "Từ chối" --> J["Yêu cầu bị từ chối"]
    I --> K["Thông báo cho nhân viên"]
    J --> K
    K --> L["Kết thúc"]
```
**User Interaction Flow – Register Shift**

Quy trình mô tả cách nhân viên đăng ký ca làm trong ứng dụng FlexShift.
```mermaid
graph TD
A[Start] --> B[Mở ứng dụng FlexShift]
B --> C[Đăng nhập / Đăng ký]
C --> D[Trang chủ]
D --> E[Xem danh sách ca trống]
E --> F[Chọn ca muốn đăng ký]
F --> G[Đăng ký ca]
G --> H[Gửi yêu cầu đến chủ quản]
H --> I{Chủ quản phê duyệt}

I -- Có --> J[Ca được thêm vào lịch làm]
I -- Không --> K[Yêu cầu bị từ chối]

J --> L[End]
K --> L

```