<!-- SPDX-FileCopyrightText: 2026 Junctura Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Kiến trúc Junctura

Tài liệu lấy Junctura Suite `v0.6.0` làm mốc để mô tả hợp đồng, trạng thái dữ liệu và triển khai. Hai điểm mở rộng chính là pack cho quy trình liên đơn vị và hợp đồng năng lực cho trao đổi giữa ứng dụng. [Tổng quan tổ chức](../profile/README.md) · [Manifest Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/suite.json)

## Thành phần và ranh giới

| Thành phần | Trách nhiệm và ranh giới | Điểm mở rộng |
| --- | --- | --- |
| DX-OS (Tầng 1) | Nền tảng không giao diện nghiệp vụ. Gateway công bố API, Core áp định danh, quyền tài nguyên, quy trình, đồng thuận và audit. Các dịch vụ dữ liệu, tệp, tìm kiếm, quy trình và bí mật chạy phía sau. | API và cơ chế trung lập ngành dùng lại được. |
| Workspace (Tầng 2) | Không gian làm việc theo đơn vị và vai. Backend dùng cấu hình pack để xác định loại hồ sơ, biểu mẫu, bước, tuyến xử lý và quyết định được phép. Core giữ execution và tài nguyên bền vững. | Pack v1 và API Workspace dành cho ứng dụng Tầng 3. |
| Health và ứng dụng ngành (Tầng 3) | Health cung cấp cấu hình ngành, hợp đồng năng lực, dữ liệu mẫu và thư viện giao diện. Mỗi ứng dụng sở hữu quy tắc, giao diện, schema và bản ghi nghiệp vụ của mình. | Thêm pack, ứng dụng hoặc năng lực độc lập. |
| Console | Ứng dụng quản trị đóng gói cùng DX-OS. Gọi Gateway để xem nền tảng, duyệt quyền truy cập và đối soát theo vai. Core chạy được khi bỏ profile Console. | Tác vụ quản trị nền tảng qua API hiện có. |
| Provider | Điểm cuối HTTPS của ứng dụng cung cấp năng lực. Core điều phối yêu cầu đến đúng origin đã duyệt. Provider đổi vé và thực thi hợp đồng với quyền của app cung cấp. | Năng lực có manifest, phiên bản, schema và chính sách chia sẻ rõ ràng. |

Workspace và ứng dụng ngành đi qua Gateway khi dùng DX-OS. Ứng dụng ngành có thể gọi hợp đồng công khai của Workspace khi tham gia quy trình liên đơn vị. Trao đổi nghiệp vụ giữa hai ứng dụng ngành phải qua Core. Tầng 1 và Tầng 2 nhận cấu hình ngành từ bên ngoài mã runtime. [Mô hình ba tầng](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/TIER_MODEL.md) · [Kiến trúc DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/ARCHITECTURE.md)

## Hợp đồng giữa các tầng

| Hợp đồng | Bên dùng | Những gì hợp đồng chốt |
| --- | --- | --- |
| [OpenAPI nền tảng](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/contracts/foundation-api.openapi.json) | Workspace, ứng dụng, Console | Định danh, Directory, bản ghi, tệp, workflow, tìm kiếm, audit và các thao tác nền tảng. Đọc quyền và kiểu bearer theo từng route. |
| [OpenAPI năng lực](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/contracts/capability-api-v1.openapi.json) và [schema manifest](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/contracts/capability-manifest-v1.schema.json) | App tiêu thụ, app cung cấp, người phê duyệt | Đăng ký, công bố phiên bản, tìm năng lực, grant, thực thi và đổi vé. Manifest công bố được ghim bằng ID, phiên bản và digest. |
| [OpenAPI Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/contracts/workspace-api.openapi.json) | Ứng dụng Tầng 3 | Hồ sơ, việc, tệp biểu mẫu, tài liệu đơn vị, bảng tin và danh bạ. Các route hồ sơ dùng chế độ same-client. Các route nội bộ của cổng được phân biệt trong [tài liệu API](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/API.md). |
| [Định dạng pack v1](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/PACK_FORMAT.md) | Người thiết kế ngành, Workspace, người vận hành | `pack.json` khai báo loại đơn vị, nhóm, loại hồ sơ, biểu mẫu và các bước. `units.json` chứa đơn vị mẫu. Tệp BPMN mô tả luồng và phải khớp khóa, vai trò, bước và quyết định của manifest. |
| [Hợp đồng năng lực Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/contracts/README.md) | Ứng dụng Health | App cung cấp, app được gọi, mục đích, chính sách cấp cứu và schema vào/ra của từng năng lực. App có thể dùng `@junctura/health-contracts` để kiểm dữ liệu và context. |

