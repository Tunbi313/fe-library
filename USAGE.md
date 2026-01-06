# 📖 Hướng Dẫn Sử Dụng Hệ Thống Quản Lý Thư Viện

Hướng dẫn này sẽ giúp bạn sử dụng các tính năng của hệ thống quản lý thư viện.

## 🌐 Truy Cập Hệ Thống

1. Mở trình duyệt web (Chrome, Firefox, Edge...)
2. Truy cập: **http://localhost:4200**

## 👤 Đăng Ký và Đăng Nhập

### Đăng Ký Tài Khoản Mới

1. Click vào nút **"Đăng ký"** hoặc truy cập `/register`
2. Điền thông tin:
   - **Tên đăng nhập** (Username)
   - **Email**
   - **Mật khẩu** (Password)
   - **Xác nhận mật khẩu** (Confirm Password)
3. Click **"Đăng ký"**
4. Sau khi đăng ký thành công, bạn sẽ được chuyển đến trang đăng nhập

### Đăng Nhập

1. Truy cập trang đăng nhập: `/login`
2. Nhập **Tên đăng nhập** và **Mật khẩu**
3. Click **"Đăng nhập"**
4. Sau khi đăng nhập thành công, bạn sẽ được chuyển đến trang chủ

## 📚 Trang Chủ

Trang chủ hiển thị:
- Thông tin tổng quan về thư viện
- Các tính năng chính
- Liên kết đến các trang khác

## 📖 Quản Lý Sách

### Xem Danh Sách Sách

1. Click vào **"Sách"** trong menu hoặc truy cập `/books`
2. Xem danh sách tất cả sách trong thư viện
3. Sử dụng thanh tìm kiếm để tìm sách theo:
   - Tên sách
   - Tác giả
   - Thể loại
   - ISBN

### Mượn Sách (Người Dùng)

1. Đăng nhập vào hệ thống
2. Truy cập trang **"Sách"** (`/books`)
3. Tìm sách muốn mượn
4. Click nút **"Mượn sách"** trên thẻ sách
5. Hệ thống sẽ xử lý và thông báo kết quả

**Lưu ý:**
- Chỉ có thể mượn sách khi đã đăng nhập
- Không thể mượn sách đã hết (Available: 0)
- Mỗi người chỉ có thể mượn 1 bản của mỗi cuốn sách

## 🔐 Trang Quản Lý (Thủ Thư)

Truy cập: `/management`

Trang này dành cho **Thủ thư** để quản lý toàn bộ hệ thống.

### Quản Lý Sách

#### Xem Danh Sách Sách

1. Click tab **"Quản lý sách"**
2. Xem bảng danh sách tất cả sách với thông tin:
   - Title (Tên sách)
   - Author (Tác giả)
   - ISBN
   - Total Quantity (Tổng số lượng)
   - Available (Số lượng có sẵn)
   - Actions (Thao tác)

#### Thêm Sách Mới

1. Click nút **"Thêm sách"** (màu đỏ)
2. Điền thông tin:
   - **Title***: Tên sách
   - **Author***: Tác giả
   - **ISBN***: Mã ISBN
   - **Total Quantity***: Tổng số lượng
3. Click **"Add Book"**
4. Sách mới sẽ được thêm vào hệ thống

#### Chỉnh Sửa Sách

1. Tìm sách cần chỉnh sửa trong bảng
2. Click icon **✏️** (bút chì) ở cột Actions
3. Chỉnh sửa thông tin trong modal
4. Click **"Save Changes"**

#### Xóa Sách

1. Tìm sách cần xóa trong bảng
2. Click icon **🗑️** (thùng rác) ở cột Actions
3. Xác nhận xóa trong hộp thoại

#### Xem Báo Cáo

1. Click nút **"Báo cáo chung"** (màu đen)
2. Xem thống kê:
   - Tổng số sách
   - Số sách có sẵn
   - Số sách đã cho mượn

### Quản Lý Mượn/Trả Sách

Click tab **"Mượn/Trả sách"**

#### Mượn Sách (Thủ Thư)

1. Click tab **"Mượn sách"**
2. Chọn sách từ dropdown **"Chọn sách mượn"**
3. Chọn ngày trả sách trong **"Chọn ngày trả sách"**
   - Mặc định: 1 ngày từ hôm nay
   - Có thể chọn ngày và giờ tùy chỉnh
4. Click nút **"Mượn sách"** (màu tím)
5. Hệ thống sẽ xử lý và cập nhật số lượng sách

