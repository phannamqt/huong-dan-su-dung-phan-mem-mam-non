# HƯỚNG DẪN SỬ DỤNG HỆ THỐNG QUẢN LÝ TRƯỜNG MẦM NON

## MỤC LỤC

1. [Đăng nhập hệ thống](#1-đăng-nhập-hệ-thống)
2. [Quản lý cơ bản](#2-quản-lý-cơ-bản)
3. [Quản lý học tập](#3-quản-lý-học-tập)
4. [Quản lý tài chính](#4-quản-lý-tài-chính)
5. [Quản lý lương](#5-quản-lý-lương)
6. [Báo cáo và thống kê](#6-báo-cáo-và-thống-kê)

---

## 1. ĐĂNG NHẬP HỆ THỐNG

### 1.1. Đăng nhập
1. Truy cập địa chỉ hệ thống
2. Nhập **Email** và **Mật khẩu**
3. Click nút **"Đăng nhập"**
4. Nếu quên mật khẩu, click **"Quên mật khẩu?"** để đặt lại

### 1.2. Quên mật khẩu
1. Click **"Quên mật khẩu?"** ở trang đăng nhập
2. Nhập email đã đăng ký
3. Kiểm tra email để nhận mã OTP (6 chữ số)
4. Nhập mã OTP để xác thực
5. Đặt mật khẩu mới (tối thiểu 8 ký tự)
6. Đăng nhập lại với mật khẩu mới

### 1.3. Đổi mật khẩu
1. Vào menu **"Đổi mật khẩu"** (nếu có)
2. Nhập mật khẩu hiện tại
3. Nhập mật khẩu mới và xác nhận
4. Click **"Cập nhật"**

---

## 2. QUẢN LÝ CƠ BẢN

### 2.1. Quản lý Niên khóa

**Mục đích:** Tạo và quản lý các niên khóa học (ví dụ: 2024-2025)

**Các bước:**
1. Vào menu **"Niên khóa"**
2. Click **"Tạo mới"** hoặc **"Thêm niên khóa"**
3. Điền thông tin:
   - **Tên niên khóa:** Ví dụ: "2024-2025"
   - **Ngày bắt đầu:** Ngày khai giảng
   - **Ngày kết thúc:** Ngày bế giảng
   - **Trạng thái:** Chọn "Đang hoạt động" nếu là niên khóa hiện tại
4. Click **"Lưu"**

**Lưu ý:**
- Chỉ nên có 1 niên khóa "Đang hoạt động" tại một thời điểm
- Niên khóa đang hoạt động sẽ được dùng mặc định khi tạo lớp, gán học sinh

---

### 2.2. Quản lý Lớp học

**Mục đích:** Tạo và quản lý các lớp học trong trường

**Các bước tạo lớp:**
1. Vào menu **"Lớp học"**
2. Click **"Tạo mới"** hoặc **"Thêm lớp"**
3. Điền thông tin:
   - **Mã lớp:** Ví dụ: "BE1", "NHO1", "LON1"
   - **Tên lớp:** Ví dụ: "Bé 1", "Nhỡ 1", "Lớn 1"
   - **Niên khóa:** Chọn niên khóa đang hoạt động
   - **Khối lớp:** Chọn BE (Bé), NHO (Nhỡ), hoặc LON (Lớn)
   - **Sĩ số tối đa:** Số học sinh tối đa của lớp
4. Click **"Lưu"**

**Gán giáo viên cho lớp:**
1. Vào danh sách lớp, click **"Giáo viên"** ở lớp cần gán
2. Chọn giáo viên từ danh sách
3. Click **"Lưu"**

**Lưu ý:**
- Mỗi lớp thuộc về 1 niên khóa
- Có thể gán nhiều giáo viên cho 1 lớp

---

### 2.3. Quản lý Giáo viên

**Mục đích:** Quản lý thông tin giáo viên/nhân viên

**Các bước thêm giáo viên:**
1. Vào menu **"Giáo viên"**
2. Click **"Tạo mới"** hoặc **"Thêm giáo viên"**
3. Điền thông tin:
   - **Họ tên:** Tên đầy đủ
   - **Email:** Email để đăng nhập
   - **Mật khẩu:** Mật khẩu mặc định (giáo viên có thể đổi sau)
   - **Chức vụ:** Chọn chức vụ (Giáo viên, Hiệu trưởng, Kế toán...)
   - **Lương cơ bản:** Lương cơ bản hàng tháng
   - **Phụ cấp đi sớm:** 
     - Checkbox "Có được hưởng phụ cấp đi sớm"
     - Nhập mức phụ cấp/ngày (ví dụ: 50,000đ/ngày)
   - **Thông tin ngân hàng:** Số tài khoản, tên ngân hàng (để chi lương)
4. Click **"Lưu"**

**Lưu ý:**
- Email phải duy nhất trong hệ thống
- Hệ thống sẽ tự động tạo tài khoản đăng nhập cho giáo viên

---

### 2.4. Quản lý Học sinh

**Mục đích:** Quản lý thông tin học sinh

**Các bước thêm học sinh:**
1. Vào menu **"Học sinh"**
2. Click **"Tạo mới"** hoặc **"Thêm học sinh"**
3. Điền thông tin:
   - **Mã học sinh:** Mã định danh (ví dụ: HS001)
   - **Họ tên:** Tên đầy đủ
   - **Ngày sinh:** Ngày/tháng/năm sinh
   - **Giới tính:** Nam hoặc Nữ
   - **Ngày nhập học:** Ngày bắt đầu đi học
   - **Lớp:** Chọn lớp (tùy chọn, có thể gán sau)
   - **Niên khóa:** Chọn niên khóa (tùy chọn)
4. Click **"Lưu"**

**Import học sinh từ Excel:**
1. Vào menu **"Học sinh"** → Click **"📥 Import Excel"**
2. Chuẩn bị file Excel với các cột:
   - `ma_hoc_sinh` - Mã học sinh (bắt buộc)
   - `ho_ten` - Họ tên (bắt buộc)
   - `ngay_sinh` - Ngày sinh (dd/mm/yyyy hoặc yyyy-mm-dd)
   - `ngay_nhap_hoc` - Ngày nhập học
   - `gioi_tinh` - Giới tính (Nam/Nữ)
   - `ma_lop` - Mã lớp (sẽ tự động gán nếu tìm thấy)
   - `hoc_sinh_moi` - Học sinh mới (1/Yes/Có/True)
   - `khoi_lop` - Khối lớp (BE/NHO/LON)
3. Click **"Chọn file"** và chọn file Excel (.xlsx, .xls)
4. Click **"Import Excel"**
5. Kiểm tra kết quả: Số học sinh import thành công, số dòng bị bỏ qua

**Gán phụ huynh cho học sinh:**
1. Vào danh sách học sinh, click **"Phụ huynh"** ở học sinh cần gán
2. Chọn phụ huynh từ danh sách hoặc tạo mới
3. Click **"Lưu"**

---

### 2.5. Quản lý Phụ huynh

**Mục đích:** Quản lý thông tin phụ huynh

**Các bước thêm phụ huynh:**
1. Vào menu **"Phụ huynh"**
2. Click **"Tạo mới"** hoặc **"Thêm phụ huynh"**
3. Điền thông tin:
   - **Họ tên:** Tên đầy đủ
   - **Số điện thoại:** Số điện thoại liên hệ
   - **Email:** Email (nếu có)
   - **Địa chỉ:** Địa chỉ liên hệ
   - **Quan hệ:** Cha, Mẹ, Người giám hộ...
4. Click **"Lưu"**

**Lưu ý:**
- Một phụ huynh có thể có nhiều con
- Một học sinh có thể có nhiều phụ huynh

---

## 3. QUẢN LÝ HỌC TẬP

### 3.1. Gán học sinh vào lớp (Enrollment)

**Mục đích:** Ghi nhận học sinh học ở lớp nào, niên khóa nào

**Các bước:**
1. Vào menu **"Học sinh"**
2. Tìm học sinh cần gán lớp
3. Click **"Sửa"** hoặc vào chi tiết học sinh
4. Chọn **Lớp** và **Niên khóa**
5. Click **"Lưu"**

**Lưu ý:**
- Học sinh phải được gán vào lớp trước khi có thể điểm danh, chấm ăn, tính phí
- Có thể gán học sinh vào lớp khi tạo học sinh mới

---

### 3.2. Điểm danh hàng ngày

**Mục đích:** Ghi nhận học sinh có đi học hay vắng mặt

**Các bước điểm danh:**
1. Vào menu **"Điểm danh"**
2. Chọn **Lớp** và **Ngày** cần điểm danh
3. Đánh dấu học sinh:
   - ✅ **Có mặt:** Click checkbox hoặc đánh dấu
   - ❌ **Vắng mặt:** Bỏ checkbox, chọn lý do (Ốm, Có phép, Không phép)
4. Click **"Lưu điểm danh"**

**Báo cáo điểm danh:**
1. Vào menu **"Điểm danh"** → **"📊 Báo cáo tháng"**
2. Chọn **Tháng**, **Năm**, và **Lớp** (tùy chọn)
3. Xem báo cáo:
   - Số ngày đi học
   - Số ngày vắng mặt
   - Tỷ lệ đi học

**Lưu ý:**
- Điểm danh theo từng lớp
- Có thể điểm danh lại nếu nhầm
- Dữ liệu điểm danh dùng để tính phí tháng (nếu có quy định)

---

### 3.3. Chấm ăn hàng ngày

**Mục đích:** Ghi nhận học sinh ăn bao nhiêu suất ăn trong ngày

**Các bước chấm ăn:**
1. Vào menu **"Chấm ăn"**
2. Chọn **Lớp** và **Ngày** cần chấm
3. Chọn **Loại suất ăn:** Sáng, Trưa, Chiều
4. Đánh dấu học sinh đã ăn:
   - Click checkbox cho học sinh đã ăn
   - Bỏ checkbox cho học sinh không ăn
5. Click **"Lưu chấm ăn"**

**Thống kê suất ăn:**
1. Vào menu **"Chấm ăn"** → **"📊 Thống kê suất ăn"**
2. Chọn **Ngày** và **Lớp** (tùy chọn)
3. Xem thống kê:
   - Tổng số suất ăn theo loại (Sáng/Trưa/Chiều)
   - Tổng số suất ăn theo lớp
   - Có thể in báo cáo

**Báo cáo tháng:**
1. Vào menu **"Chấm ăn"** → **"📈 Báo cáo tháng"**
2. Chọn **Tháng**, **Năm**, và **Lớp** (tùy chọn)
3. Xem báo cáo tổng hợp suất ăn trong tháng

**Lưu ý:**
- Dữ liệu chấm ăn dùng để tính phí ăn trong phí tháng
- Có thể chấm nhiều loại suất ăn trong 1 ngày

---

## 4. QUẢN LÝ TÀI CHÍNH

### 4.1. Cấu hình Danh mục phí

**Mục đích:** Định nghĩa các loại phí (học phí, phí ăn, phí xe đưa đón...)

**Các bước:**
1. Vào menu **"Danh mục phí"**
2. Click **"Tạo mới"**
3. Điền thông tin:
   - **Mã phí:** Ví dụ: "HP" (Học phí), "AN" (Phí ăn)
   - **Tên phí:** Tên đầy đủ
   - **Loại phí:** 
     - FIXED: Phí cố định (ví dụ: học phí)
     - PER_DAY: Phí tính theo ngày (ví dụ: phí ăn)
     - PER_ATTENDANCE: Phí tính theo số ngày đi học
   - **Mức phí mặc định:** Số tiền mặc định
   - **Áp dụng cho:** Chọn khối lớp (BE/NHO/LON) hoặc Tất cả
4. Click **"Lưu"**

**Lưu ý:**
- Danh mục phí cần được tạo trước khi sinh phí tháng
- Có thể chỉnh sửa mức phí cho từng học sinh khi sinh phí

---

### 4.2. Sinh Phí tháng

**Mục đích:** Tạo phí tháng cho tất cả học sinh

**Các bước:**
1. Vào menu **"Phí tháng"**
2. Chọn **Tháng** và **Năm** cần sinh phí
3. Click **"⚡ Tạo phí tháng"**
4. Hệ thống sẽ tự động:
   - Tạo phí cho tất cả học sinh đang học
   - Tính phí theo danh mục phí đã cấu hình
   - Tính phí ăn dựa trên số suất ăn đã chấm (nếu có)
   - Tính phí theo số ngày đi học (nếu có quy định)
5. Kiểm tra kết quả: Số học sinh đã tạo phí

**Xem danh sách phí:**
- Sau khi sinh phí, xem danh sách phí theo tháng
- Có thể lọc theo lớp
- Xem chi tiết từng khoản phí của học sinh

**Lưu ý:**
- Nên sinh phí vào đầu tháng
- Có thể sinh lại phí nếu cần điều chỉnh
- Phí đã thu tiền không nên xóa hoặc sửa

---

### 4.3. Thu tiền (Thanh toán)

**Mục đích:** Ghi nhận học sinh đã đóng tiền

**Các bước thu tiền:**
1. Vào menu **"Thu tiền"** hoặc **"Phiếu thu"**
2. Chọn **Tháng**, **Năm**, và **Lớp** (tùy chọn) để tìm học sinh
3. Tìm học sinh cần thu tiền, click **"Thu tiền"**
4. Xem chi tiết phí:
   - Tổng phải thu
   - Các khoản phí (học phí, phí ăn, dịch vụ...)
5. Nhập số tiền thu:
   - Có thể thu một phần hoặc đủ
   - Nếu thu đủ, click **"Thu đủ"**
   - Nếu thu một phần, nhập số tiền và click **"Thu tiền"**
6. Hệ thống tự động tạo phiếu thu
7. Click **"In phiếu thu"** để in cho phụ huynh

**In phiếu thu:**
1. Sau khi thu tiền, click **"In phiếu thu"**
2. Phiếu thu sẽ mở trong tab mới
3. Click **"🖨️ In phiếu thu"** hoặc dùng Ctrl+P để in

**Lưu ý:**
- Có thể thu nhiều lần cho 1 phí tháng (thu từng phần)
- Hệ thống tự động tính số tiền còn lại
- Phiếu thu có số phiếu tự động

---

### 4.4. Quản lý Dịch vụ

**Mục đích:** Quản lý các dịch vụ tự nguyện (xe đưa đón, học thêm...)

**Tạo dịch vụ:**
1. Vào menu **"Dịch vụ"**
2. Click **"Tạo mới"**
3. Điền thông tin:
   - **Mã dịch vụ:** Ví dụ: "XE" (Xe đưa đón)
   - **Tên dịch vụ:** Tên đầy đủ
   - **Giá mặc định:** Giá dịch vụ/tháng
   - **Trạng thái:** Đang hoạt động hoặc Tạm dừng
4. Click **"Lưu"**

**Đăng ký dịch vụ cho học sinh:**
1. Vào menu **"Học sinh"** → Tìm học sinh
2. Click **"Dịch vụ"** ở học sinh cần đăng ký
3. Click **"➕ Đăng ký dịch vụ mới"**
4. Chọn:
   - **Dịch vụ:** Chọn dịch vụ
   - **Tháng bắt đầu:** Tháng bắt đầu áp dụng
   - **Năm bắt đầu:** Năm bắt đầu
   - **Số lượng:** Số lượng (nếu có)
   - **Đơn giá tùy chỉnh:** Có thể nhập giá khác giá mặc định
5. Click **"✅ Đăng ký dịch vụ"**

**Hủy dịch vụ:**
1. Vào danh sách dịch vụ đã đăng ký của học sinh
2. Tìm dịch vụ cần hủy (chỉ hủy được dịch vụ đang áp dụng)
3. Click **"❌ Hủy"**
4. Xác nhận hủy

**Lưu ý:**
- Dịch vụ đã đăng ký sẽ tự động tính vào phí tháng
- Có thể hủy dịch vụ bất cứ lúc nào
- Dịch vụ đã hủy không còn tính phí

---

### 4.5. Quản lý Chi phí

**Mục đích:** Quản lý các khoản chi của trường

**Tạo danh mục chi phí:**
1. Vào menu **"Chi phí"** → **"Danh mục chi phí"**
2. Click **"Tạo mới"**
3. Điền thông tin:
   - **Mã danh mục:** Ví dụ: "LUONG" (Lương), "DIEN" (Điện nước)
   - **Tên danh mục:** Tên đầy đủ
4. Click **"Lưu"**

**Tạo phiếu chi:**
1. Vào menu **"Chi phí"** → **"Phiếu chi"**
2. Click **"Tạo mới"** hoặc **"Thêm phiếu chi"**
3. Điền thông tin:
   - **Danh mục:** Chọn danh mục chi phí
   - **Ngày:** Ngày phát sinh chi phí
   - **Số tiền:** Số tiền chi
   - **Người nhận:** Người/đơn vị nhận tiền
   - **Lý do:** Mô tả lý do chi
   - **Ghi chú:** Ghi chú thêm
4. Click **"Lưu"**

**Duyệt và thanh toán phiếu chi:**
1. Vào danh sách phiếu chi
2. Tìm phiếu chi cần duyệt
3. Click **"Duyệt"** để duyệt phiếu chi
4. Sau khi duyệt, click **"Đã chi"** để đánh dấu đã thanh toán
5. Có thể lọc theo tháng, năm, trạng thái

**Lưu ý:**
- Phiếu chi cần được duyệt trước khi đánh dấu đã chi
- Có thể xóa phiếu chi chưa duyệt
- Phiếu chi đã chi không thể xóa

---

### 4.6. Quyết toán tháng

**Mục đích:** Quyết toán doanh thu và chi phí hàng tháng, phân bổ doanh thu cho giáo viên

**Tạo quyết toán:**
1. Vào menu **"Quyết toán"**
2. Click **"Tạo mới"**
3. Chọn **Tháng** và **Năm** cần quyết toán
4. Click **"Tạo quyết toán"**
5. Hệ thống tự động:
   - Tính tổng doanh thu (từ phí tháng đã thu)
   - Tính tổng chi phí (từ phiếu chi)
   - Tính lợi nhuận

**Quyết toán theo lớp:**
1. Vào menu **"Quyết toán"** → **"Quyết toán lớp"**
2. Chọn **Tháng**, **Năm**, và **Lớp**
3. Click **"Quyết toán"**
4. Xem kết quả:
   - Doanh thu của lớp
   - Chi phí của lớp
   - Lợi nhuận

**Phân bổ doanh thu:**
1. Vào chi tiết quyết toán
2. Click **"Phân bổ doanh thu"**
3. Hệ thống tự động phân bổ theo cấu hình:
   - Phần trăm cho giáo viên
   - Phần trăm cho trường
4. Xem danh sách phân bổ cho từng giáo viên

**Hoàn tất quyết toán:**
1. Sau khi kiểm tra và phân bổ xong
2. Click **"Hoàn tất quyết toán"**
3. Quyết toán sẽ được khóa, không thể sửa

**Lưu ý:**
- Quyết toán đã hoàn tất không thể sửa
- Phân bổ doanh thu sẽ tự động tính vào thù lao giảng dạy của giáo viên

---

## 5. QUẢN LÝ LƯƠNG

### 5.1. Cấu hình Phụ cấp

**Mục đích:** Định nghĩa các loại phụ cấp (trực, làm thêm giờ...)

**Các bước:**
1. Vào menu **"Bảng lương"** → **"⚙️ Phụ cấp"**
2. Click **"Tạo mới"**
3. Điền thông tin:
   - **Mã phụ cấp:** Ví dụ: "TRUC" (Trực)
   - **Tên phụ cấp:** Tên đầy đủ
   - **Loại tính:** 
     - FIXED: Phụ cấp cố định
     - PER_DAY: Phụ cấp/ngày
     - PER_HOUR: Phụ cấp/giờ
   - **Mức phụ cấp mặc định:** Số tiền mặc định
   - **Trạng thái:** Đang hoạt động hoặc Tạm dừng
4. Click **"Lưu"**

---

### 5.2. Tạo Bảng lương

**Mục đích:** Tạo bảng lương hàng tháng cho tất cả nhân viên

**Các bước:**
1. Vào menu **"Bảng lương"**
2. Chọn **Tháng** và **Năm** cần tạo lương
3. Click **"⚡ Tạo bảng lương"**
4. Hệ thống tự động:
   - Lấy danh sách tất cả giáo viên/nhân viên đang làm việc
   - Tính lương cơ bản
   - Tính phụ cấp đi sớm (tự động đếm số ngày đi sớm)
   - Tính thù lao giảng dạy (từ quyết toán tháng)
   - Tính thưởng chức vụ (từ quyết toán tháng)
   - Tính tổng lương gộp và thực lĩnh
5. Kiểm tra kết quả: Số nhân viên đã tạo lương

**Lưu ý:**
- Nên tạo bảng lương vào cuối tháng
- Có thể tạo lại nếu cần điều chỉnh

---

### 5.3. Chỉnh sửa Lương

**Mục đích:** Điều chỉnh lương cho từng nhân viên

**Các bước:**
1. Vào menu **"Bảng lương"**
2. Tìm nhân viên cần chỉnh sửa
3. Click **"Xem"** → Click **"✏️ Chỉnh sửa"**
4. Điều chỉnh các khoản:
   - **Lương cơ bản:** Có thể sửa
   - **Số ngày đi sớm:** Nhập số ngày (phụ cấp sẽ tự động tính)
   - **Phụ cấp đi sớm:** Tự động tính = Số ngày × Mức phụ cấp/ngày
   - **Phụ cấp khác:** Nhập thủ công
   - **Khấu trừ:** Nhập nếu có
5. Click **"💾 Cập nhật"**

**Lưu ý:**
- Phụ cấp đi sớm tự động tính khi nhập số ngày
- Không thể sửa lương đã chi trả
- Thù lao giảng dạy và thưởng chức vụ tự động từ quyết toán, không sửa được

---

### 5.4. Duyệt và Chi lương

**Các bước:**
1. Vào menu **"Bảng lương"**
2. Tìm nhân viên cần duyệt
3. Click **"Xem"** → Click **"✅ Duyệt lương"**
4. Sau khi duyệt, click **"📄 Tạo phiếu chi"**
5. Hệ thống tự động tạo phiếu chi lương
6. Khi đã chi tiền, click **"💵 Đánh dấu đã chi"**
7. Nhập số tham chiếu (nếu có) và click **"Xác nhận"**

**Xem phiếu chi lương:**
1. Vào menu **"Bảng lương"** → **"📄 Phiếu chi"**
2. Xem danh sách tất cả phiếu chi lương
3. Có thể lọc theo tháng, năm, trạng thái

**Lưu ý:**
- Lương cần được duyệt trước khi tạo phiếu chi
- Phiếu chi cần được đánh dấu đã chi sau khi thanh toán

---

### 5.5. In Bảng lương

**Mục đích:** In bảng lương để lưu trữ hoặc giao cho nhân viên

**Các bước:**
1. Vào menu **"Bảng lương"**
2. Tìm nhân viên cần in
3. Click **"Xem"** → Click **"🖨️ In bảng lương"**
4. Hoặc click **"🖨️ In"** trực tiếp từ danh sách
5. Trang in sẽ mở trong tab mới
6. Click **"🖨️ In bảng lương"** hoặc dùng Ctrl+P để in

**Nội dung bảng lương in:**
- Thông tin nhân viên
- Kỳ lương
- Chi tiết các khoản thu nhập
- Khấu trừ
- Thực lĩnh (bằng số và bằng chữ)
- Chữ ký: Người nhận, Kế toán, Hiệu trưởng

---

## 6. BÁO CÁO VÀ THỐNG KÊ

### 6.1. Dashboard (Tổng quan)

**Mục đích:** Xem tổng quan tình hình tài chính

**Nội dung:**
- **Tổng phải thu:** Tổng số tiền phải thu từ học sinh
- **Đã thu:** Tổng số tiền đã thu được
- **Còn phải thu:** Số tiền còn nợ
- **Tỷ lệ thu:** Phần trăm đã thu so với phải thu
- **Thống kê theo lớp:** Xem chi tiết từng lớp

**Cách xem:**
1. Vào **"Dashboard"** (trang chủ)
2. Chọn **Tháng** và **Năm** cần xem
3. Click **"🔍 Xem"**

---

### 6.2. Báo cáo Điểm danh

**Các bước:**
1. Vào menu **"Điểm danh"** → **"📊 Báo cáo tháng"**
2. Chọn **Tháng**, **Năm**, và **Lớp** (tùy chọn)
3. Xem báo cáo:
   - Số ngày đi học của từng học sinh
   - Số ngày vắng mặt
   - Tỷ lệ đi học
   - Tổng hợp theo lớp

---

### 6.3. Báo cáo Chấm ăn

**Các bước:**
1. Vào menu **"Chấm ăn"** → **"📊 Thống kê suất ăn"**
2. Chọn **Ngày** và **Lớp** (tùy chọn)
3. Xem thống kê:
   - Tổng số suất ăn theo loại (Sáng/Trưa/Chiều)
   - Tổng số suất ăn theo lớp
   - Có thể in báo cáo

**Báo cáo tháng:**
1. Vào menu **"Chấm ăn"** → **"📈 Báo cáo tháng"**
2. Chọn **Tháng**, **Năm**, và **Lớp** (tùy chọn)
3. Xem báo cáo tổng hợp suất ăn trong tháng

---

## 7. CÁC TÍNH NĂNG KHÁC

### 7.1. Lên lớp tự động

**Mục đích:** Chuyển học sinh từ niên khóa này sang niên khóa tiếp theo

**Các bước:**
1. Vào menu **"Lên lớp"** hoặc **"Lên lớp tự động"**
2. Chọn **Niên khóa nguồn** và **Niên khóa đích**
3. Cấu hình lên lớp (nếu chưa có):
   - Vào **"Cấu hình lên lớp"**
   - Thiết lập quy tắc: Lớp nào chuyển thành lớp nào
4. Click **"Chạy lên lớp"**
5. Hệ thống tự động:
   - Chuyển học sinh sang lớp mới
   - Tạo enrollment mới
   - Tính công nợ mang sang (nếu có)

**Lưu ý:**
- Nên chạy lên lớp vào cuối năm học
- Kiểm tra kỹ trước khi chạy
- Có thể tạo lớp mới trước khi lên lớp

---

### 7.2. Cấu hình Phân bổ Doanh thu

**Mục đích:** Thiết lập quy tắc phân bổ doanh thu cho giáo viên

**Các bước:**
1. Vào menu **"Cấu hình"** → **"Phân bổ doanh thu"**
2. Click **"Tạo mới"**
3. Điền thông tin:
   - **Tên cấu hình:** Ví dụ: "Phân bổ 2024"
   - **Phần trăm cho giáo viên:** Ví dụ: 60%
   - **Phần trăm cho trường:** Ví dụ: 40%
   - **Áp dụng từ:** Ngày bắt đầu áp dụng
4. Click **"Lưu"**

**Lưu ý:**
- Cấu hình này dùng khi quyết toán tháng
- Có thể có nhiều cấu hình cho các thời kỳ khác nhau

---

### 7.3. Quy tắc Ngưỡng

**Mục đích:** Thiết lập quy tắc tính phí theo ngưỡng (ví dụ: giảm phí nếu đi học đủ ngày)

**Các bước:**
1. Vào menu **"Cấu hình"** → **"Quy tắc ngưỡng"**
2. Click **"Tạo mới"**
3. Điền thông tin:
   - **Tên quy tắc:** Ví dụ: "Giảm phí đi học đủ"
   - **Loại:** Chọn loại quy tắc
   - **Ngưỡng:** Số ngày/điều kiện
   - **Mức giảm:** Số tiền hoặc phần trăm giảm
4. Click **"Lưu"**

---

## 8. LƯU Ý QUAN TRỌNG

### 8.1. Thứ tự thực hiện

**Khi bắt đầu sử dụng hệ thống:**
1. Tạo niên khóa
2. Tạo lớp học
3. Thêm giáo viên
4. Thêm học sinh
5. Gán học sinh vào lớp
6. Cấu hình danh mục phí
7. Bắt đầu điểm danh, chấm ăn hàng ngày

**Hàng tháng:**
1. Điểm danh, chấm ăn hàng ngày
2. Cuối tháng: Sinh phí tháng
3. Thu tiền từ phụ huynh
4. Tạo quyết toán tháng
5. Phân bổ doanh thu
6. Tạo bảng lương
7. Duyệt và chi lương

**Cuối năm:**
1. Quyết toán năm
2. Lên lớp tự động
3. Tạo niên khóa mới

---

### 8.2. Quyền hạn

- **Admin:** Toàn quyền, có thể truy cập tất cả chức năng
- **Kế toán:** Quản lý tài chính, lương, báo cáo
- **Giáo viên:** Điểm danh, chấm ăn, xem thông tin lớp

---

### 8.3. Lưu trữ dữ liệu

- Dữ liệu được lưu tự động
- Nên sao lưu định kỳ
- Có thể export dữ liệu ra Excel (một số chức năng)

---

### 8.4. Hỗ trợ

Nếu gặp vấn đề:
1. Kiểm tra lại các bước đã thực hiện
2. Xem lại hướng dẫn này
3. Liên hệ quản trị viên hệ thống

---

**Chúc bạn sử dụng hệ thống hiệu quả!**
