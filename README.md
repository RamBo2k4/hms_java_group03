# Hệ thống Quản lý Khách sạn MiLoNg

Ứng dụng Java Swing để quản lý hoạt động khách sạn: tài khoản nhân viên, phòng, đặt phòng, dịch vụ, khuyến mãi, hóa đơn, ca làm việc và thống kê.

## Công nghệ

- Java 8+ và Java Swing
- Microsoft SQL Server
- JDBC SQL Server Driver
- Eclipse IDE
- Thư viện trong thư mục `lib`:
  - `sqljdbc42.jar`
  - `jcalendar-1.4.jar`
  - `openpdf-2.0.3.jar`
  - `pdfbox-app-3.0.5.jar`
  - `xchart-3.8.8.jar`
  - `javax.mail.jar`
  - `activation-1.1.1.jar`

## Cấu trúc thư mục

```text
data/           Script tạo cơ sở dữ liệu và dữ liệu mẫu
img/            Hình ảnh, biểu tượng và tài nguyên giao diện
lib/            Thư viện Java bên thứ ba
src/
  connectDB/    Kết nối cơ sở dữ liệu
  dao/          Truy cập và xử lý dữ liệu
  entity/       Các lớp đối tượng nghiệp vụ
  gui/          Cửa sổ và màn hình chính
  overlayUI/    Dialog, form và các chức năng chi tiết
```

## Chức năng chính

- Đăng nhập tài khoản, kiểm tra trạng thái nhân viên và khôi phục tài khoản.
- Quản lý nhân viên, khách hàng, phòng và loại phòng.
- Tạo, xem, sửa và hủy phiếu đặt phòng.
- Nhận phòng, gia hạn phòng, đổi phòng và đăng ký dịch vụ.
- Quản lý combo dịch vụ và khuyến mãi.
- Thanh toán, lập hóa đơn, hoàn tiền và in hóa đơn.
- Mở ca và kết ca, theo dõi tiền quỹ và lịch sử ca làm việc.
- Thống kê doanh thu, tình trạng phòng và dữ liệu vận hành.

## Cấu trúc code

### `entity`

Chứa các đối tượng nghiệp vụ như `NhanVien`, `KhachHang`, `Phong`, `PhieuDatPhong`, `HoaDon`, `CaLam` và các đối tượng chi tiết liên quan.

Các lớp entity thường bao gồm các thuộc tính, getter, setter và kiểm tra dữ liệu cơ bản.

### `dao`

Chứa các lớp DAO chịu trách nhiệm truy vấn SQL Server và chuyển đổi dữ liệu giữa `ResultSet` và entity.

Ví dụ:

- `DAO_NhanVien`: truy xuất và cập nhật nhân viên.
- `DAO_Phong`: truy xuất trạng thái, thống kê và cập nhật phòng.
- `DAO_PhieuDatPhong`: quản lý phiếu đặt phòng.
- `DAO_HoaDon`: quản lý hóa đơn và thanh toán.
- `DAO_CaLam`: mở ca, kết ca và truy vấn lịch sử ca làm.

### `gui`

Chứa giao diện chính của ứng dụng:

- `LoadDataScreen`: màn hình tải khởi động.
- `DangNhap`: đăng nhập nhân viên.
- `TrangChu`: khung giao diện chính.
- `MoCa_KetCa`: màn hình quản lý ca làm việc.
- Các màn hình `QuanLy...` cho từng nghiệp vụ.

### `overlayUI`

Chứa các dialog và form thực hiện thao tác chi tiết:

- Đặt phòng, đổi phòng và gia hạn phòng.
- Đăng ký dịch vụ và combo.
- Tạo hoặc sửa nhân viên, khách hàng, phòng và khuyến mãi.
- Thanh toán, hoàn tiền, kết ca và in hóa đơn.

## Cơ sở dữ liệu

Mở SQL Server Management Studio hoặc công cụ tương thích, sau đó chạy các script theo thứ tự:

```text
1. data/createtable.sql
2. data/themData.sql
3. data/lenhfixdata.sql
```

Script mặc định tạo database `QuanLyKhachSanMiLoNg`.

## Cấu hình kết nối

Thông tin kết nối được khai báo trong `src/connectDB/ConnectDB.java`:

```text
Server: localhost:1433
Database: QuanLyKhachSanMiLoNg
User: sa
Password: sapassword
```

SQL Server cần bật TCP/IP và SQL Server Authentication. Khi triển khai thực tế, không nên lưu mật khẩu cố định trong source code; nên chuyển sang biến môi trường hoặc file cấu hình không được commit.

## Chạy ứng dụng bằng Eclipse

1. Mở Eclipse.
2. Chọn `File > Import > Existing Projects into Workspace`.
3. Chọn thư mục `hms_java_group03`.
4. Kiểm tra Java Build Path đã tham chiếu đầy đủ các file trong `lib/`.
5. Tạo và nạp dữ liệu SQL Server.
6. Chạy `src/gui/LoadDataScreen.java` hoặc `src/gui/DangNhap.java`.

Điểm khởi động mặc định của ứng dụng là `LoadDataScreen.main()`.

## Demo, video và báo cáo

Tất cả tài liệu demo, video hướng dẫn, mã nguồn đóng gói và quyển báo cáo được lưu tại Google Drive:

- [Xem toàn bộ tài liệu demo và bàn giao](https://drive.google.com/drive/folders/1Jin7CcNtO01zTOE8lstaWERPl-epxtkI?usp=sharing)

Thư mục Google Drive có thể chứa:

- Video quay màn hình demo hệ thống.
- Bản đóng gói hoặc mã nguồn đã kiểm tra.
- Quyển báo cáo và file PDF.
- Hình ảnh demo các chức năng chính.

## Quy tắc phát triển

- Mỗi entity chỉ đại diện cho một đối tượng dữ liệu.
- Logic truy vấn SQL nên đặt trong package `dao`.
- Giao diện Swing nên đặt trong `gui` hoặc `overlayUI`.
- Các thao tác thay đổi dữ liệu phải xử lý `SQLException` và thông báo lỗi cho người dùng.
- Chạy ứng dụng từ thư mục gốc để các đường dẫn `img/...` hoạt động đúng.