Backend dùng SDK `@junctura/server-client` khi phù hợp. Workspace xác minh phiên người dùng. Với hồ sơ same-client, backend đổi token đăng nhập qua `POST /v1/token-exchange` để gọi API được ủy quyền. Một số thao tác như liệt kê, nhận và hoàn tất việc dùng bearer đăng nhập. Bản ghi do app sở hữu có thể dùng định danh backend sau khi backend xác minh phạm vi của người dùng. Token ủy quyền này phục vụ API theo người dùng và khác vé một lần dành riêng cho Provider. [Định danh và chuyển tiếp quyền Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/API.md)

### Vòng đời pack

Workspace kiểm chéo manifest, đơn vị mẫu và BPMN trước khi cài. Người vận hành kiểm bằng dry-run, cài Directory và định nghĩa BPMN, rồi chọn phiên bản đã cài có mã băm trùng thư mục sẽ gắn. `ws_packs` ghi trạng thái và mã băm bản cài. `ws_pack_selections` giữ lựa chọn hoạt động của app Workspace. Chế độ same-client cần bản đã chọn khớp `JUNCTURA_PACK_DIR`. Khi thay pack, gắn đúng thư mục chỉ đọc và tải lại backend. Gỡ một bản đã thôi hoạt động giữ định nghĩa và bản ghi mà hồ sơ cũ còn dùng. [Định dạng và vòng đời pack](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/PACK_FORMAT.md) · [Runbook cài và kích hoạt](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/RUNBOOK.md) · [Pack Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/pack/README.md)

## Mô hình dữ liệu

| Dữ liệu | Nguồn có thẩm quyền | Cách sử dụng |
| --- | --- | --- |
| Người dùng, tenant, đơn vị, nhóm, ứng dụng | Keycloak, Directory và bản ghi enrollment của DX-OS | Tenant và định danh app được suy từ token và enrollment đã kiểm. Phạm vi tài nguyên phụ thuộc app sở hữu, đơn vị và quyền tham gia theo từng API. |
| Bản ghi nghiệp vụ | PostgreSQL sau API `/v2/data` và `/v2/data-schemas` của Core | Mỗi app định nghĩa collection và chỉ mục của mình. Core kiểm quyền sở hữu và chia sẻ. Dùng `Idempotency-Key` hoặc `If-Match` theo hợp đồng khi tạo hoặc cập nhật. |
| Hồ sơ Workspace cùng client | Workflow execution của DX-OS, với Flowable xử lý trạng thái việc | Bên gửi và nhận đọc cùng `caseId` và execution theo quyền tham gia. Ghi chú và metadata tệp ở `ws_case_notes`, `ws_case_files` và dùng định danh execution để gắn vào hồ sơ. |
| Byte tệp | SeaweedFS qua `/v2/objects` | Core kiểm phiên bản đã phát hành và quyền trên tài nguyên. Workspace lưu tên và metadata nghiệp vụ ở bản ghi liên kết. |
| Tìm kiếm | Typesense lập chỉ mục các trường và tệp được hỗ trợ | Kết quả trỏ về nguồn. Workspace dùng danh sách execution theo quyền tham gia để tìm hồ sơ, kiểm lại phạm vi khi trả kết quả tin và tài liệu. |
| Grant, đồng thuận, audit | Dữ liệu được Core bảo vệ trong PostgreSQL | Quyền chia sẻ, đồng thuận và lịch sử thuộc Core. MyHealth đọc thông tin của đúng người đăng nhập. |
| Bí mật tích hợp | OpenBao KV v2 | Core chọn đường dẫn theo tenant và ứng dụng đã xác minh. |
| Dữ liệu giả lập | Gói ngành và trình nạp demo | Nạp bản ghi mẫu vào Core qua API. Mount chỉ đọc cung cấp cấu hình và dữ liệu dựng demo. |

