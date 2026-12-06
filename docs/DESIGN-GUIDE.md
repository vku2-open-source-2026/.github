<!-- SPDX-FileCopyrightText: 2026 Junctura Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Hướng dẫn bắt đầu thiết kế Junctura

Dùng tài liệu này để viết bản thiết kế đầu tiên cho một ngành, ứng dụng hoặc năng lực. Mặc định bên dưới lấy từ Suite `v0.6.0`. Bắt đầu với một kịch bản đi hết luồng, từ người mở việc đến người nhận kết quả, rồi điền bảng quyết định trước khi chọn API. [Kiến trúc Junctura](ARCHITECTURE.md)

## Chọn điểm mở rộng

| Nhu cầu | Nơi thiết kế | Đầu ra đầu tiên |
| --- | --- | --- |
| Một ngành có loại đơn vị, vai trò, biểu mẫu và quy trình mới | Pack và bộ tích hợp Tầng 3 | Ma trận vai trò và sơ đồ một quy trình liên đơn vị |
| Một nhóm người dùng cần giao diện, quy tắc hoặc bản ghi riêng | Ứng dụng Tầng 3 | Bảng thao tác, quyền, schema và API |
| Một app cần lấy dữ liệu tối thiểu do app khác sở hữu | Hợp đồng năng lực và Provider của app sở hữu | Hợp đồng vào/ra, chủ thể, mục đích và ma trận cấp quyền |
| Một cơ chế kỹ thuật dùng lại ở nhiều ngành | Đề xuất API trung lập ngành ở DX-OS hoặc Workspace, tùy trách nhiệm | Hợp đồng OpenAPI và trường hợp sử dụng ở các ngành liên quan |

