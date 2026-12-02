# VTC Custom Behaviour

Gom `Update` / `FixedUpdate` / `LateUpdate` của hàng nghìn MonoBehaviour về **một** vòng
lặp tập trung, bỏ chi phí gọi message của Unity trên từng object.

## Cài đặt

Unity ▸ **Window ▸ Package Manager ▸ + ▸ Add package from git URL**:

```
https://github.com/vtcong2299/VTC_CustomBehavior.git
```

> **Phụ thuộc [VTC Singleton](https://github.com/vtcong2299/VTC_Singleton)** — **package tự
> cài giúp bạn**, không cần làm gì thêm. Xem mục cuối nếu muốn hiểu cách nó hoạt động.

## Cập nhật

Mỗi lần mở Unity Editor, package kiểm tra tất cả các package `com.vtcong.*` đang cài qua git URL:

- Bản thấp hơn 1.1.0 được tự nâng lên bản mới nhất, không cần thao tác.
- Có bản mới hơn trên GitHub thì hiện hộp thoại: **Cập nhật**, **Để sau** (hỏi lại lần mở sau) hoặc **Bỏ qua bản này**.
- Cài bằng git URL **không gắn tag** (`...git`, không phải `...git#v1.1.0`). URL có tag thì nút
  **Update** của Package Manager chỉ tải lại đúng tag đó. Project đang ghim tag sẽ được bỏ tag khi
  bấm **Cập nhật** trong hộp thoại trên.

Không chạy trong batchmode (CI). Mất mạng thì bỏ qua, không báo lỗi.

## Dùng

Kế thừa `CustomBehaviour` và implement vòng lặp bạn cần:

```csharp
public class Rotator : CustomBehaviour, IUpdateBehaviour
{
    [SerializeField] private Vector3 degreesPerSecond = new(0f, 90f, 0f);

    public void OnBehaviourUpdate(float dt)
    {
        transform.Rotate(degreesPerSecond * dt, Space.Self);
    }
}
```

Đăng ký và huỷ đăng ký là tự động. **Không** tự viết `OnEnable` / `Start` / `OnDisable` trong
lớp con: Unity sẽ chỉ gọi hàm của lớp con và object không bao giờ được đăng ký. Override
`OnBehaviourEnable` / `OnBehaviourStart` / `OnBehaviourDisable` thay thế. Nếu lỡ viết, compiler
báo cảnh báo CS0108 và Console của Editor báo lỗi ghi rõ tên class sau mỗi lần biên dịch.

| Interface | Vòng lặp |
|---|---|
| `IUpdateBehaviour` | `OnBehaviourUpdate(float dt)` |
| `IFixedUpdateBehaviour` | `OnBehaviourFixedUpdate(float dt)` |
| `ILateUpdateBehaviour` | `OnBehaviourLateUpdate(float dt)` |

## Thứ tự chạy

Trong mỗi vòng lặp, behaviour chạy theo `[DefaultExecutionOrder]` tăng dần, cùng mức thì theo
thứ tự đăng ký. Huỷ đăng ký không làm xáo thứ tự các behaviour còn lại.

```csharp
[DefaultExecutionOrder(-100)]   // chạy trước mọi behaviour mức mặc định 0
public class InputReader : CustomBehaviour, IUpdateBehaviour { ... }
```

Attribute không kế thừa sang lớp con (giống cách Unity xử lý), nên mỗi class tự khai báo.
Bật lại một behaviour đã tắt thì nó xếp cuối mức ưu tiên của nó.

## BehaviourManager

Nên đặt sẵn một `BehaviourManager` trong scene đầu tiên. Manager luôn là DontDestroyOnLoad: nếu nằm
dưới một object khác, nó được tách ra root trước, nên đặt nó trên một GameObject riêng. Scene sau có
`BehaviourManager` riêng thì bản đó bị hủy, bản đầu tiên vẫn chạy. Nếu chưa có manager nào, behaviour
đầu tiên được bật sẽ tự tạo một `[BehaviourManager]` và Console báo một cảnh báo.

## Examples

Sample **Examples** có các behaviour mẫu và `BehaviourRegressionTests` — import qua
Package Manager (xem mục cuối), chạy scene rồi xem kết quả hiện trên màn hình.

## Dependency được cài tự động thế nào

Unity Package Manager **không** phân giải được git URL khai báo trong trường
`dependencies` của `package.json` — chỉ `manifest.json` của project mới nhận git URL.

Nên mỗi package `com.vtcong.*` khai báo phụ thuộc trong trường riêng `vtcongDependencies`
của `package.json` (tên package, git URL, tên assembly runtime), và kèm một assembly Editor nhỏ
(`*.bootstrap`) chạy lúc editor khởi động. `VtcongDependencyInstaller` trong đó đọc trường này
ở mọi package `com.vtcong.*` đã cài, rồi gọi `Client.AddAndRemove` một lần cho các package còn
thiếu. Phụ thuộc bắc cầu được cài ở lần reload tiếp theo. Assembly bootstrap cố ý không tham
chiếu tới assembly nào khác, để khi đang thiếu phụ thuộc nó vẫn biên dịch được và chạy để sửa.

Khi phụ thuộc còn thiếu, Unity tạm bỏ qua assembly runtime và editor của package (không báo lỗi
biên dịch): asmdef khai báo `versionDefines` theo tên package phụ thuộc và chỉ biên dịch khi có
`VTC_HAS_SINGLETON`. Nhờ vậy editor vẫn nạp lại được, bootstrap chạy và cài phụ thuộc; cài xong
package biên dịch đầy đủ. Nếu thiếu bước này, lỗi biên dịch sẽ chặn bootstrap chạy.

Phụ thuộc phải được cài **dưới dạng package** (git URL, hoặc thư mục trong `Packages/`). Nếu bạn
chép VTC Singleton thẳng vào `Assets/`, bootstrap không cài trùng nhưng package này cũng không
được biên dịch; khi đó thêm `VTC_HAS_SINGLETON` vào **Project Settings ▸ Player ▸ Scripting Define
Symbols**.

Muốn khai báo tay thì thêm vào `Packages/manifest.json`:

```json
{
  "dependencies": {
    "com.vtcong.singleton": "https://github.com/vtcong2299/VTC_Singleton.git",
    "com.vtcong.custombehaviour": "https://github.com/vtcong2299/VTC_CustomBehavior.git"
  }
}
```

## Mở scene sample

Sample **không** được import sẵn. Vào **Window ▸ Package Manager ▸ VTC Custom Behaviour ▸ Samples ▸ Import**.

Unity copy sample vào `Assets/Samples/VTC Custom Behaviour/<version>/Examples/`, từ đó mở scene bình thường.

> **Vì sao phải import?** Package cài qua git URL nằm trong `Library/PackageCache` và ở
> chế độ read-only. Unity **cấm mở scene nằm trong package read-only** — báo
> *"It is not allowed to open a scene in a read-only package"*. Cơ chế Samples của UPM
> sinh ra chính để giải quyết việc này: nó copy sample sang `Assets/` nơi file ghi được.
