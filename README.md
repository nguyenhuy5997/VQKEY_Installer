# VQKEY Firmware & VQKEY Manager

| Tệp | Dùng cho |
|---|---|
| `VQKEY-Manager-Setup-0.1.0.exe` | Cài VQKEY Manager trên Windows 10 / 11 (64-bit) |
| `vqkey-manager_0.1.0_amd64.deb` | Cài VQKEY Manager trên Ubuntu 22.04 / 24.04 (64-bit) |
| `EVT2_V2.elf` | Firmware của khóa (cập nhật trong VQKEY Manager, mục **Firmware**) |

## Cài trên Windows

1. Tải `VQKEY-Manager-Setup-0.1.0.exe` (bấm vào tệp → **Download raw file**).
2. Chạy tệp vừa tải. Nếu Windows báo *"Windows protected your PC"*, bấm **More info → Run anyway** (bộ cài chưa được
   ký số). Đồng ý khi Windows hỏi quyền quản trị.
3. Bấm **Next** tới hết, rồi mở **VQKEY Manager** từ Start menu và cắm khóa vào.
4. Các mục passkey, vân tay, PIN, reset cần quyền quản trị: khi app hỏi, bấm **"Mở lại với quyền quản trị"**.

Gỡ cài đặt: **Settings → Apps → VQKEY Manager → Uninstall**.

## Cài trên Ubuntu

1. Tải `vqkey-manager_0.1.0_amd64.deb` (bấm vào tệp → **Download raw file**).
2. Mở Terminal ở thư mục chứa tệp (thường là `~/Downloads`) và chạy:
   ```
   sudo apt install ./vqkey-manager_0.1.0_amd64.deb
   ```
   Nhập mật khẩu của bạn khi được hỏi (khi gõ, màn hình không hiện ký tự).
3. Mở **VQKEY Manager** từ menu ứng dụng và cắm khóa vào.

Gỡ cài đặt: `sudo apt remove vqkey-manager`.

## Cập nhật firmware

Mở VQKEY Manager → mục **Firmware** → **Lấy bản mới nhất từ GitHub** → **Cập nhật lên bản này**. Không rút khóa trong
khi cập nhật.
