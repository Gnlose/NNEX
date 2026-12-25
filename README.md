<div align="center">

# 🏝️ NNEX — Trợ Lý Toàn Diện Cho Xiaomi HyperOS Nội Địa

**Việt hóa toàn máy · Theme Kính Lỏng `.mtz` · Fix Thông Báo 1 Nhấn · Đảo Động HyperIsland · Circle to Search & Dịch Cuộn · Kính Lỏng MeeTube**

[![Latest Release](https://img.shields.io/github/v/release/Gnlose/NNEX?style=for-the-badge&color=00E676&label=Phi%C3%AAn%20b%E1%BA%A3n%20m%E1%BB%9Bi%20nh%E1%BA%A5t)](https://github.com/Gnlose/NNEX/releases/latest)
[![Platform](https://img.shields.io/badge/Android-8.0%20--%2017%20(arm64--v8a)-0084FF?style=for-the-badge)](https://github.com/Gnlose/NNEX/releases/latest)
[![HyperOS](https://img.shields.io/badge/Xiaomi-HyperOS%201%20%E2%86%92%204-A855F7?style=for-the-badge)](https://github.com/Gnlose/NNEX/releases/latest)

### 👉 [⬇️ TẢI APK CHÍNH THỨC MỚI NHẤT TẠI ĐÂY](https://github.com/Gnlose/NNEX/releases/latest)

</div>

---

## ✨ Tính Năng Nổi Bật

| Nhóm | Tính năng chính |
| :--- | :--- |
| 🏝️ **Đảo Động HyperIsland** | Hỗ trợ Promoted Ongoing quanh camera nốt ruồi, trả lời tin nhắn ngay trên đảo, OTP 1 chạm, biến động số dư ngân hàng VN, đặt xe, hiệu ứng mở nắp tai nghe 3D & tự ẩn theo bộ đếm. |
| 🔔 **Fix Thông Báo 1 Nhấn** | Tối ưu Millet, FCM, Deep Doze, tự bật quyền chạy nền & chống trễ Zalo / Messenger / Telegram / Gmail ngay cả khi tắt ADB. |
| 🌐 **Việt Hóa & Theme Kính Lỏng** | Chuyển `vi-VN` toàn máy qua ADB/Shizuku + nạp Theme `.mtz` NNEX Việt hóa kèm khiên chống HyperOS tự reset Theme. |
| ⭕ **Circle to Search & Dịch Cuộn** | Đè giữ cạnh đáy giữa mở Google Circle to Search + Dịch cuộn màn hình mọi ngôn ngữ về tiếng Việt tức thì. |
| 🎙️ **NN Voice & Hiệu Ứng** | Gọi trợ lý giọng nói offline tối ưu cho Xiaomi + hiệu ứng Cỏ 4 lá / Pháo hoa / Tuyết rơi. |
| 🎨 **Studio Kính Lỏng & Hiệu Ứng** | Tùy chỉnh Tuyết rơi 3 lớp / Hoa anh đào / Sao đêm ở Trang chủ, 5 màu Accent OLED, chuyển nhanh Kính Lỏng ↔ AMOLED Thuần Đen, và rung Haptics 4 mức. |
| 🧩 **15 Tiện Ích Màn Hình (Widgets)** | Đồng hồ + Thời tiết địa phương (hỗ trợ ghép chồng HyperOS 4), Lịch Âm–Dương 365 câu nói vui theo giờ, Pin & Tai nghe, VNeID/Fix TB 1 chạm. |
| 🔄 **Tự Cập Nhật OTA Trong App** | Tự kiểm tra bản mới trên GitHub (`Ổn định` & `Beta`), nhận Thông báo từ xa và tải + cài APK chỉ bằng 1 chạm. |

---

## 📱 Hướng Dẫn Cài Đặt & Sử Dụng Nhanh

1. Tải tệp **`NNEX_v..._Official.apk`** ở mục **[Releases](https://github.com/Gnlose/NNEX/releases/latest)**.
2. Mở tệp APK vừa tải → Cấp quyền **"Cho phép cài từ nguồn này"** (Android/HyperOS) để cài đặt.
3. Mở **NNEX** → làm theo **5 bước Thiết lập trọn bộ** (tự động cấp Full Quyền + Fix TB + Khóa Đa Nhiệm qua ADB chỉ 1 chạm):
   - Kết nối ADB không dây tự động → Bấm **"⚡ Cấp Full Quyền + Fix TB + Khóa Đa Nhiệm"** → Việt hóa + Theme NNEX → Kiểm tra 5 khiên Offline → Bấm **"🔒 Tắt hẳn ADB & Hoàn tất"** rồi thoát/vuốt app vẫn chạy 24/7!
4. Khi tắt hẳn ADB cho **VNeID / Ngân hàng** ở Bước 5 (hoặc màn **An toàn VNeID & Bank**), NNEX giữ nguyên chế độ Offline và **không tự bật lại ADB ngầm**.
5. Khi có bản mới, NNEX sẽ **tự thông báo** hoặc bạn vào tab **Kết nối → 🔄 Cập nhật** để tải về trực tiếp trong app.

---

## 📦 Lịch Sử Phiên Bản Mới Nhất

- **v1.6.3** *(Fix Thông báo thuần hệ thống, Tách Cấp Full Quyền & Xác minh ADB Wi-Fi / 4G/5G thật 100%)*:
  - **Sửa triệt để lỗi "ADB kết nối ảo" (Wi-Fi & 4G/5G 5555)**: Mọi lần kiểm tra ADB nay chạy **ping lệnh shell thật (`shell:echo`)** + tự hủy socket chết ngay khi rớt Wi-Fi, đổi IP hoặc mở cổng `5555` (`AdbKeepAliveService` + `NnShellBridge` + `AdbAutoDialog`), hỗ trợ hộp thoại cấp phép RSA khi bật `ADB 4G/5G (5555)` và thêm nút **🔌 Ngắt & Reset ADB**.
  - **Tách rạch ròi 2 luồng**: Màn **Chống trễ thông báo** (`⚡ Fix Thông báo 1 Nhấn`) nay chỉ chạy Fix hệ thống siêu nhanh 3–5 giây (8 khóa Millet, Aurogon, Ngủ đêm Immobulus, NetPolicy, Deep Doze Gmail, Ngủ đông app, FCM Heartbeat), **bỏ sạch** các bước kiểm tra *Pin khóa / Pin OK / Pin PowerKeeper / Tự khởi chạy (Autostart)* và không bấm UI từng app gây rườm rà; sửa luôn lỗi báo nhầm `! Cần ADB` khi `GmsBind` đang tự nối.
  - **Chuyển 1 chạm sang `🔑 Cấp quyền ứng dụng`**: App nào bạn muốn nổ thông báo toàn diện thì chỉ cần mở *Cấp quyền ứng dụng* (hoặc bấm trực tiếp nút *🔑 Cấp Full Quyền cho từng App* ngay trong kết quả Fix / tab *App FCM* / thông báo app mới) để bật Full quyền + Pin cho app đó.
- **v1.6.2** *(Chống trễ thông báo đúng 1 nút duy nhất & Bỏ mục Chọn app ưu tiên Fix)*:
  - Bỏ hoàn toàn ngăn thu gọn *Tùy chọn & Chi tiết nâng cao* trên màn *Chống trễ thông báo* — giao diện đầu trang chỉ còn đúng **1 nút `⚡ Chẩn đoán & Fix Thông báo 1 Nhấn`** gọn sạch (chạm xong xem đủ chẩn đoán, *Test vuốt 10s*, *Heartbeat* & *GCM gốc* ngay trong bảng kết quả).
  - Xóa bỏ mục *Chọn app cần ưu tiên Fix* rườm rà: mọi ứng dụng bạn thêm trong danh sách **App Millet** (và app mới cài có thông báo) đều tự động được ưu tiên Fix đồng loạt khi bấm 1 Nhấn.
- **v1.6.1** *(Tinh gọn Chống trễ thông báo 1 nút bấm & Bỏ Khóa Đa nhiệm rườm rà)*:
  - **Gộp thành 1 nút duy nhất (`⚡ Chẩn đoán & Fix Thông báo 1 Nhấn`)**: bỏ hết các hàng nút thừa gây rối mắt trên màn *Chống trễ thông báo*, gom toàn bộ *Khiên giữ nền · Chọn app Fix · Test vuốt · GCM gốc · Công tắc 0-ADB* vào 1 ngăn *"Tùy chọn & Chi tiết nâng cao"* thu gọn gọn gàng.
  - **Xóa bỏ hoàn toàn mục *Khóa Đa nhiệm*** trên toàn app (Trang chủ, Thiết lập 5 bước, Cấp quyền, Chống trễ thông báo & Automation) để luồng thiết lập nhanh, sạch và không báo thiếu thừa.
- **v1.6.0** *(Sức khỏe Pin thật + Test Phần cứng, Fix Thư viện/Thời tiết/Lịch, Chống reset Theme đa tầng, Tự đổi Hz Game, Gỡ rác theo ROM + Kho App SHA-256, Lối tắt Icon & Tự giữ nền app mới 0 ADB)*:
  - **Fix Thông báo 1 Nhấn ADB → Tắt ADB vẫn tự giữ nền app mới**: Khi bạn bật *1 Nhấn* có ADB rồi tắt hẳn ADB, NNEX vẫn tự phát hiện bất kỳ ứng dụng có thông báo/push nào vừa cài mới (`PackageInstallAutoMilletReceiver`) để tự ghi 8 khóa **Millet**, mở khóa ngủ đêm **Immobulus**, gửi **MiPush** & đá **FCM Heartbeat** (0 ADB).
  - **[T1] Đo Sức khỏe Pin thật (SOH% & Chu kỳ sạc) + Phòng Lab Phần cứng & Đẩy bụi loa**: Đọc trực tiếp `% chai pin` Xiaomi (`pc_sec_user0_ui_soh`), chu kỳ sạc, dung lượng thực/gốc, công suất (W), kèm đẩy bụi/nước loa `165–280Hz`, test loa Trái/Phải và 6 bài test Màn hình / Cảm ứng đa điểm / Rung / Mic / Cảm biến / Flash.
  - **[T2] Fix Việt hóa sâu 3 app hệ thống**: Thư viện, Thời tiết & Lịch theo đúng đời HyperOS/MIUI + cài APK bản Global trực tiếp.
  - **[T3] Giữ Theme `.mtz` chống Reset đa tầng**: Bảo vệ qua Static Receiver (`CHECK_TIME_UP`) + Service + Alarm 6h + JobScheduler + Boot.
  - **[T4] Tự động đổi Tần số quét (Hz) theo từng Game**: Vào game tự bật `90/120/144Hz`, thoát game tự về **LTPO** hoặc **60Hz** (0 ADB, tạm dừng khi tắt màn hình).
  - **[T5] Dọn app rác chuẩn theo từng đời ROM (HyperOS 3/4, HyperOS 1/2, MIUI 13/14) & Kho App thiết yếu**: Cài nhanh CH Play, Gboard, Chrome, Gmail, Zalo, Android Auto, VNeID + kiểm tra chữ ký **SHA-256** trước khi cài `.apk`.
  - **[T6] Lối tắt nhấn giữ biểu tượng NNEX**: Nhấn giữ logo ngoài màn hình chính để nhảy thẳng vào *Fix Thông báo*, *Việt hóa Theme*, *An toàn VNeID*, hoặc *ADB 4G/5G*.
- **v1.5.0** *(ADB 4G/5G cổng 5555, Cấp quyền không văng app trên máy mới, Backup trọn bộ & Giao diện 1 dòng)*:
  - **ADB 4G/5G (`tcpip:5555`)**: kích hoạt 1 chạm trong hộp thoại *Kết nối ADB*, cho phép tắt Wi-Fi dùng **4G/5G** vẫn chạy ADB bình thường (tự ưu tiên cổng `127.0.0.1:5555`, bỏ qua mDNS khi không có Wi-Fi, kèm công tắc tự bật 5555).
  - **Sửa triệt để lỗi bật quyền khi cài lên máy Xiaomi khác**: tách riêng luồng `grantSelfFull()` chạy ngầm không làm HyperOS kill/văng app giữa chừng, tự xóa cờ `REVIEW_REQUIRED` trên `targetSdk = 22`, kiểm tra chéo **2 tầng `checkSelfPermission` + `AppOpsManager`** và mở thẳng trang quyền HyperOS thay cho hộp thoại lặp bị trơ.
  - **Tinh gọn Welcome & Khóa bấm mù**: hướng dẫn vào thẳng Thiết lập ADB 1 chạm (tránh kẹt *Cài đặt bị hạn chế*) và cảnh báo ngay nếu *Gỡ lỗi USB (Cài đặt bảo mật)* đang tắt trong Cấp quyền 1 chạm.
  - **Backup v2 trọn bộ** (thêm Studio Kính Lỏng, Accent OLED, CTS, Theme & Setup), nâng cấp **Khôi phục OTA 1 chạm**, **Thanh Sức khỏe 1 dòng** trên Trang chủ, **công tắc nhắc App mới**, và rút Splash mở app nhanh gấp đôi.
- **v1.4.0** *(Cài máy Xiaomi khác ăn ngay lần đầu 100% — Không cần update đè)*:
  - **Sửa tận gốc lỗi ghi Millet qua ADB trên máy mới**: tách toàn bộ lệnh cấu hình thành script ngắn (`< 420 bytes/gói`), xóa triệt để tình trạng `adbd` cắt gói lệnh dài khiến lần cài đầu không nổ thông báo.
  - **Kích hoạt sâu sau Setup (`Deep Activation`) + Bảo vệ vòng 2 sau 15 giây**: tự động quét lại toàn bộ app, ép nối lại Google GMS & Đảo Động, đá 2 nhịp FCM Heartbeat và chạy kiểm tra vòng 2 sau 15s chống HyperOS ghi đè lại whitelist.
  - **Bịt thêm 4 lớp HyperOS 3/4 ngầm**: mở khóa Đóng băng ban đêm (`immobulus_mode_switch_restrict`), mở dữ liệu nền (`NetPolicy`), tắt dọn RAM khi khóa màn hình, giữ Wi-Fi khi ngủ, vượt popup Điều khoản Bảo mật trên máy mới và tăng cuộn Khóa Đa nhiệm lên 60 lượt (không hụt Zalo) + hỗ trợ App nhân đôi (`user 999`).
  - **Pre-flight 4 Đèn + Chọn App cần Fix + Bác sĩ FCM Live + Test vuốt 10s + Chăm sóc app mới tải khi đã tắt ADB**.
- **v1.3.4** *(Cài mới → Bật Full quyền & ADB → Fix hết → Tắt hẳn ADB & Out app vẫn chạy 24/7)*:
  - **Luồng Thiết lập trọn bộ 5 bước & Nút 1 chạm Bước 1+3**: ngay khi nối ADB có ngay nút **"⚡ Cấp Full Quyền + Fix TB + Khóa Đa Nhiệm"** và bảng **5 Khiên Sẵn Sàng Offline**.
  - **Tắt hẳn ADB & Trợ năng chuẩn VNeID**: tắt đúng thứ tự `development_settings_enabled` → `adb_enabled` → `adb_wifi_enabled` (không bị rớt socket giữa chừng), dọn sạch Trợ năng NNEX và **cấm tự bật lại ADB ngầm** trong nền sau khi đã tắt.
  - **Cấp Full Quyền NNEX trọn gói qua ADB**: khóa đầy đủ `WRITE_SECURE_SETTINGS`, `AppOps` giữ nền & HyperOS, `NotificationListener`, ghim Google Assistant CTS, khóa Đa nhiệm NNEX và bật Canh TB 24/7 bền vững sau khi tắt ADB / vuốt app.
- **v1.3.3** *(Chống vuốt mất thông báo & Kiểm tra quyền thật 100%)*:
  - Tự động **Khóa ứng dụng trong Đa nhiệm** (`locked_apps` + Remote Lock UI) cho **NNEX, Gmail, Zalo, Messenger, Telegram**, chống HyperOS 3/4 kill app & xóa thông báo khi vuốt đa nhiệm (`SwipeUpClean` / `OneKeyClean`).
  - Xóa sạch toàn bộ trạng thái **"xanh ảo"** trong Cấp quyền NNEX & Cấp quyền 1 chạm: kiểm tra chéo **PowerKeeper + AppOps + Gỡ lỗi USB (Cài đặt bảo mật)** và báo rõ mục chưa xác minh.
  - Bổ sung quyền `WRITE_SYNC_SETTINGS` giúp tự bật **Đồng bộ tự động (Auto-Sync)** cho Gmail khi chạy Fix Thông Báo 1 Nhấn.
- **v1.3.2** *(Tối ưu Xiaomi 17 Pro / HyperOS 1–4)*:
  - Tự bật Canh nền 24/7 & Millet ngay khi đủ quyền thông báo/pin (**không bắt buộc cấp quyền Micro**).
  - Hỗ trợ **3 tầng mở cài đặt Pin HyperOS** (`PowerDetailActivity` → `HiddenAppsConfigActivity` → `ApplicationsDetailsActivity`) tương thích đa dòng máy (Xiaomi 17 Pro, Redmi, POCO, MIUI 14 → HyperOS 4).
  - Tự kiểm tra và cảnh báo nếu máy mới chưa bật **`Gỡ lỗi USB (Cài đặt bảo mật)`**, thêm bảng **4 Khiên giữ nền NNEX** (chạm để bật ngay) & tránh tự thu hồi quyền khi không dùng app.
- **v1.3.1**:
  - Thêm **Studio Giao diện & Hiệu ứng**, **Predictive Back Peek** (Android 14+), **Kênh Ổn định / Beta**, **Thông báo từ xa** và sửa lỗi tự cập nhật trên `targetSdk = 22`.
