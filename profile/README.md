<!-- SPDX-FileCopyrightText: 2026 Junctura Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

<div align="center">

<img src="https://raw.githubusercontent.com/vku2-open-source-2026/junctura-clinic/main/docs/assets/logo.svg" alt="Logo Junctura" width="88" height="88">

# Junctura

**Nền tảng mã nguồn mở để các đơn vị cùng xử lý hồ sơ theo vai trò và chia sẻ dữ liệu trong phạm vi được cấp quyền.**

[Demo](#bản-demo-trực-tuyến) · [Dựng bản phát hành](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md) · [Đối chiếu OLP](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/OLP_REQUIREMENTS.md#đối-chiếu-nhanh-tiếng-việt) · [Kiến trúc](#kiến-trúc-tổng-thể)

</div>

---

## Junctura giải quyết gì

Khi hồ sơ đi qua nhiều đơn vị, mỗi bên cần biết việc nào đến lượt mình, được xem phần dữ liệu nào và ai đã truy cập. Junctura dùng chung định danh, phân quyền, quy trình và nhật ký để các đơn vị phối hợp trên cùng một luồng xử lý.

Bộ Y tế minh họa cách phối hợp đó. Trạm y tế chuyển tuyến, bệnh viện tiếp nhận, nhà thuốc xác minh đơn và bảo hiểm đối chiếu chi phí. Người bệnh quản lý đồng thuận qua MyHealth. Bản demo dùng dữ liệu giả lập. [Phạm vi các ứng dụng Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/APPS.md)

| Ai dùng | Làm được gì |
| --- | --- |
| Nhân viên và đơn vị | Theo dõi hồ sơ và xử lý việc theo vai trò trong Workspace. Trạm y tế lập phiếu chuyển tuyến, bệnh viện tra phiếu trước khi tiếp nhận. |
| Người bệnh | Cấp hoặc thu hồi đồng thuận và xem lịch sử truy cập trong MyHealth. |
| Nhà thuốc | Xác minh đơn, kiểm tra dị ứng và ghi nhận phát thuốc. |
| Bảo hiểm | Đối chiếu chi phí với bệnh viện và ghi quyết định giám định. |
| Người phát triển | Dùng API và SDK của DX-OS, cấu hình quy trình bằng pack và tích hợp ứng dụng qua hợp đồng năng lực. |

## Giao diện

<table>
  <tr>
    <td width="50%" align="center"><img src="https://raw.githubusercontent.com/vku2-open-source-2026/junctura-clinic/main/docs/screenshots/02-queue.png" alt="Clinic hiển thị số thứ tự và mức ưu tiên khám" width="400"><br><sub><b>Clinic</b> · Hàng chờ khám tại trạm y tế</sub></td>
    <td width="50%" align="center"><img src="https://raw.githubusercontent.com/vku2-open-source-2026/junctura-myhealth/main/docs/screenshots/00-landing.png" alt="MyHealth cho người bệnh quản lý đồng thuận và xem lịch sử truy cập" width="400"><br><sub><b>MyHealth</b> · Người bệnh quản lý đồng thuận</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="https://raw.githubusercontent.com/vku2-open-source-2026/junctura-pharmacy/main/docs/screenshots/01-verify.png" alt="Pharmacy hiển thị kết quả xác minh đơn và cảnh báo dị ứng" width="400"><br><sub><b>Pharmacy</b> · Xác minh đơn và kiểm tra dị ứng</sub></td>
    <td width="50%" align="center"><img src="https://raw.githubusercontent.com/vku2-open-source-2026/junctura-insurance/main/docs/screenshots/01-landing.png" alt="Insurance đối chiếu chi phí và ghi quyết định giám định" width="400"><br><sub><b>Insurance</b> · Đối chiếu chi phí và quyết định giám định</sub></td>
  </tr>
</table>

## Kiến trúc tổng thể

```mermaid
flowchart TB
    subgraph T3["Tầng 3 · Gói và ứng dụng ngành"]
        Pack["Health<br/>Pack, hợp đồng và thư viện"]
        Apps["Clinic · Hospital · MyHealth<br/>Pharmacy · Insurance"]
    end
    subgraph T2["Tầng 2 · Không gian làm việc dùng chung"]
        WS["Workspace<br/>Hồ sơ liên đơn vị và việc theo vai trò"]
    end
    subgraph T1["Tầng 1 · Nền tảng DX-OS"]
        GW["Gateway"]
        Core["Core<br/>Định danh, dữ liệu, quy trình và nhật ký"]
        Console["Console quản trị"]
        GW --> Core
        Console --> GW
    end
    Pack -->|Pack v1| WS
    Pack -->|Hợp đồng và thư viện| Apps
    Apps -->|Hồ sơ và việc khi cần| WS
    Apps -->|API và năng lực| GW
    WS -->|API Core| GW

    classDef industry fill:#e8f4f1,stroke:#478778,color:#173c34
    classDef workspace fill:#eaf2fc,stroke:#527daf,color:#203958
    classDef platform fill:#f1edf8,stroke:#7e6a9f,color:#392d50
    class Pack,Apps industry
    class WS workspace
    class GW,Core,Console platform
```

| Tầng | Repo | Trách nhiệm | Giao tiếp qua |
| --- | --- | --- | --- |
| 1 · Nền tảng | DX-OS | Định danh, phân quyền, lưu trữ, quy trình, đồng thuận và nhật ký. | Gateway, OpenAPI và SDK |
| 2 · Trung lập ngành | Workspace | Hồ sơ liên đơn vị, việc theo vai trò, tài liệu, bảng tin và danh bạ. | Pack v1, API Workspace và API Core |
| 3 · Gói ngành | Health | Đóng gói Suite, pack, hợp đồng, lược đồ, dữ liệu mẫu và thư viện giao diện. | Pack cho Workspace, hợp đồng và thư viện cho ứng dụng |
| 3 · Ứng dụng ngành | Clinic, Hospital, MyHealth, Pharmacy, Insurance | Mỗi ứng dụng sở hữu quy tắc, giao diện và bản ghi nghiệp vụ của mình. | API Core, API Workspace khi cần và hợp đồng năng lực |

### Luật giữa các tầng

- Workspace đọc pack để áp quy trình ngành và gọi DX-OS qua Gateway.
- Ứng dụng ngành dùng API Workspace khi tham gia xử lý hồ sơ liên đơn vị.
- Trao đổi dữ liệu giữa các ứng dụng ngành đi qua Core theo hợp đồng năng lực.
- Core giữ trạng thái bền vững và kiểm quyền trên bản ghi của từng ứng dụng.

[Mô hình ba tầng của DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/TIER_MODEL.md) · [API Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/API.md) · [Hướng dẫn thiết kế](https://github.com/vku2-open-source-2026/.github/blob/main/docs/DESIGN-GUIDE.md)

## Luồng chính

```mermaid
sequenceDiagram
    participant M as MyHealth
    participant D as DX-OS
    participant C as Clinic
    participant H as Hospital
    participant P as Pharmacy
    participant I as Insurance
    M->>D: Người bệnh cấp đồng thuận
    C->>D: Lưu phiếu chuyển tuyến
    H->>D: Xin tóm tắt phiếu
    D->>C: Chuyển yêu cầu kèm vé dùng một lần
    C-->>D: Trả tóm tắt phiếu
    D-->>H: Trả kết quả để đối chiếu
    P->>D: Xác minh đơn và kiểm tra dị ứng
    D-->>P: Trả kết quả từ Hospital và Clinic
    I->>D: Đối chiếu chi phí
    D-->>I: Trả kết quả từ Hospital
```

- MyHealth cho người bệnh cấp hoặc thu hồi đồng thuận theo nơi nhận, mục đích và thời hạn.
- Hospital dùng `referral-summary` để tra tóm tắt phiếu Clinic trước khi tiếp nhận. Core kiểm quyền và đồng thuận trước khi chuyển yêu cầu.
- Pharmacy dùng `prescription-verify` của Hospital và `allergy-list` của Clinic. Core xét quyền riêng cho từng năng lực.
- Insurance dùng `claim-verify` của Hospital để nhận kết quả khớp hoặc không khớp và thời điểm kiểm tra.

[Luồng đầy đủ trong tài liệu kiến trúc](https://github.com/vku2-open-source-2026/.github/blob/main/docs/ARCHITECTURE.md#áp-dụng-trong-suite-y-tế) · [Kịch bản chuyển tuyến](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md#luồng-chuyển-tuyến-để-demo)

## Bảo mật

- Core xác thực định danh và kiểm quyền theo tài nguyên. Workspace kiểm thêm phạm vi đơn vị, vai trò và quyền tham gia.
- Core kiểm grant và đồng thuận, rồi kiểm lại khi ứng dụng cung cấp đổi vé dùng một lần.
- Core ghi nhật ký theo tenant. MyHealth cho người bệnh xem lịch sử truy cập của mình.
- Tệp được quét trước khi phát hành. Bí mật tích hợp được lưu trong OpenBao.

[Mô hình tin cậy và giới hạn bảo mật](https://github.com/vku2-open-source-2026/.github/blob/main/docs/ARCHITECTURE.md#mô-hình-tin-cậy)

## Bản đồ repo

| Tầng | Repo | Mô tả | Tài liệu v0.6.0 |
| --- | --- | --- | --- |
| 1 | [DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos) | Core, SDK và Console quản trị | [Dựng DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| 2 | [Workspace](https://github.com/vku2-open-source-2026/junctura-workspace) | Hồ sơ và hộp việc theo pack | [Runbook](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/RUNBOOK.md) |
| 3 | [Health](https://github.com/vku2-open-source-2026/junctura-health) | Pack, hợp đồng, dữ liệu mẫu và tích hợp Suite | [Dựng Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md) |
| 3 | [Clinic](https://github.com/vku2-open-source-2026/junctura-clinic) | Khám tại trạm và lập phiếu chuyển tuyến | [Dựng Clinic](https://github.com/vku2-open-source-2026/junctura-clinic/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| 3 | [Hospital](https://github.com/vku2-open-source-2026/junctura-hospital) | Tiếp nhận, khám, kê đơn và lập hồ sơ chi phí | [Dựng Hospital](https://github.com/vku2-open-source-2026/junctura-hospital/blob/v0.6.0/README.md#build-từ-mã-nguồn) |
| 3 | [MyHealth](https://github.com/vku2-open-source-2026/junctura-myhealth) | Đồng thuận, hồ sơ cá nhân và lịch sử truy cập | [Dựng MyHealth](https://github.com/vku2-open-source-2026/junctura-myhealth/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| 3 | [Pharmacy](https://github.com/vku2-open-source-2026/junctura-pharmacy) | Xác minh đơn, kiểm tra dị ứng và ghi nhận phát thuốc | [Dựng Pharmacy](https://github.com/vku2-open-source-2026/junctura-pharmacy/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| 3 | [Insurance](https://github.com/vku2-open-source-2026/junctura-insurance) | Đối chiếu chi phí và ghi quyết định giám định | [Dựng Insurance](https://github.com/vku2-open-source-2026/junctura-insurance/blob/v0.6.0/README.md#bắt-đầu-nhanh) |

**Suite v0.6.0** ghim cả tám repo ở tag `v0.6.0`. Workspace dùng pack **`health@0.2.0`**. [Bản phát hành Suite](https://github.com/vku2-open-source-2026/junctura-health/releases/tag/v0.6.0) · [Manifest ghim phiên bản](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/suite.json)

## Bản demo trực tuyến

| Tên miền | Điểm vào |
| --- | --- |
| [junctura.studio](https://junctura.studio) | Console DX-OS |
| [workspace.junctura.studio](https://workspace.junctura.studio) | Hồ sơ và việc liên đơn vị |
| [health.junctura.studio](https://health.junctura.studio) | Trang giới thiệu bộ Y tế |
| [clinic.junctura.studio](https://clinic.junctura.studio) | Trạm y tế |
| [hospital.junctura.studio](https://hospital.junctura.studio) | Bệnh viện |
| [myhealth.junctura.studio](https://myhealth.junctura.studio) | Cổng người bệnh |
| [pharmacy.junctura.studio](https://pharmacy.junctura.studio) | Nhà thuốc |
| [insurance.junctura.studio](https://insurance.junctura.studio) | Giám định bảo hiểm |

[Tên miền và cấu hình triển khai](https://github.com/vku2-open-source-2026/.github/blob/main/docs/ARCHITECTURE.md#triển-khai) · [Biên bản demo Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/95d198e4d99d5657753d38a3bcc5d5c7feb2a517/evidence/20261130T181036Z/run-health.md)

## Đóng góp

Đọc [hướng dẫn đóng góp](https://github.com/vku2-open-source-2026/junctura-dxos/blob/main/CONTRIBUTING.md) và mở issue ở repo liên quan.<br>
Báo lỗ hổng theo [hướng dẫn bảo mật DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/SECURITY.md).

## Giấy phép

Mã nguồn Junctura dùng [Apache License 2.0](https://github.com/vku2-open-source-2026/.github/blob/main/LICENSE). Xem thêm [giấy phép bản phân phối và dữ liệu mẫu](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md#mã-nguồn-và-giấy-phép-của-bản-phân-phối).
