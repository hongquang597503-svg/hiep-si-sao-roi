# Android APK

Ứng dụng Android dùng WebView toàn màn hình để chạy game ngoại tuyến. Màn hình khóa ngang; canvas game render ở 960×540.

## Build cục bộ

Cần JDK 17, Android SDK platform 35 và Gradle 8.9:

```sh
cd android
gradle assembleDebug
```

APK được tạo tại `app/build/outputs/apk/debug/app-debug.apk`.

GitHub Actions tự build mỗi lần push lên `main`, hoặc chạy thủ công. Tải APK trong phần **Artifacts** của lần chạy. Khi push tag phiên bản dạng `v1.2.0`, APK cũng được đính kèm trong GitHub Release.