Một tính năng có thể cần cả pack lẫn năng lực. Ví dụ, trong Health, workflow chuyển tuyến Workspace định tuyến việc giữa hai đơn vị. Năng lực `referral-summary` trả tóm tắt một phiếu Clinic đã lập khi Hospital có quyền truy cập. [Kịch bản Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md#luồng-chuyển-tuyến-để-demo)

## Thêm một ngành

### Các phần cần có

| Phần | Nội dung cần thiết kế |
| --- | --- |
| Pack Workspace | `pack.json` với định danh, phiên bản, loại đơn vị, nhóm, loại hồ sơ, vai mở, biểu mẫu, vai và quyết định từng bước. `units.json` khai báo đơn vị mẫu. Mỗi quy trình có tệp BPMN. |
| Hợp đồng năng lực | Danh mục trao đổi giữa app. Mỗi năng lực xác định Provider, bên gọi, mục đích, chủ thể, đầu vào, đầu ra và điều kiện ngoại lệ nếu có. Nếu ngành chỉ dùng hồ sơ Workspace, ghi rõ chưa có luồng cần năng lực. |
| Lược đồ và dữ liệu mẫu | Collection, app sở hữu, khóa và trường cần lọc. Bộ dữ liệu tổng hợp đi qua API khi nạp. Kịch bản mẫu có đơn vị gửi, nhận và tài khoản không đủ quyền. |
| Ứng dụng | Liệt kê thao tác dùng Workspace và thao tác cần app ngành. Với mỗi app, nêu vai người dùng, quy tắc sở hữu dữ liệu, năng lực gọi và cung cấp. |
| Tích hợp | Ghim các phiên bản tương thích. Liệt kê cách cài và chọn pack, tạo định danh app, cấu hình origin, nạp dữ liệu và chạy kịch bản. |

[Đặc tả pack v1](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/PACK_FORMAT.md) · [Pack Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/pack/README.md) · [Hợp đồng mẫu](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/contracts/README.md) · [Dữ liệu mẫu Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/seed/README.md)

### Danh sách kiểm

- [ ] Vẽ một luồng gửi, xử lý và phản hồi. Với mỗi bước, ghi đơn vị, vai trò, điều kiện chuyển, trường bắt buộc và dữ liệu bên nhận được xem.
- [ ] Chọn ID bền vững. Khóa workflow phải thỏa cả mẫu ID của pack và chính sách BPMN của Core. Khớp `process/@id` với `workflows[].id`, khớp `userTask` với bước và kiểm mọi đường quyết định thực tế.
- [ ] Kiểm schema, đọc pack và chạy dry-run bằng trình cài Workspace. Cài và chọn pack trên môi trường thử, rồi trỏ `JUNCTURA_PACK_DIR` tới đúng phiên bản và nội dung đã chọn.
- [ ] Nạp mẫu qua API. Chạy luồng cho cả đơn vị gửi và nhận. Kiểm định tuyến bước trả kết quả, trường hợp người ngoài phạm vi bị từ chối, thử lại với cùng khóa và đối soát audit.
- [ ] Ghi cách xác minh pack đang phục vụ, tương thích với phiên bản Workspace nào và cách đổi phiên bản khi hồ sơ cũ còn mở.

[Chính sách workflow Core](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/CORE_API.md) · [Runbook Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/RUNBOOK.md)

## Thêm một ứng dụng Tầng 3

1. Liệt kê mỗi thao tác theo vai. Dùng Workspace API cho hồ sơ liên đơn vị. Dùng Core cho trạng thái và tệp riêng đã được cấp quyền. Nếu cần dữ liệu của app khác, ghi năng lực cần gọi và Provider.
2. Đăng ký định danh backend của app và client web cho đăng nhập OIDC với PKCE. Ghim issuer và origin đúng môi trường. Ghi rõ từng thao tác dùng bearer đăng nhập, bearer ủy quyền hay định danh backend. Kiểm tra quyền tại backend cho mỗi thao tác ghi.
3. Khai báo schema bằng API Core. Chọn chủ sở hữu, phạm vi đơn vị, khóa duy nhất, chỉ mục và cách xử lý ghi đồng thời hoặc thử lại. Tệp dùng API object và bản ghi metadata liên kết. Nạp mẫu qua API khi dựng.
4. Thiết kế giao diện cho thành công, dữ liệu trống, thiếu quyền, thiếu đồng thuận và phụ thuộc không khả dụng. Dữ liệu nhận từ app khác hiện nguồn và thời điểm. Kiểm lỗi phân quyền, cập nhật đồng thời nếu có và dữ liệu vẫn đọc được sau khi tạo lại container.
5. Ghi hướng dẫn dựng, cách đăng ký app, phiên bản hợp đồng và kịch bản kiểm. Nếu thêm API công khai, cập nhật OpenAPI của repo và chạy trình kiểm hợp đồng của repo đó.

[Hướng dẫn dựng app Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/new-app.md) · [OpenAPI Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/contracts/workspace-api.openapi.json) · [API Core](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/CORE_API.md)

## Thêm một năng lực dùng chung

1. Xác định app sở hữu nguồn dữ liệu và app cần kết quả. Viết một thao tác có đầu vào và đầu ra tối thiểu. Chốt bên gọi, mục đích, cách lấy chủ thể, điều kiện đồng thuận và có cần ngoại lệ hay không.
2. Ghi JSON Schema vào/ra trong hợp đồng dùng chung và dựng manifest theo schema DX-OS. Chọn định danh, phiên bản, đường HTTPS, giới hạn thời gian và quyền. Với năng lực Health, thay đổi hợp đồng ở repo Health. Đổi không tương thích thì tăng phiên bản major.
3. Đăng ký app, công bố phiên bản và duyệt grant đúng Provider, consumer và digest trong cùng tenant. Cấu hình runtime C4A, origin HTTPS và PKI cho Provider nội bộ.
4. Provider xác thực bằng định danh backend của mình, đổi vé trước khi xử lý và lấy chủ thể từ context trả về. Kiểm đầu vào thuộc chủ thể và mục đích. Trả dữ liệu tối thiểu đúng schema. Core hiện yêu cầu năng lực thực thi có `sideEffects.kind: "none"` và `preconditions.approval: "none"`.
5. Bên gọi gửi yêu cầu thực thi với khóa idempotency và đọc kết quả theo ID. Kiểm ca được phép, sai mục đích, thiếu hoặc thu hồi đồng thuận, grant hết hạn, vé dùng lại, Provider lỗi và đầu ra sai schema. Kiểm audit và trạng thái lỗi mà người dùng thấy.

[Schema manifest](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/contracts/capability-manifest-v1.schema.json) · [OpenAPI năng lực](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/contracts/capability-api-v1.openapi.json) · [Công bố, grant và thực thi](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/CAPABILITIES.md)

## Ranh giới bắt buộc

- Giữ DX-OS và mã runtime Workspace trung lập ngành. Cấu hình vai, biểu mẫu và quy trình thuộc pack. Quy tắc chuyên ngành thuộc ứng dụng Tầng 3.
- Lưu trạng thái nghiệp vụ bền vững qua Core. Cấm app đọc thẳng CSDL, dùng kho cục bộ cho nghiệp vụ hoặc truy cập tài nguyên của app khác ngoài hợp đồng và quyền chia sẻ.
- Trao đổi giữa app ngành phải qua năng lực do Core điều phối. Dùng vé một lần, xác thực Provider và kiểm grant, đồng thuận theo hợp đồng.
- Giới hạn API quản trị Core cho định danh vận hành được cấp quyền. Giữ thao tác nghiệp vụ trong Workspace hoặc ứng dụng ngành.
- Lấy tenant, quyền, đơn vị và chủ thể từ nguồn đã xác minh. Dùng dữ liệu tổng hợp cho fixture và demo. Bí mật đi qua cấu hình riêng và cơ chế quản lý bí mật.

[Mô hình ba tầng](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/TIER_MODEL.md) · [Bảo mật DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/SECURITY.md)

## Việc cần quyết trước khi thiết kế

| Việc cần quyết | Mặc định hiện tại | Cần ghi trong thiết kế |
| --- | --- | --- |
| Xử lý việc liên đơn vị ở đâu | Workspace theo pack, Core giữ workflow execution | Đơn vị gửi/nhận, người mở, vai xử lý và tuyến phản hồi |
| Gói ngành và phiên bản | Pack v1, một bản hoạt động mỗi app Workspace. Pack đi cùng Suite là `health@0.2.0`. | ID ổn định, phiên bản, tương thích và cách đổi pack |
| Tính hạn xử lý | `deadlineDays` theo ngày lịch, mỗi ngày 24 giờ, tính UTC | Mốc mở bước và hạn từng bước |
| Sở hữu bản ghi và tệp | App sở hữu, lưu qua API Core, áp phạm vi theo quyền | Collection, chủ sở hữu, chỉ mục, người được đọc và đường lưu tệp |
| Định danh và ủy quyền | Keycloak OIDC. Hồ sơ Workspace dùng same-client. API năng lực dùng thẩm quyền backend cùng tenant. | Client, kiểu bearer và quyền theo từng thao tác |
| Dữ liệu đưa sang app khác | Schema tối thiểu, grant đúng phiên bản và digest, vé một lần | Provider, consumer, đầu vào/ra, thời hạn và quyền |
| Chủ thể và đồng thuận | Với luồng Health mô tả ở đây, đồng thuận theo app nhận, năng lực và mục đích | Cách xác định chủ thể, cách thu hồi và cách hiển thị từ chối |
| Truy cập ngoại lệ | Chỉ khi hợp đồng cho phép, kèm lý do, audit và hậu kiểm | Trường hợp nghiệp vụ, người hậu kiểm và sự kiện cần theo dõi |
| Bật và công bố Provider | C4A tắt mặc định ở Core. Provider nội bộ dùng HTTPS và CA được cấu hình. | Origin, mạng, chứng chỉ, cách kiểm quyền và sự khả dụng |
| Nghiệm thu | Chạy với dữ liệu tổng hợp và ghi riêng bước đạt, lỗi, bỏ qua | Ca thành công, ca bị chặn, kiểm lưu bền và bằng chứng audit |

[Định dạng pack](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/PACK_FORMAT.md) · [API Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/API.md) · [Thực thi năng lực](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/CAPABILITIES.md) · [Biên bản Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE-ACCEPTANCE.md)

## Câu hỏi còn mở

| Câu hỏi | Trạng thái được ghi trong repo |
| --- | --- |
| Nếu một ngành cần tính hạn theo lịch làm việc, pack sẽ biểu diễn lịch và ngày nghỉ thế nào? | Đặc tả hiện tính ngày lịch và dành quy ước khác cho phiên bản định dạng sau. [Hạn xử lý trong pack v1](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/PACK_FORMAT.md#hạn-xử-lý) |
| Bảng tin cũ sẽ chuyển sang mô hình same-client thế nào? | Workspace ghi việc chuyển từ `bang-tin` sang `ws_notices` phụ thuộc chính sách quyền đọc của DX-OS và cần kiểm trên stack thật. [Khoảng trống DX-OS trong API Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/API.md#khoảng-trống-dx-os) |
| Đơn vị vận hành sẽ đặt chính sách lưu giữ, phong tỏa và xóa dữ liệu thế nào, và có cần neo audit ở hệ thống độc lập không? | DX-OS giao chính sách dữ liệu cho đơn vị vận hành và ghi nhận chưa có nơi nhận audit độc lập hoặc neo đầu chuỗi ngoài CSDL. [Giới hạn bảo mật DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/SECURITY.md#limitations) |
| Nếu cần nhiều tiến trình Core, lần gọi đang chạy sẽ giữ thẩm quyền và được phục hồi thế nào? | Quyền thực thi ngắn hạn hiện gắn với một tiến trình Core. Runtime chưa hỗ trợ định tuyến HA, tự làm mới hoặc tiếp tục tự động sau khởi động lại. [Giới hạn thực thi năng lực](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/CAPABILITIES.md#limitations) |