[Mô hình quyền tài nguyên](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/ARCHITECTURE.md) · [Nguồn dữ liệu Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/API.md) · [Dựng và nạp giả lập](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md)

## Mô hình tin cậy

1. **Xác thực và phân quyền.** Gateway chuyển đường định danh tới Keycloak và bảo vệ API Core. Core kiểm token OIDC, tenant, enrollment và quyền theo tài nguyên. Workspace kiểm thêm đơn vị, vai trò, tư cách tham gia và chính sách của từng thao tác. Các dịch vụ tin cậy phía sau áp vai trò và chính sách dữ liệu riêng. API được cấp quyền của người dùng, backend ứng dụng và quản trị có mục đích khác nhau.
2. **Tin cậy giữa ứng dụng.** Grant đặt quyền `discover` và `invoke` cho cặp Provider và app tiêu thụ cùng tenant, theo phiên bản và digest chính xác. Grant đủ quyền, còn hiệu lực và có phê duyệt độc lập là điều kiện gọi. Quyền tìm năng lực và quyền gọi được xét riêng.
3. **Đồng thuận của chủ thể.** Yêu cầu nêu chủ thể cần đồng thuận phù hợp với bên nhận, năng lực và mục đích. Người bệnh dùng bearer của mình qua MyHealth để liệt kê, cấp, thu hồi đồng thuận và xem truy cập từ `/v1/me/*`. Core kiểm lại đồng thuận khi Provider đổi vé. Công việc đã được phép thực thi có thể hoàn tất sau khi quyền bị thu hồi.
4. **Giới hạn ngoại lệ.** Truy cập cấp cứu theo năng lực có chính sách cho phép, lý do và hậu kiểm. Trust và audit vẫn áp dụng. Provider lấy chủ thể từ context đã đổi vé và kiểm quan hệ giữa đầu vào, mục đích và chủ thể trước khi đọc bản ghi.
5. **Audit và tệp.** Core ghi sự kiện theo tenant. Việc xác minh chuỗi SHA-256 dựa trên các sự kiện đã niêm phong và đầu chuỗi lưu trong CSDL. Tệp mới nằm ở vùng cách ly và chỉ được phát hành qua API khi kết quả quét ClamAV cho thấy tệp sạch. Lỗi máy quét hoặc kết quả nhiễm chặn công bố phiên bản mới.
6. **Bí mật và vận hành.** Bí mật runtime dùng không gian OpenBao theo tenant và app. Quyền truy cập host, CSDL, bản sao lưu và thông tin khôi phục thuộc ranh giới quản trị tin cậy. Sao lưu chuẩn gồm ba CSDL PostgreSQL và kho object, cần dừng ghi để lấy bản sao nhất quán. OpenBao và thông tin khởi tạo, khôi phục cần bảo quản riêng.

Đầu chuỗi audit hiện được giữ cùng cơ sở dữ liệu. Tài liệu bảo mật ghi nhận chưa có nơi nhận audit do bên độc lập kiểm soát hoặc neo đầu chuỗi bên ngoài. Đơn vị vận hành đặt chính sách lưu giữ, phong tỏa và xóa dữ liệu. Xóa qua API có ngữ nghĩa tài nguyên và không bảo đảm xóa vật lý. [Quyền và thực thi năng lực](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/CAPABILITIES.md) · [Bảo mật và giới hạn](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/SECURITY.md) · [Quét tệp, bí mật và khôi phục](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/OPERATIONS.md)

## Luồng dữ liệu

### Gọi và đổi vé

