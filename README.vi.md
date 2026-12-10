# DAWN CLEANER — SYSTEM CONTROL CENTER

**Classic Pixel Edition · Windows x64 · v0.1.0**

[![Release](https://img.shields.io/badge/release-v0.1.0-263C78)](https://github.com/aiod2vn/DAWN-CLEANER-RELEASES/releases/tag/v0.1.0) ![Platform](https://img.shields.io/badge/platform-Windows%20x64-537BA8) ![Stack](https://img.shields.io/badge/stack-Rust%20%2B%20Tauri%202-555555)

[Download / Tải bộ cài](https://github.com/aiod2vn/DAWN-CLEANER-RELEASES/releases/download/v0.1.0/DAWN-CLEANER_0.1.0_x64-setup.exe) · [Releases](https://github.com/aiod2vn/DAWN-CLEANER-RELEASES/releases) · [Issues](https://github.com/aiod2vn/DAWN-CLEANER-RELEASES/issues)

## Giới thiệu

DAWN CLEANER là ứng dụng phân tích lưu trữ, bảo trì và giám sát hệ thống Windows theo hướng xử lý cục bộ. Giao diện Classic Pixel kết hợp phong cách desktop cổ điển với backend Rust và Tauri 2. Dự án ưu tiên sự đồng ý của người dùng, kết quả có thể kiểm tra, giới hạn tài nguyên và khả năng hoàn tác khi có thể. Các công cụ cục bộ hiện tại không yêu cầu tài khoản.

## Phiên bản và trạng thái thực tế

Bản NSIS v0.1.0 có chữ ký được phát hành ngày 10/12/2026. Người phát triển báo cáo nghiệm thu Production 8/8 và kiểm tra phiên bản mới nhất thành công ngay trong ứng dụng. Bộ cài khoảng 3,33 MiB, chưa tính runtime cần thiết. Đây là kết quả trên một máy phát triển, không phải cam kết tương thích mọi máy. Chưa nghiệm thu nâng cấp thực tế lên phiên bản mới hơn.

| Chức năng | Phạm vi hiện tại |
|---|---|
| Thông tin hệ thống | CPU, RAM, GPU, BIOS, bo mạch chủ, ổ đĩa cố định, uptime và tiến trình |
| Giám sát trực tiếp | Lấy mẫu CPU/RAM tổng bằng Windows API và lịch sử ngắn |
| Phân tích ổ đĩa | Duyệt thư mục chỉ đọc, tìm file lớn và thư mục trống; hỗ trợ hủy |
| Smart Cleaner | Xem trước file tạm/cache được hỗ trợ đủ tuổi; chuyển cách ly thay vì xóa ngay |
| Cách ly | Liệt kê, khôi phục không ghi đè hoặc xác nhận xóa vĩnh viễn từng mục |
| Developer và AI Storage | Thống kê chỉ đọc các vị trí cache mặc định được hỗ trợ |
| Tìm file trùng | So sánh SHA-256 có giới hạn; không tự xóa |
| Trung tâm tác vụ | Theo dõi vòng đời tác vụ frontend và lịch sử phiên; chưa có % backend toàn diện |
| Trung tâm cập nhật | Nền tảng Tauri Updater có chữ ký, kiểm tra phiên bản thành công |
| Giao diện | Classic Pixel, sáng/tối, Việt/Anh, tùy chỉnh con trỏ Pixel |

Danh mục tổng có 120 nhóm chức năng dự kiến và 166 repository ứng viên. Đây là phạm vi thiết kế, không phải số công cụ đã hoạt động. Bootstrap hiện chưa ghi nhận module bên ngoài đã xác minh.

## Cài đặt và sử dụng

1. Tải bộ cài NSIS x64 từ liên kết trên. Không tải khóa ký hoặc bộ cài đóng gói lại không rõ nguồn.
2. Đóng bản DEV đang chạy, mở bộ cài và làm theo hướng dẫn Windows. Cần WebView2 Runtime.
3. Khởi chạy DAWN CLEANER từ shortcut đã cài. Xem thông tin hệ thống và ưu tiên quét chỉ đọc.
4. Trong Smart Cleaner, xem kỹ đường dẫn, chỉ chọn file có thể bỏ. Cách ly cùng ổ đĩa chưa giải phóng dung lượng vật lý. Khôi phục nếu cần; xóa vĩnh viễn không thể hoàn tác.
5. Mở Cài đặt → Trung tâm cập nhật → Kiểm tra cập nhật. Không cập nhật khi đang quét hoặc dọn dẹp. Khóa cập nhật tự động khi có tác vụ vẫn đang dự kiến.

SmartScreen có thể cảnh báo vì chữ ký Tauri Updater không phải chứng chỉ Authenticode của Windows. Xác minh nguồn tải thay vì tắt bảo vệ hệ thống.

## Yêu cầu hệ thống

- Mục tiêu Windows 10/11 x64; máy phát triển đã thử Windows 10 Pro build 19045, Intel i5-4460, RAM khoảng 8 GB.
- Microsoft Edge WebView2 Runtime và đủ dung lượng cho bộ cài, quét, cách ly.
- Internet để kiểm tra cập nhật; công cụ phân tích cục bộ không cần tài khoản cloud.
- Phát triển: Git, Node.js/npm, Rust stable MSVC, Visual Studio C++ Build Tools, Windows SDK. GitHub CLI chỉ cần khi phát hành.
- Tương thích Windows 11, RAM tối thiểu và mục tiêu hiệu năng còn cần kiểm thử; không coi mục tiêu là số đo thực tế.

## Kiến trúc và cấu trúc mã nguồn

```text
apps/desktop/             React 19, TypeScript, Vite, giao diện Pixel
  src/components/         Giám sát, dọn dẹp, tác vụ, cập nhật
  src/lib/                IPC và vòng đời tác vụ frontend
  src-tauri/              Lệnh Tauri, quét, cleaner, core tools
crates/core-types/        Kiểu dữ liệu và danh mục chức năng
crates/app-policy/        Chính sách an toàn mặc định
crates/windows-native/    Windows API native được cô lập
.github/workflows/        Cấu hình CI Windows
prompts/                  Hướng dẫn phát triển theo phase
```

Frontend gọi lệnh IPC Tauri cụ thể; thao tác filesystem và thu thập thông tin dạng blocking được chuyển sang worker nền. Windows API cung cấp các bộ đếm được hỗ trợ; CIM vẫn dùng cho inventory. SQLite, lịch sử tác vụ lâu dài, trình cài module đã xác minh và bộ điều phối backend toàn cục chưa phát hành trong v0.1.0.

## Biên dịch từ mã nguồn (dành cho người phát triển)

Chạy CMD Windows trong bản mã nguồn riêng. Repository công khai chỉ phân phối bộ cài, không chứa toàn bộ mã nguồn.

```cmd
cd /d "E:\DAWN-CLEANER\DAWN-CLEANER-MASTER-KIT\apps\desktop"
npm.cmd ci
npm.cmd run typecheck
npm.cmd run lint
npm.cmd run build
npm.cmd run tauri -- dev
```

Tại thư mục gốc workspace chạy `cargo test --workspace`. Giữ Cargo jobs ở 2 với RAM 8 GB, giảm xuống 1 nếu thiếu RAM. Dùng `npm.cmd` thay vì đổi ExecutionPolicy. Đặt cache build trên ổ đủ dung lượng.

## Phát hành có chữ ký và cập nhật

Ứng dụng kiểm tra `https://github.com/aiod2vn/DAWN-CLEANER-RELEASES/releases/latest/download/latest.json`. Manifest chứa phiên bản, ghi chú, ngày phát hành UTC, URL và chữ ký cho `windows-x86_64`. Tauri dùng khóa công khai nhúng trong ứng dụng để xác minh gói cập nhật.

Quy trình bảo trì: đồng bộ phiên bản package.json, Cargo.toml và tauri.conf.json; chạy kiểm thử; build NSIS với `createUpdaterArtifacts: true` và khóa Production qua biến môi trường tạm; kiểm tra EXE/SIG; nghiệm thu bộ cài; tạo manifest; phát hành ba file tương ứng; thử nâng cấp từ bản trước. Không commit khóa riêng, mật khẩu hoặc token. Sao lưu khóa Production an toàn, không tùy tiện thay khóa sau khi phân phối. Rollback toàn diện và kiểm thử nâng cấp đầu cuối còn chờ nghiệm thu.

## An toàn và giới hạn

Luôn xem trước khi thay đổi file. Cleaner hiện giới hạn trong các thư mục cache/temp hỗ trợ và bỏ qua reparse point phát hiện được. Không phải công cụ dọn registry đại trà, tắt bảo mật hoặc xóa file hệ thống tùy ý. Đóng ứng dụng đang sử dụng cache mục tiêu. Sao lưu dữ liệu quan trọng; cách ly không thay thế bản sao lưu. File bị khóa, quyền truy cập và thay đổi đường dẫn đồng thời có thể cản trở thao tác an toàn. Không xóa vĩnh viễn dữ liệu không thể thay thế. Báo lỗi bất thường trước khi thử lại. Khi không biết tổng khối lượng, hiển thị tiến trình không xác định thay vì tạo % giả.

## Lộ trình

| Phiên bản | Phạm vi dự kiến |
|---|---|
| v0.1.1 | Tải/cài module xác minh, SHA-256, SQLite, tiến trình backend, lịch sử tác vụ, khám phá repository, khôi phục, bảo vệ cập nhật, tự động phát hành |
| v0.2.0 | System Control Center: quản trị, chẩn đoán, sửa chữa, mạng và bảo mật có kiểm soát rủi ro |
| v1.0.0 | Nghiệm thu Ultimate: mở rộng chức năng, rollback, SDK, tương thích, bảo mật, benchmark và đóng gói |

Lộ trình là mục tiêu phát triển; chỉ công bố chức năng hoạt động sau khi triển khai và nghiệm thu.

## Xử lý lỗi và hỗ trợ

- Lỗi cài đặt/khởi chạy: kiểm tra WebView2, phiên bản Windows và ghi lại lỗi chính xác.
- Lỗi cập nhật: kiểm tra HTTPS và manifest; không bỏ qua xác minh chữ ký.
- Lỗi quét: kiểm tra quyền, file bị khóa và dung lượng; hủy khi cần.
- Lỗi build: kiểm tra MSVC, SDK, Rust, npm; giữ lại lỗi biên dịch đầu tiên.
- Báo lỗi kèm phiên bản app, build Windows, bước tái hiện, kết quả mong muốn/thực tế và log đã che thông tin nhạy cảm. Không gửi khóa riêng, token hoặc danh sách file cá nhân.

## Quản trị dự án

Người phát triển tham khảo `MASTER_SPEC.md`, `ARCHITECTURE.md`, `SECURITY_MODEL.md`, `ROLLBACK_POLICY.md`, `MODULE_SECURITY.md`, `DOWNLOAD_POLICY.md`, `TEST_PLAN.md`, `ACCEPTANCE_CRITERIA.md`, `PROJECT_STATE.md` và `AGENTS.md`. Tài liệu phase cũ có thể chưa theo kịp bản phát hành. Báo cáo tiến độ dựa trên bằng chứng nghiệm thu, không dựa trên số mục danh mục.

README này không tuyên bố giấy phép mã nguồn mở. Việc công khai bộ cài không tự động cấp quyền phân phối lại mã nguồn. Thành phần bên thứ ba tuân theo giấy phép riêng. Cần xác lập giấy phép phân phối và thông báo bản quyền đầy đủ trước khi mở rộng phân phối.
