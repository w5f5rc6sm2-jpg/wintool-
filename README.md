# Win All-in-One Toolkit (PowerShell)

Bộ công cụ dòng lệnh PowerShell **tất cả trong một** giúp quản lý bản quyền, cài đặt phần mềm tự động, cá nhân hóa Windows, dọn rác 14 bước và sửa lỗi hệ thống toàn diện (`DISM`, `SFC`, `MRT`).

---

## Cách chạy nhanh (`irm | iex`)

Mở **PowerShell với quyền Administrator** và dán lệnh sau (thay `<repo>` bằng tên repository của bạn):

```powershell
$r = Get-Random -Min 100000 -Max 999999; Write-Host "[RUN #$r]" -f Cyan; irm "https://raw.githubusercontent.com/w5f5rc6sm2-jpg/wintool-/main/code?v=$r" | iex
```
## ⚠️ Lưu ý & Cảnh báo quan trọng

### 1. An toàn hệ thống & Quyền thực thi
* **Quyền Administrator:** Bắt buộc mở PowerShell bằng **Run as Administrator**. Các tác vụ sửa Registry hệ thống (`HKLM`), dừng dịch vụ (`DiagTrack`, `wuauserv`, `dosvc`), chạy `DISM`/`SFC` và tạo System Restore Point sẽ thất bại nếu thiếu quyền Admin.
* **Sao lưu trước khi chạy:** Nên tạo **System Restore Point** (có sẵn trong Module `[4]` → phím `P`) trước khi áp dụng các tinh chỉnh Registry hoặc dọn dẹp sâu.
* **Kiểm tra nguồn script:** Lệnh `irm | iex` tải và thực thi trực tiếp mã nguồn từ Internet. Chỉ chạy từ đường dẫn repository mà bạn tin tưởng và kiểm soát.

### 2. Lưu ý riêng cho từng Module
* **Module [1] (MAS & Quản lý bản quyền):**
  * Chức năng xóa key Windows (`slmgr /upk` + `/cpky`) và xóa key Office (WMI) sẽ gỡ bỏ bản quyền hiện tại trên máy — chỉ thực hiện khi đã hiểu rõ và có key dự phòng.
  * Phần kiểm tra nguồn gốc key chỉ mang tính tham khảo dựa trên thông tin WMI, BIOS (`OA3xOriginalProductKey`) và `OSPP.VBS`.
* **Module [2] & [3] (Cài app & Tải ISO/Game):**
  * Cần có **WinGet** (App Installer) để cài đặt tự động không cần bấm tay; nếu máy chưa có hoặc bị lỗi mạng, script sẽ tự mở trang tải chính thức trên trình duyệt.
  * Một số phần mềm (Windows 7/8.1, Office 2016/2019/2024, M365) là trang thông tin hoặc yêu cầu giấy phép hợp lệ riêng.
* **Module [4] (Cá nhân hóa & Tối ưu):**
  * Một số tinh chỉnh như căn lề Taskbar (`TaskbarAl`) hoặc chuột phải cổ điển (`CLSID`) chỉ áp dụng trên **Windows 11**.
  * Thay đổi giao diện có thể chưa hiển thị ngay — chọn phím `R` để khởi động lại `explorer.exe`.
* **Module [5] (Dọn rác 14 bước):**
  * Nên **đóng toàn bộ trình duyệt** (Chrome, Edge, Brave, Cốc Cốc, Chromium) trước khi chạy để xóa triệt để cache.
  * Thao tác xóa `Windows.old` và dọn Thùng rác **không thể hoàn tác**; đọc kỹ xác nhận `(Y/N)`.
  * Tùy chọn `DISM /StartComponentCleanup /ResetBase` chạy khá lâu và sau khi hoàn tất sẽ **không thể gỡ bỏ các bản Windows Update đã cài trước đó**.
* **Module [6] (Sửa lỗi toàn diện):**
  * Nên chạy đúng thứ tự `DISM /RestoreHealth` → `sfc /scannow` → `MRT /Q` và giữ kết nối Internet ổn định trong lúc `DISM` tải file sửa lỗi.
  * Không tắt đột ngột cửa sổ PowerShell khi `DISM` hoặc `SFC` đang chạy.
* **Module [7] (Xóa tên icon Desktop):**
  * Đổi tên toàn bộ shortcut/file trên Desktop (User & Public) và *This PC* thành ký tự trắng tàng hình (`0x00A0`). Bấm `F5` ngoài Desktop nếu icon chưa cập nhật ngay.