```mermaid
sequenceDiagram
    participant A as Backend app tiêu thụ
    participant D as DX-OS
    participant P as Provider HTTPS
    A->>D: Tìm năng lực và gửi yêu cầu theo ID, phiên bản, digest
    D->>D: Kiểm grant, schema, đồng thuận và ghi audit
    alt Được phép
        D-->>A: Trả executionId
        D->>P: POST invocationId, capability, input và vé
        P->>D: Đổi vé bằng định danh Provider, invocationId và inputDigest
        D->>D: Kiểm lại grant, đồng thuận và tiêu thụ vé
        alt Vé còn hiệu lực
            D-->>P: Trả context đã xác thực
            P->>D: Đọc dữ liệu app được quyền đọc
            P-->>D: Trả output theo hợp đồng
            D->>D: Kiểm schema đầu ra và ghi kết quả
            A->>D: Đọc trạng thái thực thi
            D-->>A: Trả kết quả theo quyền hiện hành
        else Vé hết hạn, bị thu hồi quyền hoặc đã dùng
            D-->>P: active false
            P-->>D: Từ chối yêu cầu
        end
    else Thiếu quyền hoặc đồng thuận
        D-->>A: Từ chối kèm nguyên nhân
    end
```

Vé gắn với lần gọi, Provider và băm đầu vào, có thời hạn tối đa 30 giây và còn bị giới hạn bởi các thời hạn quyền và thực thi. Context đã đổi vé là nguồn chủ thể đã được kiểm, còn Provider chịu trách nhiệm kiểm đầu vào có thuộc chủ thể đó hay không. Lệnh thực thi nhận khóa idempotency và kết quả được đọc qua execution ID. [Thực thi năng lực và đổi vé](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/CAPABILITIES.md#capability-execution) · [Ví dụ triển khai Provider](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/new-app.md)

Luồng trên dùng runtime gọi một năng lực (`C4A_ENABLED`). DX-OS có runtime ghép năng lực riêng (`C4B_ENABLED`) với hợp đồng và giới hạn riêng, trong đó yêu cầu ghép không nhận context. Cả hai tắt mặc định. [Hợp đồng và giới hạn thực thi](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/CAPABILITIES.md)

### Áp dụng trong Suite Y tế

```mermaid
sequenceDiagram
    participant M as MyHealth
    participant D as DX-OS
    participant C as Clinic và Provider
    participant H as Hospital và Provider
    participant P as Pharmacy
    participant I as Insurance
    M->>D: Người bệnh cấp đồng thuận theo app, năng lực và mục đích
    C->>D: Ghi phiếu chuyển tuyến vào bản ghi Clinic
    H->>D: Tra mã phiếu và người bệnh qua referral-summary
    D->>C: Gửi yêu cầu kèm vé dùng một lần
    C->>D: Đổi vé, nhận context đã xác thực
    C-->>D: Trả tóm tắt phiếu theo hợp đồng
    D-->>H: Trả kết quả để đối chiếu và tiếp nhận
    par Xác minh đơn
        P->>D: Gọi prescription-verify với mục đích dispensing
        D->>H: Gửi vé và kiểm khi Hospital đổi vé
        H-->>D: Trả dữ liệu xác minh đơn
    and Kiểm tra dị ứng
        P->>D: Gọi allergy-list với mục đích dispensing
        D->>C: Gửi vé và kiểm khi Clinic đổi vé
        C-->>D: Trả trạng thái dị ứng nếu được phép
    end
    D-->>P: Trả kết quả hoặc trạng thái lỗi từng năng lực
    I->>D: Gọi claim-verify với mục đích claim_review
    D->>H: Gửi vé và kiểm khi Hospital đổi vé
    H-->>D: Trả kết quả khớp và thời điểm kiểm
    D-->>I: Trả kết quả đối chiếu
    M->>D: Người bệnh thu hồi một đồng thuận
    D-->>M: Ghi thu hồi và phục vụ lịch sử truy cập
    H->>D: Gọi lại năng lực dùng đồng thuận đã thu hồi
    D-->>H: Từ chối theo chính sách hiện hành
```

| Luồng | Bên gọi → Provider | Mục đích và dữ liệu | Kết quả nghiệp vụ |
| --- | --- | --- | --- |
| Tra phiếu chuyển tuyến | Hospital → Clinic qua `referral-summary` | `referral_intake`, mã phiếu trong input và người bệnh trong context | Clinic ghi phiếu lên Core. Hospital nhận tóm tắt phiếu để đối chiếu trước khi xác nhận tiếp nhận. |
| Đồng thuận và thu hồi | MyHealth → DX-OS bằng token người bệnh | Quyền theo app nhận, năng lực, mục đích và thời hạn | Người bệnh xem lịch sử. Lượt gọi mới dùng quyền đã thu hồi bị từ chối. |
| Xác minh đơn | Pharmacy gọi song song `prescription-verify` của Hospital và `allergy-list` của Clinic | `dispensing`, mã đơn và chủ thể. Hai năng lực được kiểm quyền riêng. | Pharmacy nhận thông tin đơn và, nếu được phép, trạng thái dị ứng. Ghi nhận phát thuốc là thao tác riêng. |
| Đối chiếu chi phí | Insurance → Hospital qua `claim-verify` | `claim_review`, mã hồ sơ và số tiền | Hospital trả `matches` và `checkedAt`. Insurance lưu kết quả rồi xử lý quyết định giám định riêng. |

Trong hồ sơ **Workspace**, workflow `chuyentuyen` đi từ trạm y tế sang bệnh viện và trả bước phản hồi về trạm. Người gửi mở hồ sơ trực tiếp trong Workspace và hai bên truy cập cùng execution theo vai. **Luồng tra phiếu của Hospital** lấy một bản ghi Clinic qua năng lực với đồng thuận người bệnh. Hai luồng có điểm mở và nguồn dữ liệu riêng. [Kịch bản Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md#luồng-chuyển-tuyến-để-demo) · [Hợp đồng Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/contracts/README.md) · [Màn hình và luồng ứng dụng](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/APPS.md)

## Triển khai

### DX-OS

Gateway Nginx công bố mặc định `127.0.0.1:8080` và đưa API tới `core:8080`. Console tùy chọn công bố `127.0.0.1:3000` và gọi Gateway. Các dịch vụ nền sau đây dùng DNS dịch vụ và cổng nội bộ.

| Mạng | Dịch vụ thành viên và cổng liên quan |
| --- | --- |
| `edge` | `gateway:8080`, `core:8080`, `console:3000` khi bật |
| `identity` | `identity:8080` (Keycloak), `database:5432`, `core`, `gateway` |
| `data` | `data:3000` (PostgREST), `database:5432`, `core`, `data-migrate` |
| `workflow` | `workflow:8080` (Flowable REST), `database:5432`, `core`, `workflow-init` |
| `objects` | `objects:8888` (filer), `objects:9333` (master), `core` |
| `scanner` | `clamav:3310`, `core` |
| `secrets` | `secrets:8200` (OpenBao), `core`, `secrets-init` |
| `searchnet` | `search:8108` (Typesense), `core` |
| `monitoring` và `monitoring-ui` | Prometheus và Grafana khi bật profile giám sát, Core nối mạng `monitoring` |
| `providers` | Mạng nội bộ bổ sung khi dùng overlay Provider. Core và Provider tham gia mạng này, với HTTPS `8443` trong demo Health. |

Compose đánh dấu `identity`, `data`, `workflow`, `objects`, `scanner`, `secrets`, `searchnet` và `monitoring` là mạng nội bộ. PostgreSQL dùng chung tiến trình và tách CSDL, vai trò cho định danh, dữ liệu và quy trình. Các job khởi tạo chạy trên mạng tương ứng. [Compose DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/compose.yaml) · [Cấu hình Gateway](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/infra/nginx/default.conf) · [Overlay Provider](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/compose.providers.yaml)

### Suite, Provider và tên miền

- Compose Suite dựng `workspace`, `workspace-api` và năm app Health từ các checkout. Chúng dùng mạng host để gọi Gateway riêng tại loopback. Workspace Caddy nghe `:5180`, chuyển `/api/*` đến API trên `127.0.0.1:5190` và chuyển `/v1/*`, `/identity/*` đến Gateway, có chặn đường quản trị Keycloak. Clinic, Hospital, MyHealth, Pharmacy và Insurance dùng lần lượt `127.0.0.1:5181` đến `5185`. [Compose Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/compose.suite.yaml) · [Caddyfile Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/Caddyfile)
- Hai điểm cuối demo `clinic.provider.internal:8443` và `hospital.provider.internal:8443` dùng HTTPS. Chúng cần C4A, CA, chứng chỉ và origin allowlist ở Core cùng kết nối mạng phù hợp. Compose Suite mặc định có bảy dịch vụ web và API. Việc gắn Provider vào mạng nội bộ là phần triển khai bổ sung. [Cấu hình Provider Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/demo/README.md) · [Ví dụ Provider Hospital](https://github.com/vku2-open-source-2026/junctura-hospital/blob/v0.6.0/compose.provider-demo.yaml)
- `junctura.studio` là điểm vào Console và các đường dẫn Core công khai được DX-OS mô tả. Caddy hệ thống đặt TLS trước `workspace.junctura.studio`, `clinic.junctura.studio`, `hospital.junctura.studio`, `myhealth.junctura.studio`, `pharmacy.junctura.studio` và `insurance.junctura.studio`, theo ánh xạ cổng ở trên. Đăng nhập từ subdomain cần issuer công khai và origin, redirect URI đã đăng ký. `health.junctura.studio` là trang giới thiệu tĩnh. Repo Health còn có cấu hình cổng Health cũ như một ví dụ riêng. [Điểm vào DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/README.md) · [Triển khai Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/PORTAL.md#triển-khai-trên-subdomain) · [Trang Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/site/README.md)

Biên bản Workspace ngày 30/11/2026 ghi ba bước chuyển tuyến và xác minh chuỗi audit trên pack `health@0.1.0`. Biên bản mức 3 lưu trong bản phát hành ghi các phần đã chạy và các bước cần PKI/C4A, grant hoặc ID ứng dụng đã bỏ qua trong lần ghi nhận. [Nghiệm thu Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/95d198e4d99d5657753d38a3bcc5d5c7feb2a517/evidence/20261130T181036Z/run-health.md) · [Nghiệm thu Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE-ACCEPTANCE.md)

## Quyết định thiết kế đã chốt

| Quyết định | Lý do trong thiết kế | Hệ quả khi mở rộng |
| --- | --- | --- |
| Đưa quy tắc ngành vào pack và ứng dụng | Mỗi ngành đổi quy trình và biểu mẫu độc lập với nền tảng | Thêm ngành bằng gói cấu hình và ứng dụng Tầng 3. |
| Tách duyệt quyền nền tảng và quyết định nghiệp vụ | Người duyệt quyền, người dùng xử lý hồ sơ và người hậu kiểm có trách nhiệm khác nhau | Console duyệt quyền. Workspace và ứng dụng xử lý quyết định trong nghiệp vụ. |
| Một workflow execution chuẩn cho hồ sơ Workspace same-client | Bên gửi và nhận theo dõi cùng định danh, thời hạn và lịch sử. Quyền tham gia được xét trước phân trang. | Dùng execution qua API Workspace, gắn ghi chú và tệp bằng định danh liên kết. |
| Dữ liệu bền vững ở Core, quyền sở hữu theo app | Việc thay container giữ dữ liệu và Core áp cùng ranh giới quyền | Khai báo schema, chỉ mục và API chia sẻ tối thiểu. |
| Phiên bản manifest bất biến, cấp grant riêng và đổi vé một lần | Core kiểm quyền theo đúng nội dung đã duyệt, đồng thuận hiện hành và Provider đích | Thay đổi hợp đồng bằng phiên bản mới. Người vận hành duyệt quyền cho đúng digest và Provider. |
| Điểm vào browser và Provider tách riêng | Đăng nhập và giao diện có origin công khai, còn Core gọi Provider ở origin đã duyệt bằng vé | Cấu hình origin OIDC và mạng, CA, origin Provider theo mục đích riêng. |

[Quyết định kiến trúc DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/ARCHITECTURE.md#key-decisions) · [Quyết định hồ sơ Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/decisions/043-independent-participant-discovery-and-replay.md) · [Hướng dẫn thiết kế](DESIGN-GUIDE.md)
