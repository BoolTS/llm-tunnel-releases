# Bool Tunnel

Use the [Ollama](https://ollama.com) models on your computer from anywhere, through an OpenAI-compatible API. No port forwarding, no public IP address.

**[⬇ Download for Windows](https://github.com/BoolTS/llm-tunnel-releases/releases/latest/download/win-x64-BoolTunnel-Setup.zip)** · **[⬇ Download for Mac](https://github.com/BoolTS/llm-tunnel-releases/releases/latest/download/macos-arm64-BoolTunnel.dmg)** · [All releases](https://github.com/BoolTS/llm-tunnel-releases/releases) · [Tiếng Việt](#tiếng-việt)

This repository only holds the installers and update files. It does not contain the source code.

## Requirements

- Windows 11, 64-bit (x64), or a Mac with Apple silicon (M1 or later)
- [Ollama](https://ollama.com/download), running, with at least one model
- A Bool Tunnel account

## Install

### Windows

1. Download the zip file above and **extract all of it**. The installer needs the `.installer` folder next to it.
2. Run `Bool Tunnel-Setup.exe`.
3. Open Bool Tunnel and sign in with your email, Google or GitHub.

The app is not code-signed yet, so Windows may show a warning or block it. Only install files downloaded from this repository.

### Mac

1. Open the dmg file above and drag **Bool Tunnel** to **Applications**.
2. The app is not signed with an Apple Developer ID yet, so macOS may block it or say that it is damaged. If so, run this in Terminal:

   ```bash
   xattr -cr "/Applications/Bool Tunnel.app"
   ```

3. Open Bool Tunnel and sign in with your email, Google or GitHub.

## Use

When the app shows **Connected**, copy the **API address** from the Overview page and set it as the base URL of any OpenAI-compatible client, together with your Bool Tunnel API key:

```bash
curl https://llm-tunnel-api.booljs.com/openai/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "YOUR_MODEL", "messages": [{"role": "user", "content": "Hello"}]}'
```

Supported endpoints: `/openai/v1/models`, `/openai/v1/chat/completions`, `/openai/v1/completions`, `/openai/v1/embeddings` and `/openai/v1/responses`.

Closing the window keeps the tunnel running in the system tray, or in the menu bar on a Mac. To stop it, right-click the tray icon (click it on a Mac) and choose **Quit**.

### Get an API key

_Instructions coming soon._

## Update

The app tells you when a new version is available. Open **Settings** and choose **Update and restart**. Nothing is downloaded until you do.

Version 0.0.1 cannot update itself. Install the latest version by hand once.

## Uninstall

Quit the app from the tray, then remove **Bool Tunnel** in Windows Settings → Apps → Installed apps. On a Mac, move it from Applications to the Trash.

## Release files

| File | Purpose |
|---|---|
| `win-x64-BoolTunnel-Setup.zip` | Windows installer. This is the one to download on Windows. |
| `macos-arm64-BoolTunnel.dmg` | Mac app. This is the one to download on a Mac. |
| `stable-*` | Used by the app to update itself. |

## Help

Report a problem in [Issues](https://github.com/BoolTS/llm-tunnel-releases/issues). Issues are public, so do not post passwords or API keys.

---

## Tiếng Việt

Dùng các model [Ollama](https://ollama.com) trên máy của bạn từ bất cứ đâu, qua API tương thích OpenAI. Không cần mở port hay IP tĩnh.

**[⬇ Tải cho Windows](https://github.com/BoolTS/llm-tunnel-releases/releases/latest/download/win-x64-BoolTunnel-Setup.zip)** · **[⬇ Tải cho Mac](https://github.com/BoolTS/llm-tunnel-releases/releases/latest/download/macos-arm64-BoolTunnel.dmg)**

**Yêu cầu:** Windows 11 64-bit (x64) hoặc máy Mac chip Apple (M1 trở lên), [Ollama](https://ollama.com/download) đang chạy với ít nhất một model, và tài khoản Bool Tunnel.

**Cài đặt trên Windows**

1. Tải file zip ở trên rồi **giải nén toàn bộ**. Bộ cài cần thư mục `.installer` nằm bên cạnh.
2. Chạy `Bool Tunnel-Setup.exe`.
3. Mở Bool Tunnel và đăng nhập bằng email, Google hoặc GitHub.

App chưa có chữ ký số nên Windows có thể cảnh báo hoặc chặn. Chỉ cài file tải từ repo này.

**Cài đặt trên Mac**

1. Mở file dmg ở trên rồi kéo **Bool Tunnel** vào **Applications**.
2. App chưa ký bằng Apple Developer ID nên macOS có thể chặn hoặc báo app bị hỏng. Khi đó, chạy lệnh này trong Terminal:

   ```bash
   xattr -cr "/Applications/Bool Tunnel.app"
   ```

3. Mở Bool Tunnel và đăng nhập bằng email, Google hoặc GitHub.

**Sử dụng:** khi app báo **Đã kết nối**, chép địa chỉ API ở trang Tổng quan, dán vào ô base URL của ứng dụng tương thích OpenAI và điền API key Bool Tunnel của bạn (hướng dẫn lấy API key sẽ được cập nhật sau). Đóng cửa sổ thì tunnel vẫn chạy dưới khay hệ thống; muốn tắt hẳn, bấm chuột phải vào icon ở khay (trên Mac: bấm vào icon ở thanh menu) rồi chọn **Thoát hoàn toàn**.

**Cập nhật:** khi có bản mới, app sẽ báo. Vào **Cài đặt** và bấm **Cập nhật và khởi động lại**. Bản 0.0.1 không tự cập nhật được, cần cài tay bản mới nhất một lần.

**Gỡ cài đặt:** thoát app ở khay hệ thống, rồi gỡ **Bool Tunnel** trong Cài đặt Windows → Ứng dụng → Ứng dụng đã cài đặt. Trên Mac, chuyển app từ Applications vào Thùng rác.

**Báo lỗi:** tạo [Issue](https://github.com/BoolTS/llm-tunnel-releases/issues). Issue là công khai, đừng đăng mật khẩu hay API key.

---

© 2026 BoolTS. All rights reserved. Free to download and use; redistribution or modification is not permitted, except as allowed by the licenses in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