**Xem Danh Sách Đã Mượn:**
- Bảng "Đã mượn" hiển thị tất cả sách đang được mượn
- Thông tin hiển thị:
  - Sách
  - Thành viên (User ID)
  - Ngày mượn
  - Ngày trả
  - Trạng thái (BORROWED/OVERDUE)

#### Trả Sách

1. Click tab **"Trả sách"**
2. Chọn sách cần trả từ dropdown **"Chọn sách trả"**
3. Click nút **"Trả sách"** (màu vàng cam)
4. Hệ thống sẽ cập nhật trạng thái và số lượng sách

**Xem Danh Sách Sách Mượn:**
- Bảng "Sách mượn" hiển thị tất cả sách đang được mượn
- Có thể xem thông tin chi tiết và trạng thái

#### Báo Cáo Mượn/Trả

1. Click tab **"Báo cáo"**
2. Xem thống kê:
   - **Total Loans**: Tổng số lượt mượn
   - **Currently Out**: Số sách đang được mượn
   - **Returned**: Số sách đã trả
   - **Overdue**: Số sách quá hạn

## 🔍 Tính Năng Tìm Kiếm

### Tìm Kiếm Sách

1. Truy cập trang **"Sách"** (`/books`)
2. Nhập từ khóa vào ô tìm kiếm
3. Hệ thống sẽ tự động lọc kết quả theo:
   - Tên sách
   - Tác giả
   - ISBN

## ⚠️ Lưu Ý Quan Trọng

### Quy Tắc Mượn Sách

1. **Mỗi người chỉ có thể mượn 1 bản của mỗi cuốn sách**
   - Nếu đã mượn sách đó, không thể mượn thêm
   - Phải trả sách trước khi mượn lại

2. **Sách phải còn sẵn**
   - Chỉ có thể mượn khi Available > 0
   - Hệ thống sẽ tự động kiểm tra

3. **Ngày trả sách**
   - Mặc định: 1 ngày từ ngày mượn
   - Có thể chọn ngày trả tùy chỉnh
   - Ngày trả phải sau ngày hiện tại

### Trạng Thái Sách

- **BORROWED**: Đang được mượn (chưa quá hạn)
- **OVERDUE**: Quá hạn trả
- **RETURNED**: Đã trả

## 🎨 Giao Diện

### Màu Sắc Nút

- **Báo cáo chung**: Đen
- **Thêm sách**: Đỏ
- **Mượn sách**: Tím
- **Trả sách**: Vàng cam

### Responsive Design

- Hệ thống hỗ trợ hiển thị trên nhiều kích thước màn hình
- Tự động điều chỉnh layout trên mobile, tablet, desktop

## 🐛 Xử Lý Lỗi

### Lỗi: "Không tìm thấy sách"

- Kiểm tra sách đã được thêm vào hệ thống chưa
- Kiểm tra ID sách có đúng không
- Làm mới trang và thử lại

### Lỗi: "Sách đã hết"

- Sách không còn bản nào có sẵn
- Đợi người khác trả sách hoặc thêm số lượng mới

### Lỗi: "Bạn đang mượn cuốn sách này rồi"

- Bạn đã mượn sách này và chưa trả
- Phải trả sách trước khi mượn lại

### Lỗi: "Ngày trả sách phải sau ngày hiện tại"

- Ngày trả sách không hợp lệ
- Chọn ngày trong tương lai

## 📞 Hỗ Trợ

Nếu gặp vấn đề khi sử dụng:

1. Kiểm tra lại file `SETUP.md` để đảm bảo đã thiết lập đúng
2. Kiểm tra console trình duyệt (F12) để xem lỗi
3. Kiểm tra terminal backend để xem log lỗi
4. Đảm bảo tất cả services đang chạy:
   - User Service (port 8000)
   - Book Service (port 8001)
   - API Gateway (port 8002)
   - Frontend (port 4200)

## 🎯 Mẹo Sử Dụng

1. **Sử dụng tìm kiếm** để nhanh chóng tìm sách
2. **Kiểm tra số lượng có sẵn** trước khi mượn
3. **Xem báo cáo** để theo dõi tình trạng thư viện
4. **Sử dụng tab** để chuyển đổi giữa các chức năng nhanh chóng

## 📝 Ghi Chú

- Hệ thống tự động cập nhật số lượng sách khi mượn/trả
- Thông tin mượn sách được lưu trong lịch sử
- Có thể xem thống kê chi tiết trong phần báo cáo

