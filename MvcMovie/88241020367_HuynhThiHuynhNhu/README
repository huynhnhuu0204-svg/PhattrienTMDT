\# Ứng Dụng Quản Lý Phim & Thể Loại (ASP.NET Core MVC)

\- \*\*Môn học:\*\* Phát triển ứng dụng Thương mại điện tử  
\- \*\*Giảng viên hướng dẫn:\*\* TS. Nguyễn Mạnh Tuấn (\`tuannm@ueh.edu.vn\`)  
\- \*\*Sinh viên thực hiện:\*\* Huỳnh Thị Huỳnh Như — MSSV: \`88241020367\`  
\- \*\*Tên dự án:\*\* \`\_88241020367\_HuynhThiHuynhNhu\`  
\- \*\*Địa chỉ triển khai (Hosting Somee):\*\* \`http\://huynhnhuhuhuynh.somee.com\`

\---

\#\# 1\. Mục tiêu website  
Website được xây dựng nhằm thực hành quy trình phát triển và triển khai một ứng dụng web hoàn chỉnh trên nền tảng \*\*ASP.NET Core MVC\*\*, bao gồm:  
\- Xây dựng mô hình dữ liệu quan hệ giữa \*\*Phim (\`Movies\`)\*\* và \*\*Thể loại (\`Genres\`)\*\* với Entity Framework Core và SQL Server.  
\- Hỗ trợ các thao tác quản trị dữ liệu (Thêm, Xem danh sách, Chi tiết, Cập nhật, Xóa) kết hợp tính năng tải lên và lưu trữ hình ảnh poster phim (\`wwwroot/images\`).  
\- Đóng gói (\`dotnet publish\`) và triển khai ứng dụng thực tế lên môi trường máy chủ IIS (Somee Hosting).

\---

\#\# 2\. Công nghệ sử dụng  
\- \*\*Ngôn ngữ & Framework:\*\* C\#, ASP.NET Core MVC (.NET), Razor Views  
\- \*\*Truy cập dữ liệu:\*\* Entity Framework Core (Code First / Migrations)  
\- \*\*Hệ quản trị cơ sở dữ liệu:\*\* Microsoft SQL Server  
\- \*\*Giao diện (Frontend):\*\* HTML5, CSS3, Bootstrap, JavaScript / jQuery  
\- \*\*Công cụ & Triển khai:\*\* Visual Studio Code, Git / GitHub, IIS / Somee Hosting

\---

\#\# 3\. Chức năng chính  
\- \*\*Quản lý Thể loại (\`Genres\`):\*\* Tạo mới, hiển thị danh sách, xem chi tiết, chỉnh sửa và xóa thông tin thể loại phim.  
\- \*\*Quản lý Phim (\`Movies\`):\*\*  
  \- Thêm mới, cập nhật, xem chi tiết và xóa thông tin phim gắn với từng thể loại tương ứng.  
  \- Upload và hiển thị hình ảnh poster phim lưu trữ trực tiếp tại thư mục \`wwwroot/images\`.  
  \- Kiểm tra dữ liệu đầu vào (Data Annotations / Validation) ở cả phía Client và Server.  
\- \*\*Giao diện & Bố cục:\*\* Thiết kế giao diện trực quan, đồng bộ thanh điều hướng giữa các trang chức năng và hiển thị thông tin sinh viên thực hiện (\`88241020367 – Huỳnh Thị Huỳnh Như\`) ở chân trang.

\---

\#\# 4\. Cấu trúc thư mục  
Dự án được tổ chức bên trong thư mục \`ASP-CORE/\` của repository hiện có (giữ nguyên các bài thực hành đã nộp trước đó):

\`\`\`text  
Existing-Repository/  
├── Các bài thực hành trước đó/  
└── ASP-CORE/  
    ├── README.md                                  \# Tài liệu mô tả và hướng dẫn cài đặt dự án  
    ├── SourceCode/                                \# Mã nguồn ASP.NET Core MVC (\_88241020367\_HuynhThiHuynhNhu)  
    │   ├── Controllers/                           \# Các Controller xử lý nghiệp vụ (Movies, Genres, Home...)  
    │   ├── Models/                                \# Các lớp thực thể (Movie, Genre) và DbContext  
    │   ├── Views/                                 \# Giao diện Razor Views (.cshtml)  
    │   ├── wwwroot/                               \# Tài nguyên tĩnh (CSS, JS, thư viện và thư mục images/)  
    │   ├── appsettings.example.json               \# File cấu hình mẫu (đã ẩn thông tin nhạy cảm)  
    │   ├── Program.cs                             \# Điểm khởi chạy và cấu hình dịch vụ ứng dụng  
    │   └── \_88241020367\_HuynhThiHuynhNhu.csproj   \# File cấu hình dự án .NET  
    └── Report/  
        ├── BaiTap\_CaNhan\_ASP\_CORE\_LMS.docx        \# Báo cáo bài tập cá nhân nộp LMS  
        └── images/                                \# Ảnh chụp minh chứng kết quả chạy web và triển khai  
