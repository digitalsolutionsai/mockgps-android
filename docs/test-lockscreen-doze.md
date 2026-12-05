# Test: MockGPS khi khóa màn hình, Doze và tiết kiệm pin

Ngày test: 2026-12-01, 14:58–15:19 (giờ máy). Kịch bản do một người dùng góp ý: MockGPS có tiếp tục đẩy vị trí khi màn hình khóa không, và ở chế độ nào vị trí ngừng cập nhật.

## Thiết lập

| | S21 | Emulator |
|---|---|---|
| Máy | SM-G990E, Android 16 (One UI) | AVD API 35, Android 15 |
| Bản MockGPS | HEAD `049fdf5`, versionCode 4, bản **release** (bản debug lệch chữ ký với bản đã cài) | HEAD `049fdf5`, versionCode 4, bản debug |
| Nguồn | Cắm USB; khi đo thì giả lập rút sạc bằng `dumpsys battery unplug` | AC; khi đo cũng `dumpsys battery unplug` |

- Tuyến: GPX vòng kín hình chữ nhật 4 điểm (10.7769,106.7009 → 10.7769,106.7049 → 10.7729,106.7049 → 10.7729,106.7009 → điểm đầu), dài khoảng 1,75 km, chạy `tools/mockgps gpx loop.gpx --speed 30 --end loop` (một vòng khoảng 3,5 phút).
- Hai máy khởi động tuyến cùng lúc (15:03:40) và khóa cùng lúc bằng `input keyevent KEYCODE_SLEEP` (15:04:01). Lúc khóa, cả hai đều ở khoảng 10.7769,106.7024; độ lệch giữa hai máy trong suốt quá trình đo dưới khoảng 15 m.
- Mỗi chế độ lấy mẫu mỗi 20 giây. Mỗi mẫu đọc `dumpsys location` theo từng provider. **Tuổi** của mẫu = `elapsedRealtime` hiện tại (`/proc/uptime`) trừ `et` của *last location*. Nếu tuổi luôn dưới 1–2 giây thì MockGPS vẫn đang đẩy vị trí (chu kỳ đẩy là 1 giây).

## Kết quả

Cột “gps / network / fused / passive” là trạng thái của lần cập nhật cuối ở mẫu chót của chế độ đó. Cả 4 provider luôn cùng tọa độ và cùng `et`, và đều có cờ `mock`.

| # | Chế độ | Thời gian | Máy | Số mẫu | Tuổi lớn nhất | Mẫu cuối: gps / network / fused / passive | Vị trí còn cập nhật? |
|---|---|---|---|---|---|---|---|
| 1 | Bình thường, màn hình khóa (sau đó tự vào light idle) | 15:04:01–15:07:03 | S21 | 9 | 0,9 s | 10.77625,106.70089, tuổi 0,3 s | **Có** |
| | | | Emulator | 9 | 1,0 s | 10.77621,106.70091, tuổi 0,5 s | **Có** |
| 2 | Doze sâu (`deviceidle force-idle`, `mState=IDLE`), sau đó `unforce` | 15:07:09–15:10:11 | S21 | 9 | 0,8 s | 10.77444,106.70090, tuổi 0,1 s | **Có** |
| | | | Emulator | 9 | 1,0 s | 10.77440,106.70090, tuổi 0,6 s | **Có** |
| 3 | Tiết kiệm pin (`cmd power set-mode 1`, `low_power=1`; trên S21 là chế độ Tiết kiệm pin của Samsung, trên emulator là Battery Saver AOSP để đối chiếu) | 15:10:29–15:13:31 | S21 | 9 | 0,9 s | 10.77350,106.70090, tuổi 0,1 s | **Có** |
| | | | Emulator | 9 | 0,9 s | 10.77346,106.70090, tuổi 0,4 s | **Có** |
| 3b | Tiết kiệm pin **cộng** Doze sâu (thêm) | 15:13:36–15:15:37 | S21 | 6 | 0,9 s | 10.77487,106.70491, tuổi 0,9 s | **Có** |
| | | | Emulator | 6 | 0,9 s | 10.77477,106.70490, tuổi 0,6 s | **Có** |
| 4 | S21: app bị **hạn chế chạy nền** (`RUN_ANY_IN_BACKGROUND ignore`, đúng trạng thái “ứng dụng ngủ” của Samsung), màn hình khóa (thêm) | Đặt lúc 15:16:25, đo đến 15:18:26 | S21 | 6 | 62 s và vẫn tăng | gps / network / fused: **không còn mock** (test provider đã bị gỡ); passive: đứng ở 10.77565,106.70489, tuổi 62 s | **Không**: ngừng lúc **15:17:25**, khoảng 60 s sau khi bị hạn chế |

## Nhận xét

