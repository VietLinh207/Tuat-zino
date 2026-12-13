# UIScale Dual Mode — build package

## Build thành dylib bằng GitHub Actions

1. Tạo một repository GitHub mới.
2. Upload toàn bộ nội dung ZIP này lên repository (giữ nguyên thư mục `.github/workflows`).
3. Mở tab **Actions** → **Build UIScale dylib** → **Run workflow**.
4. Khi workflow chạy xong, mở lần chạy đó, kéo xuống **Artifacts** và tải `UIScale-dylib`.
5. Giải nén để lấy `UIScale.dylib` (tên file có thể được giữ theo tên target).

## Chức năng

- Thanh trượt UI Scale 0.5x–2.0x.
- Bật/tắt UI Scale.
- UIKit Override thử nghiệm: can thiệp giá trị `UIScreen.scale` và `nativeScale` mà ứng dụng truy vấn.
- Reset và lưu lựa chọn trong `NSUserDefaults`.

## Giới hạn quan trọng

Đây là tweak thử nghiệm, không phải thay đổi DPI toàn hệ thống như Android.
UI Scale dùng transform trên view gốc nên có thể làm lệch bố cục, vùng chạm, bàn phím,
sheet hoặc các cửa sổ phụ. UIKit Override chỉ thay đổi một số giá trị được truy vấn;
không bảo đảm tương thích với mọi ứng dụng và có thể gây crash hoặc layout sai.
Mặc định UIKit Override tắt.

Theos build chỉ tạo dylib. Để inject vào IPA, cần công cụ inject phù hợp, sửa cấu hình
load và ký lại IPA bằng chứng chỉ hợp lệ. Dylib chưa được ký/xác minh tương thích với
một IPA cụ thể. Chỉ thử trên ứng dụng bạn có quyền sửa đổi.
