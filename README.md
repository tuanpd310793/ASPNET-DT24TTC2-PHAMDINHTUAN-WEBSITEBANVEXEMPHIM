# Website Đặt Vé Rạp Chiếu Phim Trực Tuyến
# Lớp DT24TTC2
# Tên Phạm Đình Tuân

## 📖 Mô tả ngắn
Dự án là một hệ thống website quản lý và đặt vé rạp chiếu phim trực tuyến, được phát triển dựa trên nền tảng **ASP.NET Core MVC**. Mục tiêu của dự án là xây dựng một nền tảng đáp ứng các chức năng bán vé cơ bản:
* **Đối với khách hàng:** Hỗ trợ xem danh sách phim (đang chiếu, sắp chiếu), xem chi tiết phim, lịch chiếu, và đặc biệt là hệ thống chọn ghế trực quan giúp khách hàng dễ dàng đặt vé và thanh toán.
* **Đối với Quản trị viên (Admin):** Cung cấp các công cụ để quản lý (CRUD) danh mục phim, thiết lập phòng chiếu, và lên lịch/suất chiếu.

## 🚀 Công nghệ sử dụng
* **Backend:** ASP.NET Core MVC (phiên bản .NET 6 hoặc .NET 8)
* **Cơ sở dữ liệu:** SQL Server
* **ORM:** Entity Framework Core (EF Core)
* **Frontend:** HTML/CSS/JS, Bootstrap (Giao diện thiết kế theo phong cách Dark Mode đặc trưng của rạp chiếu phim)

---

## ⚙️ Hướng dẫn cài đặt (Installation Guide)

### 1. Yêu cầu hệ thống (Prerequisites)
Để chạy được dự án, máy tính của bạn cần cài đặt sẵn:
* **IDE:** [Visual Studio 2022](https://visualstudio.microsoft.com/)
* **SDK:** [.NET 6.0 hoặc .NET 8.0 SDK](https://dotnet.microsoft.com/download) (Tùy theo phiên bản project)
* **Hệ quản trị CSDL:** [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) và SQL Server Management Studio (SSMS)

### 2. Các bước cài đặt chi tiết
**Bước 1: Tải và giải nén mã nguồn**
* Giải nén file source code của dự án.


**Bước 2: Mở dự án**
* Click đúp vào file `.sln` để mở dự án bằng Visual Studio 2026.

**Bước 3: Cấu hình kết nối Cơ sở dữ liệu**
* Mở file `appsettings.json` nằm ở thư mục gốc của dự án.
* Tìm đến mục `"ConnectionStrings"`.
* Sửa lại thông tin `Server` sao cho khớp với tên SQL Server 

**Bước 4: Chạy ứng dụng**
* Nhấn phím **F5** hoặc nút **Run (Start Debugging)** trên thanh công cụ của Visual Studio.


---
