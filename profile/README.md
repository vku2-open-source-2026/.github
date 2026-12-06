<!-- SPDX-FileCopyrightText: 2026 Junctura Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Junctura

**Junctura là nền tảng mã nguồn mở giúp các đơn vị xử lý hồ sơ theo vai trò và chia sẻ đúng phần dữ liệu được cấp quyền.**

[Demo](https://github.com/vku2-open-source-2026/junctura-workspace/blob/95d198e4d99d5657753d38a3bcc5d5c7feb2a517/evidence/20261130T181036Z/run-health.md) · [Dựng bản phát hành](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md) · [Đối chiếu OLP](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/OLP_REQUIREMENTS.md#đối-chiếu-nhanh-tiếng-việt) · [Kiến trúc](https://github.com/vku2-open-source-2026/.github/blob/main/docs/ARCHITECTURE.md) · [Hướng dẫn thiết kế](https://github.com/vku2-open-source-2026/.github/blob/main/docs/DESIGN-GUIDE.md)

## Junctura giải quyết gì

Khi hồ sơ đi qua nhiều đơn vị, mỗi bên cần biết việc nào thuộc vai trò của mình, được xem dữ liệu nào và ai đã truy cập.
Junctura cung cấp định danh, lưu trữ, điều phối công việc, chia sẻ theo quyền và nhật ký để các ứng dụng dùng chung.

Workspace phục vụ nhân viên và người điều hành. Bộ Y tế minh họa trạm y tế chuyển tuyến, bệnh viện tiếp nhận, người bệnh quản lý đồng thuận, nhà thuốc xác minh đơn và cơ quan bảo hiểm đối chiếu chi phí.
Dữ liệu demo là dữ liệu giả lập. Quyết định lâm sàng, giám định và thanh toán thuộc đơn vị nghiệp vụ.
[Phạm vi các ứng dụng Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/APPS.md)

## Kiến trúc tổng thể

```mermaid
flowchart TB
    subgraph L3["Tầng 3 · Health và ứng dụng ngành"]
        Pack["Health · pack và hợp đồng"]
        Apps["Clinic · Hospital · MyHealth · Pharmacy · Insurance"]
    end
    subgraph L2["Tầng 2 · Workspace"]
        Workspace["Hồ sơ liên đơn vị và việc theo vai"]
    end
    subgraph L1["Tầng 1 · DX-OS (Core)"]
        Core["Gateway · Core và dịch vụ nền"]
    end
    Pack -->|"Pack khai báo"| Workspace
    Pack -->|"Hợp đồng và thư viện"| Apps
    Apps -->|"API hồ sơ và việc khi cần"| Workspace
    Apps -->|"API Core theo quyền"| Core
    Workspace -->|"API Core"| Core
```

| Tầng | Repo | Trách nhiệm | Không làm gì | Giao tiếp qua |
| --- | --- | --- | --- | --- |
| 1 · DX-OS (Core) | `junctura-dxos` | Định danh, phân quyền, lưu trữ, quy trình và audit | Cài quy tắc ngành hoặc quyết định nghiệp vụ | Gateway, OpenAPI và SDK |
| 2 · Workspace | `junctura-workspace` | Hồ sơ liên đơn vị, việc theo vai, tài liệu, bảng tin và danh bạ | Giữ kho nghiệp vụ riêng hoặc cài quy tắc ngành trong mã runtime | Pack v1, API Workspace và API Core |
| 3 · Health | `junctura-health` | Đóng gói Suite, pack, hợp đồng, lược đồ, dữ liệu mẫu và thư viện giao diện | Vận hành kho hồ sơ riêng | Pack cho Workspace, hợp đồng và thư viện cho ứng dụng |
| 3 · Ứng dụng | Clinic, Hospital, MyHealth, Pharmacy, Insurance | Sở hữu quy tắc, giao diện và bản ghi nghiệp vụ của từng vai | Gọi thẳng app khác, đọc kho app khác hoặc dùng API quản trị Core | API Core, API Workspace khi cần và hợp đồng năng lực |

Console quản trị phát hành cùng DX-OS và gọi API quản trị qua Gateway.
[Xem mạng, cổng và tên miền triển khai](https://github.com/vku2-open-source-2026/.github/blob/main/docs/ARCHITECTURE.md#triển-khai)

## Luật giữa các tầng

- Workspace đọc pack khi triển khai và gọi DX-OS qua Gateway.
- Ứng dụng ngành dùng API Workspace cho hồ sơ liên đơn vị.
- Ứng dụng ngành trao đổi qua Core theo hợp đồng năng lực.
- Core lưu trạng thái bền vững và thực thi quyền. Mỗi ứng dụng sở hữu bản ghi của mình.

[Mô hình ba tầng của DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/TIER_MODEL.md) · [Nguồn dữ liệu và API Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/API.md)

## Luồng chính

```mermaid
sequenceDiagram
    participant M as MyHealth
    participant C as Clinic
    participant D as DX-OS
    participant H as Hospital
    M->>D: Người bệnh cấp đồng thuận
    C->>D: Ghi phiếu chuyển tuyến
    H->>D: Tra phiếu qua referral-summary
    D->>C: Yêu cầu tóm tắt sau khi kiểm grant và đồng thuận
    C-->>D: Trả tóm tắt phiếu
    D-->>H: Trả kết quả để đối chiếu và tiếp nhận
    M->>D: Người bệnh thu hồi đồng thuận
    H->>D: Tra lại phiếu
    D-->>H: Từ chối khi thiếu đồng thuận
```

Pharmacy xác minh đơn và kiểm tra dị ứng, còn Insurance đối chiếu chi phí qua các năng lực do Core điều phối.
[Luồng đầy đủ của Suite](https://github.com/vku2-open-source-2026/.github/blob/main/docs/ARCHITECTURE.md#áp-dụng-trong-suite-y-tế) · [Kịch bản chuyển tuyến](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md#luồng-chuyển-tuyến-để-demo)

## Bảo mật

- DX-OS kiểm định danh và quyền theo tài nguyên. Workspace kiểm thêm phạm vi đơn vị và vai trò.
- Core kiểm grant và đồng thuận. Người bệnh cấp hoặc thu hồi đồng thuận qua MyHealth.
- Core ghi audit theo tenant. Tệp được quét trước khi phát hành và bí mật tích hợp được lưu trong OpenBao.

[Mô hình tin cậy và giới hạn bảo mật](https://github.com/vku2-open-source-2026/.github/blob/main/docs/ARCHITECTURE.md#mô-hình-tin-cậy)

## Bản đồ repo

| Tầng | Repo | Vai trò | Bắt đầu nhanh |
| --- | --- | --- | --- |
| 1 | [DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos) | Core, SDK và Console | [Dựng DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| 2 | [Workspace](https://github.com/vku2-open-source-2026/junctura-workspace) | Hồ sơ và hộp việc theo pack | [Runbook](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/RUNBOOK.md) |
| 3 | [Health](https://github.com/vku2-open-source-2026/junctura-health) | Pack, hợp đồng, dữ liệu mẫu và tích hợp Suite | [Dựng Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md) |
| 3 | [Clinic](https://github.com/vku2-open-source-2026/junctura-clinic) | Khám tại trạm và lập phiếu chuyển tuyến | [Dựng Clinic](https://github.com/vku2-open-source-2026/junctura-clinic/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| 3 | [Hospital](https://github.com/vku2-open-source-2026/junctura-hospital) | Tiếp nhận, khám, kê đơn và lưu chi phí | [Dựng Hospital](https://github.com/vku2-open-source-2026/junctura-hospital/blob/v0.6.0/README.md#build-từ-mã-nguồn) |
| 3 | [MyHealth](https://github.com/vku2-open-source-2026/junctura-myhealth) | Đồng thuận, hồ sơ cá nhân và lịch sử truy cập | [Dựng MyHealth](https://github.com/vku2-open-source-2026/junctura-myhealth/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| 3 | [Pharmacy](https://github.com/vku2-open-source-2026/junctura-pharmacy) | Xác minh đơn, kiểm tra dị ứng và ghi nhận phát thuốc | [Dựng Pharmacy](https://github.com/vku2-open-source-2026/junctura-pharmacy/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| 3 | [Insurance](https://github.com/vku2-open-source-2026/junctura-insurance) | Đối chiếu chi phí và ghi quyết định giám định | [Dựng Insurance](https://github.com/vku2-open-source-2026/junctura-insurance/blob/v0.6.0/README.md#bắt-đầu-nhanh) |

Suite ghim cả 8 repo ở phiên bản `0.6.0` (tag `v0.6.0`). Workspace cài pack `health@0.2.0`.
[Bản phát hành Suite](https://github.com/vku2-open-source-2026/junctura-health/releases/tag/v0.6.0) · [Manifest ghim phiên bản](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/suite.json)

## Đóng góp

Xem [hướng dẫn đóng góp](https://github.com/vku2-open-source-2026/junctura-dxos/blob/main/CONTRIBUTING.md) và mở issue ở repo tương ứng trong bảng.
Báo lỗ hổng theo [tài liệu bảo mật DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/SECURITY.md).

## Giấy phép

Mã nguồn Junctura dùng [Apache License 2.0](https://github.com/vku2-open-source-2026/.github/blob/main/LICENSE). Xem [giấy phép của bản web và nguồn dữ liệu mẫu](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md#mã-nguồn-và-giấy-phép-của-bản-phân-phối).
