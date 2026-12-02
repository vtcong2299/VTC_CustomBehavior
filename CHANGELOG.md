# Changelog

Tất cả thay đổi đáng chú ý của VTC Custom Behaviour được ghi ở đây.
Định dạng theo [Keep a Changelog](https://keepachangelog.com/vi/1.1.0/),
đánh số theo [Semantic Versioning](https://semver.org/lang/vi/).

## [1.4.0] - 2026-12-02

### Changed
- `BehaviourManager` luôn là DontDestroyOnLoad (tách ra root nếu đang có parent). Trước đó manager đặt
  trong scene bị hủy khi đổi scene và behaviour trên object DontDestroyOnLoad ngừng Update.

## [1.3.2] - 2026-12-02

### Fixed
- Cài bằng git URL vào project chưa có VTC Singleton thì Singleton được tự cài. Trước đây lỗi biên
  dịch do thiếu Singleton chặn editor nạp lại, nên bộ tự cài không bao giờ chạy. Assembly runtime
  và editor giờ chỉ biên dịch khi đã có package `com.vtcong.singleton`.

## [1.3.1] - 2026-12-02

### Fixed
- Bộ tự cập nhật lấy git URL từ chính package đã cài thay cho danh sách ghi cứng, nên nhận ra mọi
  package `com.vtcong.*` cài qua GitHub, kể cả package mới như VTC UI.

## [1.3.0] - 2026-12-02

### Changed
- `VtcongDependencyInstaller` trong Bootstrap: mỗi lần mở Editor đọc trường `vtcongDependencies`
  trong `package.json` của mọi package `com.vtcong.*` đã cài và tự cài package phụ thuộc còn thiếu
  qua git URL. Bỏ qua package đã nằm sẵn trong `Assets/`.
- Bộ tự cập nhật biết thêm VTC Extensions, VTC Event, VTC FSM và VTC Weighted Randomizer.
- Bỏ `CustomBehaviourDependencyInstaller`. VTC Singleton giờ được khai báo trong `vtcongDependencies`.

## [1.2.1] - 2026-10-26

### Fixed
- Bộ tự cập nhật nâng bản cũ bằng git URL không gắn tag. Trước đó URL bị ghim `#v1.1.0` nên nút
  Update của Package Manager chỉ tải lại đúng bản 1.1.0.
- Bộ tự cập nhật không còn nhận nhầm `package.json` cũ trong cache của GitHub ngay sau khi phát hành.

## [1.2.0] - 2026-10-26

### Added
- Ưu tiên chạy qua `[DefaultExecutionOrder]`: thứ tự tăng dần, cùng mức thì theo thứ tự đăng ký.
- Scene không có `BehaviourManager` thì tự tạo một bản DontDestroyOnLoad và báo cảnh báo.
- Editor báo lỗi khi lớp con tự khai báo `OnEnable` / `Start` / `OnDisable`.
- Ba test hồi quy mới trong sample: giữ thứ tự khi xoá, ưu tiên, tự tạo manager.

### Changed
- `OnEnable` / `Start` / `OnDisable` của `CustomBehaviour` chuyển từ `private` sang `protected`,
  để lớp con khai báo đè bị compiler cảnh báo CS0108.
- Huỷ đăng ký không còn xáo thứ tự các behaviour còn lại.

## [1.1.0] - 2026-10-26

### Added
- Tự kiểm tra cập nhật mỗi lần mở Editor cho mọi package `com.vtcong.*` cài qua git URL.
  Bản thấp hơn 1.1.0 được tự nâng lên 1.1.0; bản mới hơn thì hỏi người dùng trước khi cập nhật.

## [1.0.2] - 2026-10-26

### Fixed
- Tạo GUID mới cho toàn bộ file `.meta` của package.
  GUID cũ trùng với bản code gốc, nên ở project đã có sẵn bản đó Unity bỏ qua asset của package
  ("conflicts with ... The asset will be ignored") và các class trong package bị mất.

## [1.0.1] - 2026-09-21

### Fixed
- Chuyển thư mục sample sang `Samples~` và khai báo trong `package.json`.
  Trước đó scene sample nằm thẳng trong package nên Unity từ chối mở với thông báo
  "It is not allowed to open a scene in a read-only package" khi cài qua git URL.
  Giờ import sample qua Package Manager, Unity copy sang `Assets/Samples/` nên mở được.

## [1.0.0] - 2026-09-21

### Added
- Phát hành đầu tiên dưới dạng package UPM độc lập.
