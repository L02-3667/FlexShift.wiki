<div align="center">
  <strong>Điều hướng:</strong> [[[Trang chủ|Home]] | [[Nghiên cứu thị trường|Nghien-cuu-thi-truong]] | [[Mô hình kinh doanh|Mo-hinh-kinh-doanh]] | [[Tính năng MVP|Tinh-nang-MVP]] | [[User Flows|User-Flows]]
</div>

## Mục lục
* [1. Tên dự án](#1-tên-dự-án)
* [2. Mục đích & Mục tiêu](#2-mục-đích--mục-tiêu)
  * [2.1 Mục đích](#21-mục-đích)
  * [2.2 Mục tiêu](#22-mục-tiêu)
* [3. Nghiên cứu thị trường](#3-nghiên-cứu-thị-trường)
  * [3.1 Tìm 5 sản phẩm tương tự](#31-tìm-5-sản-phẩm-tương-tự)
  * [3.2. Bảng so sánh](#32-bảng-so-sánh)
  * [3.3. Những điểm rút ra và cơ hội cho giải pháp](#33-những-điểm-rút-ra-và-cơ-hội-cho-giải-pháp)
* [4. Mô hình kinh doanh - Business Model Canvas](#4-mô-hình-kinh-doanh---business-model-canvas)
* [5. Tính năng MVP](#5-tính-năng-mvp)
  * [5.1 Danh sách các tính năng MVP](#51-danh-sách-các-tính-năng-mvp)
  * [5.2 Ma trận Impact – Effort](#52-ma-trận-impact--effort)
  * [5.3 Giải thích lý do chọn các tính năng MVP](#53-giải-thích-lý-do-chọn-các-tính-năng-mvp)
* [6. User Flows](#6-user-flows)
  * [6.1 Approve Shift Request](#61-approve-shift-request)
  * [6.2 Register Shift](#62-register-shift)

---
# Home — Project Overview

## 1) Tên dự án
- **Tên dự án:** FlexShift 
- **Khẩu hiệu / Slogan:** Nhận ca nhanh - Duyệt ca rõ - Không còn trôi lịch
- **Dòng mô tả:** Ứng dụng hỗ trợ đăng ký và trao đổi ca làm dành cho người làm thêm part-time
---

## 2) Mục đích & Mục tiêu

### 2.1 Mục đích
FlexShift được xây dựng nhằm giải quyết tình trạng quản lý và điều phối ca làm còn rời rạc tại các cửa hàng nhỏ có nhiều nhân viên part-time. Trong thực tế, việc đăng ký ca trống, xin nghỉ hoặc đổi ca thường được thực hiện qua các nhóm chat, khiến thông tin dễ bị trôi, thiếu minh bạch và phát sinh nhầm lẫn về trạng thái xác nhận. FlexShift cung cấp một nền tảng tập trung giúp hiển thị ca trống theo thời gian thực, cho phép nhân viên chủ động nhận ca khi cửa hàng thiếu người, đồng thời gửi và theo dõi yêu cầu đổi ca hoặc xin nghỉ theo một quy trình rõ ràng với trạng thái cụ thể. Ứng dụng hướng đến việc đơn giản hóa quy trình quản lý ca, đảm bảo minh bạch giữa nhân viên và quản lý, và tối ưu hóa trải nghiệm sử dụng cho mô hình cửa hàng nhỏ thay vì tích hợp các chức năng nhân sự phức tạp ngoài phạm vi cần thiết.

## 2.2 Mục tiêu

Hệ thống hướng đến việc hỗ trợ nhân viên quản lý lịch làm việc một cách thuận tiện, rõ ràng và nhất quán ngay trên thiết bị di động.

- Giúp nhân viên đăng ký lịch làm cho tuần mới nhanh chóng với số thao tác tối thiểu.
- Cung cấp giao diện lịch cá nhân để người dùng dễ theo dõi, sắp xếp và cân bằng giữa việc học, việc riêng và công việc.
- Hiển thị danh sách ca làm được cập nhật theo thời gian thực, giúp người dùng nhận biết chính xác ca còn trống và ca đã có người đăng ký.
- Hỗ trợ kiểm tra xung đột lịch khi đăng ký hoặc nhận thêm ca, từ đó hạn chế tình trạng trùng ca hoặc vượt quá giới hạn ca làm.
- Cho phép người dùng chủ động tìm người thay ca khi có việc đột xuất, giảm bớt việc trao đổi thủ công ngoài ứng dụng.
- Gửi thông báo nhắc trước giờ vào ca và các thông báo quan trọng để người dùng không bỏ sót thông tin cần thiết.
- Cung cấp cơ chế gửi và theo dõi yêu cầu đổi ca hoặc xin nghỉ với trạng thái rõ ràng, minh bạch.
- Lưu trữ lịch sử đổi ca và xác nhận liên quan để thuận tiện cho việc tra cứu khi cần.
- Ghi nhận và cập nhật mọi thay đổi về ca làm trực tiếp trên hệ thống, giúp thông tin luôn thống nhất và dễ theo dõi.


---

## 3) Nghiên cứu thị trường

### 3.1 Tìm 5 sản phẩm tương tự
#### 3.1.1. When I Work
* **Nền tảng:** iOS, Android
* **Đối tượng:** Doanh nghiệp nhỏ → vừa
* **Chức năng chính:** Lập lịch ca, đổi ca, đăng ký ca trống, chat nội bộ, chấm công.
* **Đánh giá:** Mạnh về quản lý tổng thể, nhưng nhiều tính năng → phức tạp với quán nhỏ.

#### 3.1.2. Deputy
* **Nền tảng:** iOS, Android
* **Đối tượng:** Doanh nghiệp vừa – lớn
* **Chức năng chính:** Sắp lịch thông minh, đăng ký ca, phê duyệt đổi ca, quản lý nhân sự tổng thể.
* **Đánh giá:** Rất mạnh, nhưng quá phức tạp & chi phí cao cho quán nhỏ.

#### 3.1.3. Homebase
* **Nền tảng:** iOS, Android
* **Đối tượng:** Quán cà phê, cửa hàng nhỏ
* **Chức năng chính:** Lập lịch, nhắn tin, chấm công, payroll.
* **Đánh giá:** Phù hợp doanh nghiệp nhỏ, nhưng giao diện nặng & nhiều module.

#### 3.1.4. Sling
* **Nền tảng:** iOS, Android
* **Đối tượng:** Nhà hàng, bán lẻ
* **Chức năng chính:** Lập lịch, đổi ca, chat, thông báo.
* **Đánh giá:** Bị phản ánh là app phức tạp, nhiều lỗi, UX chưa tốt.

#### 3.1.5. Zoomshift
* **Nền tảng:** iOS, Android
* **Đối tượng:** Nhân viên theo giờ
* **Chức năng chính:** Lập lịch, đổi ca, đăng ký ca trống, thông báo.
* **Đánh giá:** Giao diện đơn giản hơn, nhưng chưa tập trung riêng cho mô hình quán nhỏ tại châu Á.

---

### 3.2. Bảng so sánh

| Tiêu chí | When I Work | Homebase | Sling | ZoomShift | Deputy | FlexShift |
|---|---|---|---|---|---|---|
| **Nền tảng** | iOS / Android | iOS / Android | iOS / Android | iOS / Android | iOS / Android | **Android** |
| **Đối tượng mục tiêu** | DN vừa và lớn | SMB tổng quát | Mọi quy mô | Quán nhỏ, F&B | DN lớn | **Quán nhỏ, nhân viên sinh viên** |
| **Xem lịch ca cá nhân** | Có | Có | Có | Có | Có | **Có** |
| **Nhân viên tự đăng ký ca trống** | Có | Có | Có | Có | Có | **Có** |
| **Yêu cầu đổi / hủy ca** | Có | Có | Có | Có | Có | **Có** |
| **Xác nhận ca từ quản lý** | Có | Có | Có | Có | Có | **Có** |
| **Thông báo** | Có | Có | Có | Có | Có | **Có** |
| **Giao diện đơn giản, dễ dùng** | Trung bình | Có | Có | Có | Trung bình | **Có** |
| **Phù hợp quán nhỏ**| Hạn chế | Có | Có | Có | Không | **Có** |
| **Ngôn ngữ tiếng Việt** | Không | Không | Không | Không | Không | **Có** |
| **Tính năng bảng lương / HR** | Có | Có| Hạn chế | Hạn chế | Có | **Cân nhắc** |
| **Gói miễn phí** | Dùng thử 14 ngày | Có | Có | Dùng thử 14 ngày | Không | **Có** |
| **Giá khởi điểm** | $2.50/tháng | Miễn phí | Miễn phí | $15/tháng | $4.5/tháng | **—** |

---

### 3.3. Những điểm rút ra và cơ hội cho giải pháp

Sau khi xem các sản phẩm tương tự trên thị trường, nhóm nhận thấy nhiều ứng dụng hiện nay vẫn chưa thật sự phù hợp với cách làm việc hằng ngày của các cửa hàng nhỏ và nhân viên làm thêm theo ca. Đây chính là khoảng trống mà FlexShift có thể giải quyết.

#### 3.3.1. Nhiều ứng dụng hiện tại quá phức tạp đối với cửa hàng nhỏ
Phần lớn các ứng dụng quản lý ca làm trên thị trường được xây dựng cho doanh nghiệp vừa hoặc lớn. Vì vậy, chúng thường có rất nhiều chức năng đi kèm như tính lương, quản lý nhân sự, báo cáo, hoặc trao đổi nội bộ. Những chức năng này có thể hữu ích với công ty lớn, nhưng lại khiến cửa hàng nhỏ khó sử dụng vì giao diện nặng và thao tác rườm rà.

**Cơ hội cho FlexShift:**  
FlexShift chỉ tập trung vào những việc thật sự cần thiết như xem ca, đăng ký ca trống, gửi yêu cầu đổi ca hoặc xin nghỉ, chờ duyệt và nhận thông báo. Nhờ đó, người dùng có thể hoàn thành công việc nhanh hơn và dễ sử dụng hơn.

#### 3.3.2. Nhiều cửa hàng nhỏ vẫn đang quản lý lịch làm theo cách thủ công
Hiện nay, nhiều quán cà phê, cửa hàng tiện lợi hoặc cửa hàng nhỏ vẫn chia sẻ lịch làm qua nhóm chat, bảng tính hoặc ghi chép tay. Cách làm này dễ dẫn đến tình trạng thông tin bị trôi, bỏ sót tin nhắn, nhầm lịch hoặc không rõ ai đã xác nhận.

**Cơ hội cho FlexShift:**  
FlexShift đưa toàn bộ thông tin liên quan đến ca làm về một nơi duy nhất. Người dùng không cần tìm lại tin nhắn cũ mà chỉ cần mở ứng dụng để xem ca trống, yêu cầu đổi ca, trạng thái duyệt và các cập nhật mới nhất.

#### 3.3.3. Nhân viên là sinh viên cần sự linh hoạt
Đối với sinh viên làm thêm, lịch học, lịch thi và việc cá nhân có thể thay đổi thường xuyên. Vì vậy, các bạn cần một công cụ giúp mình xem ca nhanh, đăng ký ca phù hợp với thời gian rảnh và xử lý việc đổi ca khi có việc đột xuất.

**Cơ hội cho FlexShift:**  
FlexShift được thiết kế để hỗ trợ sự linh hoạt này. Người dùng có thể nhanh chóng xem ca còn trống, đăng ký ca phù hợp và gửi yêu cầu đổi ca hoặc xin nghỉ khi cần.

#### 3.3.4. Nhiều ứng dụng hiện nay chưa thân thiện với người dùng hằng ngày
Một số ứng dụng hiện tại có nhiều chức năng, nhưng lại gây cảm giác khó hiểu, rối mắt hoặc mất nhiều bước để hoàn thành một việc đơn giản. Điều này không phù hợp với người dùng trẻ, đặc biệt là những người chỉ muốn thao tác nhanh trên điện thoại.

**Cơ hội cho FlexShift:**  
FlexShift hướng đến trải nghiệm rõ ràng, dễ hiểu và nhanh gọn. Ứng dụng được thiết kế để người dùng có thể biết ngay mình cần làm gì mà không phải mất thời gian làm quen với quá nhiều màn hình hoặc chức năng không cần thiết.

#### 3.3.5. Tóm tắt khoảng trống mà FlexShift hướng đến
Tóm lại, thị trường hiện vẫn thiếu một ứng dụng quản lý ca làm đơn giản, dễ dùng và thật sự phù hợp với cửa hàng nhỏ có nhiều nhân viên làm thêm, đặc biệt là sinh viên. Nhiều sản phẩm hiện có hoặc quá phức tạp, hoặc quá rộng, hoặc chưa phù hợp với nhu cầu sử dụng thực tế của nhóm người dùng này.

**FlexShift được xây dựng để giải quyết khoảng trống đó bằng cách:**
- đơn giản hóa việc quản lý và đăng ký ca làm,
- làm rõ quy trình đổi ca, xin nghỉ và chờ duyệt,
- giúp người dùng dễ dàng nhìn thấy các ca còn trống,
- hỗ trợ tốt hơn cho lịch trình linh hoạt của sinh viên,
- và mang lại trải nghiệm sử dụng thuận tiện ngay trên điện thoại.
---

## 4) Mô hình kinh doanh - Business Model Canvas

![Business Model](https://github.com/L02-3667/FlexShift/blob/main/wiki_images/Screenshot%202026-03-04%20204952.png)
---

## 5) Tính năng MVP

### 5.1 Danh sách các tính năng MVP
Danh sách tính năng bao gồm:
* **Tài khoản & Phân quyền:** Đăng nhập và phân quyền (Quản lý / Nhân viên).
* **Dashboard cá nhân (Nhân viên):** Xem lịch ca sắp tới và trạng thái các yêu cầu.
* **Quản lý ca trống:** 
    * Quản lý: Tạo ca trống khi thiếu người.
    * Nhân viên: Xem danh sách ca trống và đăng ký nhận ca có kiểm tra trùng lịch.
* **Quy trình Đổi ca / Xin nghỉ:** Nhân viên gửi yêu cầu đổi ca hoặc xin nghỉ với luồng trạng thái rõ ràng.
* **Kiểm duyệt & Lịch làm việc của Quản lý:** Duyệt/từ chối các yêu cầu và xem tổng quan lịch ca đã xác nhận của toàn cửa hàng.

---

### 5.2 Ma trận Impact – Effort
Để xác định mức độ ưu tiên phát triển, các tính năng được đánh giá dựa trên:
* **Impact:** Mức độ giải quyết vấn đề quản lý ca làm và giao tiếp nội bộ.
* **Effort:** Độ phức tạp khi phát triển hệ thống.

| Tính năng | Impact | Effort | Mức phân bổ |
|---|---|---|---|
| Đăng nhập & Phân quyền | Cao | Thấp | MVP |
| Dashboard xem ca cá nhân & Trạng thái | Cao | Thấp | MVP |
| Tạo ca trống dành cho Quản lý | Cao | Thấp | MVP |
| Đăng ký / Nhận ca trống có kiểm tra trùng lịch | Cao | Trung bình | MVP |
| Gửi yêu cầu đổi ca / xin nghỉ | Cao | Trung bình | MVP |
| Quản lý duyệt yêu cầu & Xem lịch tổng | Cao | Trung bình | MVP |
| Chấm công bằng QR / GPS | Trung bình | Cao | Phiên bản mở rộng |
| Thống kê tháng & Báo cáo cuối ca | Trung bình | Cao | Phiên bản mở rộng |
| Chat nội bộ | Thấp | Cao | Phiên bản mở rộng |

---

### 5.3 Giải thích lý do chọn các tính năng MVP

Các tính năng được lựa chọn cho phiên bản MVP nhằm giải quyết trực tiếp hai nỗi đau lớn nhất của các cửa hàng thuê nhiều nhân viên bán thời gian: thiếu hụt nhân sự đột xuất và sự rườm rà trong việc sắp xếp lại lịch.

* **Dashboard cá nhân và quy trình yêu cầu rõ ràng:** Thay vì nhắn tin rời rạc qua Zalo/Messenger khiến quản lý dễ bỏ sót và xếp trùng lịch, hệ thống gom mọi yêu cầu (đổi ca, xin nghỉ, nhận ca) vào một luồng duy nhất. Các trạng thái phê duyệt giúp cả nhân viên và quản lý theo dõi tiến độ một cách minh bạch.
* **Xử lý ca trống nhanh chóng:** Tính năng quản lý tạo ca trống và nhân viên chủ động chọn ca kèm cơ chế tự động chặn nếu trùng lịch cá nhân/ca khác giúp cửa hàng lấp đầy vị trí trống một cách nhanh nhất khi có người xin nghỉ đột xuất.
* **Lược bỏ để tối ưu nguồn lực:** Các tính năng mang tính chất giám sát và phân tích sâu như chấm công bằng tọa độ GPS/mã QR, xuất báo cáo cuối ca hay thống kê giờ làm hàng tháng đòi hỏi thời gian phát triển dài và thiết lập phức tạp. Những tính năng này được xếp vào phạm vi mở rộng để đảm bảo đội ngũ phát triển có thể ra mắt phiên bản MVP giải quyết trọn vẹn bài toán xếp lịch cốt lõi trước.
## 6) User Flows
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