1. **MockGPS vẫn đẩy vị trí khi khóa màn hình**, kể cả trong Doze sâu, trong chế độ tiết kiệm pin của Samsung, và khi bật cả hai cùng lúc. Kết quả giống nhau trên S21 và emulator. Lý do là `MockService` chạy foreground service loại `location` và giữ `PARTIAL_WAKE_LOCK "MockGPS:inject"` (thấy trong `dumpsys power`). Doze và Battery Saver không ngắt wakelock hay vòng tick của app đang có FGS.
2. **Chế độ duy nhất làm vị trí ngừng cập nhật là khi app bị hạn chế chạy nền** (Samsung: *Pin → Bị hạn chế*, hoặc app bị Device Care tự đưa vào “ứng dụng ngủ / ngủ sâu”). Theo logcat:
   - 15:16:25: `AppStateTracker: … toggled into fg service restriction`. FGS bị hạ ngay xuống service nền (thông báo mất cờ foreground).
   - 15:17:25: `ActivityManager: Stopping service due to app idle: … vn.dsai.mockgps/.MockService`. Service bị dừng, MockGPS gỡ các test provider (`removed mock provider override`), nên app khác không còn nhận vị trí giả.
   - Khi bị hạn chế, adb control cũng hỏng: `am start-foreground-service` báo `Error: Not found; no service started` (logcat: `Background start not allowed`) cho đến khi app được mở lên foreground.
3. **Trạng thái ban đầu của S21 chính là trường hợp này.** Trước khi test, MockGPS đang ở `RUN_ANY_IN_BACKGROUND: ignore`, standby bucket 45. Trạng thái này do Samsung MARs/Device Care tự đặt sau khoảng 40 ngày không dùng app (`disablepolicy`, `callingPackage = auto_disabler`). Khi app được mở bằng `am start` lúc 14:58:41, MARs tự gỡ chính sách (`cancelDisablePolicy`, `deleted_from_mars_auto`), nên các phép đo 1–3b trên S21 đều chạy ở `allow`. Rất có thể người dùng góp ý gặp đúng trường hợp app bị Samsung cho “ngủ”, chứ không phải do khóa màn hình hay Doze.

## Giới hạn của phép đo

- S21 vẫn cắm cáp USB (chỉ giả lập rút sạc bằng `dumpsys battery unplug`), và adb hỏi `dumpsys` mỗi 20 giây. Kết nối USB và adb có thể làm kernel ít khi suspend hơn so với máy để trong túi. Dù vậy, việc MockService giữ wakelock (mục 1) giải thích được kết quả mà không phụ thuộc vào USB.
- Mỗi chế độ chỉ đo khoảng 2–3 phút. Doze được ép bằng `force-idle` chứ không chờ Doze tự nhiên (cần khoảng 1 giờ nằm yên và không sạc). Chưa test “Tiết kiệm pin tối đa / Giới hạn ứng dụng và màn hình chờ” của Samsung.
- Phép đo chỉ ghi vị trí mà hệ thống nhận (`dumpsys location`), không đo app đích có nhận được callback khi đang ở nền hay không.

## Khôi phục sau test

| Cài đặt | Ban đầu | Sau test |
|---|---|---|
| `low_power` (S21 / emulator) | 0 / 0 | 0 / 0 (`cmd power set-mode 0`) |
| Doze `mForceIdle` | false / false | false / false (`deviceidle unforce`) |
| Trạng thái pin | thật | thật (`dumpsys battery reset`) |
| Tuyến mock | không chạy | đã `stop`, không còn provider `[mock]` |
| S21 `RUN_ANY_IN_BACKGROUND` của MockGPS | `ignore` (do Samsung tự đặt) | `allow`: Samsung tự gỡ khi app được mở (xem nhận xét 3); sau phép thử 4 đã trả lại `allow` |
| Cấu hình AVD | | Không đụng tới |

## Test lại với bản 1.0.1 (versionCode 5), 2026-12-04

Bản 1.0.1 thêm:
- Kiểm tra `ActivityManager.isBackgroundRestricted()`.
- Banner cảnh báo trên màn bản đồ.
- Bước 5 của màn Thiết lập trở thành bắt buộc khi app bị hạn chế.
- Cảnh báo "Android stopped mocking" khi hệ thống dừng service.
- Thông báo lỗi rõ ràng hơn trong `tools/mockgps`.

| Kịch bản | S21 (release) | Emulator (debug, headless) |
|---|---|---|
| Không bị hạn chế: mở app | — | Không có banner |
| Bị hạn chế (`RUN_ANY_IN_BACKGROUND ignore`): mở app | Có banner "Battery usage is Restricted" | Có banner; bấm vào mở App info |
| Bị hạn chế: màn Thiết lập | — | Bước 5 hiện nội dung "Restricted", không có "(optional)", có nút App settings |
| Bị hạn chế: `tools/mockgps gpx …` khi app ở nền | Bị chặn, tool báo rõ nguyên nhân và cách sửa | Không bị chặn (Android 15 AOSP cho shell khởi động FGS) |
| Bị hạn chế: chạy tuyến, rời app và khóa máy | Dừng sau khoảng 60 s (21:16:17 → 21:17:18). Có cảnh báo "Android stopped mocking" (kênh `alerts`), thông báo trạng thái bị gỡ | Dừng sau 62 s, có cảnh báo; bấm vào mở App info và cảnh báo tự tắt |
| Không bị hạn chế: chạy tuyến, máy khóa 2 phút | Vẫn cập nhật, tuổi ≤ 0,6 s, không dừng, không có cảnh báo | — |
| Người dùng bấm Stop | Không có cảnh báo | — |

Sau test, S21 được trả về đúng trạng thái đầu phiên: `RUN_ANY_IN_BACKGROUND allow`, `low_power` 0, pin thật, không còn mock provider hay thông báo của MockGPS. Emulator: `RUN_ANY_IN_BACKGROUND default`, pin thật.
