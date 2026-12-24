# Tải VQKEY Manager

Ứng dụng quản lý khóa bảo mật **VQKEY** cho Windows, Linux và Android: passkey, vân tay, PIN, đăng nhập Windows / Linux bằng khóa, chữ ký số,
két tệp, mã OTP, mã hóa đầu cuối, số ngẫu nhiên lượng tử, cập nhật firmware, kiểm tra phần cứng.

Các liên kết dưới đây luôn tải **bản mới nhất**. Các bản cũ và mã SHA-256: trang
**[Releases](https://github.com/nguyenhuy5997/VQKEY_Installer/releases)**.

| Hệ điều hành | Tải về |
|---|---|
| **Windows 10 / 11** (64-bit) | **[⬇ VQKEY-Manager-Setup.exe](https://github.com/nguyenhuy5997/VQKEY_Installer/releases/latest/download/VQKEY-Manager-Setup.exe)** |
| **Ubuntu 22.04+, Debian 12+**, Linux Mint, Pop!_OS, Zorin… | **[⬇ vqkey-manager_amd64.deb](https://github.com/nguyenhuy5997/VQKEY_Installer/releases/latest/download/vqkey-manager_amd64.deb)** |
| **Fedora, RHEL, openSUSE** | **[⬇ vqkey-manager.x86_64.rpm](https://github.com/nguyenhuy5997/VQKEY_Installer/releases/latest/download/vqkey-manager.x86_64.rpm)** |
| **Android 11+** (điện thoại 64-bit) | **[⬇ VQKEY-Manager-arm64.apk](https://github.com/nguyenhuy5997/VQKEY_Installer/releases/latest/download/VQKEY-Manager-arm64.apk)** |
| **Bản Linux khác** (Arch, Manjaro…) | **[⬇ VQKEY-Manager-x86_64.AppImage](https://github.com/nguyenhuy5997/VQKEY_Installer/releases/latest/download/VQKEY-Manager-x86_64.AppImage)** và **[70-vqkey.rules](https://github.com/nguyenhuy5997/VQKEY_Installer/releases/latest/download/70-vqkey.rules)** |

Linux: cần bản phát hành từ năm 2022 trở đi (glibc 2.35+), máy 64-bit Intel / AMD.

## Windows

1. Tải và chạy **VQKEY-Manager-Setup.exe**.
   - Nếu Windows báo *"Windows protected your PC"*: bấm **More info → Run anyway** (bộ cài chưa được ký số).
   - Đồng ý khi Windows hỏi quyền quản trị.
2. Bấm **Next** tới hết, mở **VQKEY Manager** từ Start menu và cắm khóa vào.
3. Các mục passkey, vân tay, PIN, reset, đăng nhập Windows cần quyền quản trị: khi app hỏi, bấm **"Mở lại với quyền
   quản trị"**.

Gỡ cài đặt: **Settings → Apps → VQKEY Manager → Uninstall**.

## Ubuntu, Debian và các bản dựa trên chúng (.deb)

Tải **vqkey-manager_amd64.deb**, mở Terminal ở thư mục chứa tệp (thường là `~/Downloads`) và chạy:
```
sudo apt install ./vqkey-manager_amd64.deb
```
Nhập mật khẩu của bạn khi được hỏi (khi gõ, màn hình không hiện ký tự). Mở **VQKEY Manager** từ menu ứng dụng và cắm
khóa vào.

Gỡ cài đặt: `sudo apt remove vqkey-manager`

## Fedora, RHEL, openSUSE (.rpm)

Tải **vqkey-manager.x86_64.rpm**, mở Terminal ở thư mục chứa tệp và chạy:
```
sudo dnf install ./vqkey-manager.x86_64.rpm          # Fedora, RHEL
sudo zypper install ./vqkey-manager.x86_64.rpm       # openSUSE
```
Gỡ cài đặt: `sudo dnf remove vqkey-manager` (openSUSE: `sudo zypper remove vqkey-manager`)

## Các bản Linux khác (AppImage)

1. Tải **VQKEY-Manager-x86_64.AppImage** và **70-vqkey.rules** vào cùng một thư mục.
2. Cài quy tắc udev một lần, để ứng dụng mở được khóa mà không cần quyền root:
   ```
   sudo cp 70-vqkey.rules /etc/udev/rules.d/ && sudo udevadm control --reload && sudo udevadm trigger
   ```
3. Cho phép chạy và mở ứng dụng:
   ```
   chmod +x VQKEY-Manager-x86_64.AppImage
   ./VQKEY-Manager-x86_64.AppImage
   ```
   Nếu báo thiếu FUSE: cài gói `fuse2` (Arch: `sudo pacman -S fuse2`).

Gỡ cài đặt: xóa tệp AppImage (và `/etc/udev/rules.d/70-vqkey.rules` nếu không dùng nữa).

## Android

1. Trên điện thoại, mở liên kết **VQKEY-Manager-arm64.apk** ở bảng trên để tải về, rồi mở tệp vừa tải để cài. Nếu
   Android hỏi, cho phép trình duyệt (hoặc ứng dụng Tệp) **cài ứng dụng không rõ nguồn gốc**.
2. Cắm khóa vào điện thoại qua **cáp hoặc đầu chuyển USB OTG** (USB-C).
3. Android hỏi mở bằng VQKEY Manager: chọn **"Luôn mở"** và cho phép dùng USB (lần sau cắm khóa sẽ không bị hỏi lại).

Tệp ứng dụng tạo ra (tệp đã ký, dữ liệu ngẫu nhiên, báo cáo) nằm trong thư mục **Download/VQKEY**. Gỡ cài đặt: giữ
biểu tượng VQKEY Manager → **Gỡ cài đặt**.

## Lưu ý

- **Đăng nhập Linux bằng khóa** (mục *Đăng nhập Linux* trong app) hiện hỗ trợ Ubuntu, Debian và các bản dựa trên chúng.
  Trên Android không có mục đăng nhập máy tính.
- **Cập nhật firmware của khóa:** mở VQKEY Manager → mục **Firmware** → **Lấy bản mới nhất từ GitHub** → **Cập nhật lên
  bản này**. Không rút khóa khi đang cập nhật.
- **Tệp firmware:** `EVT2_V2.elf` cho khóa VQKEY, `vQRNG1.elf` cho thiết bị vQRNG (EVT1). App tự lấy đúng tệp theo thiết bị
  đang cắm và không cho nạp tệp của thiết bị khác.
- **Ổ cài đặt** (firmware 0.7.0): cắm khóa vào máy chưa có VQKEY Manager thì hiện thêm ổ CD **VQKEY** có bộ cài.
  Windows: bấm đúp vào ổ. Linux: `sh /media/$USER/VQKEY/install.sh`. Máy có VQKEY Manager 0.18.0 trở lên không
  hiện ổ. Tắt hẳn: mục **Firmware** → **Ổ cài đặt**.
- **Két tệp** (từ bản 0.7.0) cần firmware **0.3.0** trở lên và khóa đã đặt PIN. Cất **mã khôi phục** ở nơi an toàn: mất cả
  khóa lẫn mã thì không mở được két. Reset khóa cũng xóa khóa của két.
- **Android:** trước khi gỡ ứng dụng, dùng **Chép két sang máy khác**, vì két nằm trong ứng dụng.
- **Chữ ký số** trong app là bản trình diễn (chứng thư do CA tự tạo cấp, chưa có giá trị pháp lý).
