# 💰 FinanceMe

<p>
  <img src="https://img.shields.io/badge/ANDROID-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/KOTLIN-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/JETPACK_COMPOSE-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/ROOM-59666C?style=for-the-badge&logo=sqlite&logoColor=white" alt="Room" />
  <img src="https://img.shields.io/badge/RETROFIT-48B983?style=for-the-badge&logo=square&logoColor=white" alt="Retrofit" />
</p>

Ứng dụng Android hỗ trợ theo dõi thu chi, xem báo cáo tài chính cá nhân và tham khảo thuế thu nhập cá nhân (TNCN). Dự án được xây dựng bằng Kotlin và Jetpack Compose.

> Đây là dự án học tập. Các mức giảm trừ và biểu thuế trong ứng dụng được khai báo trong mã nguồn; hãy kiểm tra quy định hiện hành trước khi dùng kết quả cho mục đích kê khai thuế.

## ✨ Tính năng

- 📊 **Tổng quan tài chính:** xem giao dịch và thông tin tỷ giá do API cung cấp.
- 💸 **Quản lý giao dịch:** lưu giao dịch cục bộ bằng Room; giao dịch mới được đánh dấu chưa đồng bộ và ứng dụng thử gửi lên API.
- 🔔 **Theo dõi thông báo:** có `NotificationListenerService` để xử lý thông báo trên thiết bị. Người dùng cần chủ động cấp quyền truy cập thông báo trong cài đặt Android.
- 🧮 **Tính thuế TNCN tham khảo:** ước tính thuế theo thu nhập tháng và số người phụ thuộc.
- 📈 **Báo cáo:** màn hình báo cáo sử dụng dữ liệu giao dịch lưu trên máy.
- 📄 **Xuất tài liệu:** dự án có thư viện iText và Apache POI để hỗ trợ tạo tài liệu PDF/Excel.
- 🔐 **Sinh trắc học:** dự án có Android Biometric; khả năng sử dụng phụ thuộc vào luồng được bật trong ứng dụng và thiết bị.

## 🛠️ Công nghệ

- Kotlin, Android SDK (compile/target SDK 35, tối thiểu Android 11 / API 30)
- Jetpack Compose, Material 3, Navigation Compose
- MVVM với ViewModel và Kotlin Coroutines/Flow
- Room cho cơ sở dữ liệu cục bộ
- Retrofit và Gson cho các lời gọi REST API
- Hilt cho dependency injection
- Android Biometric, iText 7, Apache POI

## 📂 Cấu trúc dự án

```text
app/src/main/java/com/example/cuoikyltdd/
├── data/          # Room, Retrofit, DTO và repository
├── di/            # Cấu hình Hilt
├── domain/        # Model và use case
├── service/       # Lắng nghe thông báo Android
└── ui/            # Màn hình, ViewModel, điều hướng và giao diện
```

## 📋 Yêu cầu

- Android Studio phiên bản tương thích với Android Gradle Plugin của dự án
- JDK 17
- Android SDK 35
- Thiết bị hoặc emulator Android 11 trở lên

## 🚀 Chạy ứng dụng

1. Clone repository và mở thư mục dự án trong Android Studio:

   ```bash
   git clone https://github.com/quang001/FinanceMe.git
   cd FinanceMe
   ```

2. Cài Android SDK 35 và JDK 17 nếu máy chưa có, sau đó chờ Android Studio đồng bộ Gradle.
3. Chạy cấu hình `app` trên thiết bị hoặc emulator Android 11 trở lên.
4. Để nhận thông báo ngân hàng, mở cài đặt Android và cấp quyền truy cập thông báo cho FinanceMe.

Có thể build APK debug bằng terminal tại thư mục dự án:

```bash
./gradlew assembleDebug
```

Trên Windows:

```powershell
.\gradlew.bat assembleDebug
```

## 🌐 Cấu hình API

Ứng dụng gọi các endpoint sau (đường dẫn tương đối):

| Phương thức | Endpoint | Mục đích |
| --- | --- | --- |
| `POST` | `api/transactions/sync` | Gửi các giao dịch chưa đồng bộ |
| `GET` | `api/exchange-rates` | Lấy tỷ giá |

Địa chỉ máy chủ hiện được đặt là `http://10.0.2.2:3000/` trong `app/src/main/java/com/example/cuoikyltdd/di/NetworkModule.kt` (địa chỉ localhost dành cho Android Emulator). Hãy thay bằng URL backend của bạn khi chạy trên thiết bị thật hoặc dùng máy chủ khác. Mã nguồn repository hiện tại chỉ chứa ứng dụng Android; backend Node.js/MongoDB không nằm trong repository này.

## 📝 Ghi chú

- Dữ liệu giao dịch được lưu cục bộ bằng Room. Nếu gọi API thất bại, giao dịch vẫn mang trạng thái chưa đồng bộ; việc thử đồng bộ tiếp theo phụ thuộc vào luồng ứng dụng.
- `local.properties` chứa đường dẫn Android SDK trên máy cá nhân và không nên commit lên Git.
- Không đưa khóa bí mật, mật khẩu hoặc thông tin kết nối riêng tư vào mã nguồn công khai.

## 📜 Giấy phép

Chưa khai báo giấy phép. Vui lòng liên hệ tác giả trước khi sử dụng lại mã nguồn ngoài phạm vi được cho phép.
