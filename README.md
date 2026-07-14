# Hệ thống Quản lý và Giao nhiệm vụ Nội bộ (AppSheet)

## 📌 Tổng quan dự án
Ứng dụng được xây dựng trên nền tảng **Low-code AppSheet** kết hợp với hệ quản trị cơ sở dữ liệu **Google Sheets**. Hệ thống được thiết kế nhằm mục đích tối ưu hóa quy trình phân công tác vụ, theo dõi tiến độ thời gian thực (realtime) giữa các đội nhóm và tự động hóa luồng thông báo nội bộ khi có thay đổi dữ liệu.

---

## 🛠️ Công nghệ & Nền tảng áp dụng
* **Platform:** AppSheet (No-code/Low-code platform)
* **Database:** Google Sheets (Cấu trúc bảng dữ liệu quan hệ)
* **Logic Expressions:** AppSheet Formulas & Functions (Hàm điều kiện, bộ lọc dữ liệu, định dạng biểu mẫu)
* **Data Flow Control:** Slicers (Bộ lọc dữ liệu chuyên sâu theo phân vùng hiển thị)
* **System Automation:** AppSheet Automation (Trigger tự động hóa tác vụ, gửi thông báo realtime)

---

## 💡 Các tính năng cốt lõi & Cơ chế vận hành

### 1. Phân vùng dữ liệu thông minh (Slicers)
* Hệ thống sử dụng Slicers để lọc và phân phối dữ liệu hiển thị linh hoạt theo từng phòng ban/đội nhóm cụ thể (ví dụ: bộ lọc dành riêng cho `BCH` hoặc `TO_1`).
* Tối ưu hóa hiệu suất tải trang bằng cách giới hạn luồng dữ liệu hiển thị theo đúng phạm vi cần xử lý của từng nhóm đối tượng.

### 2. Dashboard Thống kê & Theo dõi Tiến độ trực quan
* Tích hợp cấu trúc đồ thị dạng hình tròn (Pie Chart) để biểu diễn trực quan và realtime tỷ lệ trạng thái công việc (*Chưa thực hiện, Đang thực hiện, Đã hoàn thành*).
* Thiết kế giao diện tối ưu hóa UI/UX đồng bộ trên cả nền tảng Mobile và Web Browser, giúp việc theo dõi tổng quan tiến độ trở nên nhanh chóng.

### 3. Tự động hóa Luồng công việc (Automation)
* Thiết lập các tiến trình tự động (Automation Bot) hoạt động dựa trên các sự kiện thay đổi dữ liệu (Data Change Triggers).
* Hệ thống tự động ghi nhận thời gian thực thi (Audit Log) và kích hoạt cơ chế thông báo ngay khi xuất hiện nhiệm vụ mới hoặc có sự cập nhật về mặt trạng thái công việc.

---

## 📸 Hình ảnh giao diện dự án

| Màn hình Dashboard Tổng quan | Màn hình Biểu mẫu (Form) Giao việc |
| --- | --- |
| <img width="826" height="1526" alt="image" src="https://github.com/user-attachments/assets/7303fefb-c21d-4ae9-9c1f-27da9f4e0da8" />| <img width="828" height="1516" alt="image" src="https://github.com/user-attachments/assets/7ef63f3c-f7b8-4ff1-9eeb-ac2c76b3b4d9" />

<details>
  <summary> Bấm vào đây để xem thêm tất cả các màn hình chức năng của hệ thống</summary>
  <br>

  ### 1. Phân hệ Theo dõi Tiến độ
  | Theo Dõi Tiến Độ |
  | --- |
  | <img width="302" height="531" alt="image" src="https://github.com/user-attachments/assets/23c6e63f-b262-4df2-99b1-78542c9168ec" />
 

  ### 2. Phân hệ Quản lý & Tra cứu Nhiệm vụ
  | Nhiệm Vụ | Tra Cứu Nhiệm Vụ |
  | --- | --- |
  | <img width="298" height="532" alt="image" src="https://github.com/user-attachments/assets/49aa5ea8-976c-468c-bab0-7ba895b41eb6" />| <img width="297" height="537" alt="image" src="https://github.com/user-attachments/assets/88a1eafc-d3fc-4da9-9b16-f23cf5a48be3" />
 

  ### 4. Hồ sơ Nhân sự
  | Hồ Sơ |
  | --- |
  | <img width="298" height="532" alt="image" src="https://github.com/user-attachments/assets/f4694145-ff93-48d9-9847-128402865ea0" /> 

</details>


## 📂 Kiến trúc Cơ sở Dữ liệu (Relational Schema)
Hệ thống dữ liệu được chuẩn hóa quan hệ (1-n, 1-1) thông qua cơ chế kết nối `Ref` của AppSheet gồm các bảng lõi chính:
* **`USER` / `TEAMS` / `DEPARTMENT`**: Lưu trữ danh mục nhân sự, đội nhóm và lĩnh vực phụ trách phụ thuộc.
* **`TASKS` / `REPORTS` / `STATISTICS`**: Quản lý chi tiết đầu việc, tệp đính kèm và dữ liệu tổng hợp hiệu suất.
* **`DOCUMENTS` / `DOCUMENT_COMMENTS`**: Luồng quản lý văn bản hành chính và ý kiến chỉ đạo.
* **`SCHEDULES` / `EMERGENCY_ORDERS`**: Điều hành lịch công tác phối hợp và lệnh khẩn cấp.
* **`LEAVE_REQUESTS` / `EQUIPMENT_REQUESTS`**: Tiếp nhận đề xuất nghỉ phép và sửa chữa/cấp phát tài sản nội bộ.
* **`NOTIFICATIONS` / `AUDIT_LOG`**: Module tự động hóa cảnh báo và lưu vết bảo mật hệ thống.
