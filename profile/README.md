<!-- SPDX-FileCopyrightText: 2026 Junctura Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Junctura

Junctura giúp các đơn vị xử lý chung một hồ sơ và chỉ chia sẻ phần dữ liệu được cấp quyền. **DX-OS** kiểm quyền và ghi nhật ký, **Workspace** giao việc theo vai, còn bộ **Y tế** minh họa cách dùng lại nền tảng.

**[Xem demo](https://github.com/vku2-open-source-2026/junctura-workspace/blob/95d198e4d99d5657753d38a3bcc5d5c7feb2a517/evidence/20261130T181036Z/run-health.md)** · **[Dựng bản phát hành](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.2.0/docs/SUITE.md)** · **[Đối chiếu đề OLP](https://github.com/vku2-open-source-2026/junctura-dxos/blob/main/docs/OLP_REQUIREMENTS.md#đối-chiếu-nhanh-tiếng-việt)**

[DX-OS `v0.5.0`](https://github.com/vku2-open-source-2026/junctura-dxos/releases/tag/v0.5.0) là bản phát hành hiện tại của Core. Khi dựng cả Suite, dùng các phiên bản trong [manifest Health `v0.2.0`](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.2.0/suite.json), ghim Core `v0.3.0` cho đợt phát hành đó. [Bộ Suite ứng viên đã dựng thử](https://github.com/vku2-open-source-2026/junctura-health/blob/5f76dede99067c27c73e3d69fee834c73f6912d2/docs/SUITE.md) dùng Core `v0.5.1` và đang chờ phát hành.

## Junctura hoạt động thế nào

```mermaid
flowchart TB
    subgraph L3["Tầng 3 · Y tế"]
        direction LR
        Health["Health<br/>Tích hợp và cung cấp pack"]
        Apps["Clinic · Hospital · MyHealth<br/>Pharmacy · Insurance"]
    end
    Workspace["Tầng 2 · Workspace<br/>Hộp việc · Hồ sơ theo vai"]
    Core["Tầng 1 · DX-OS<br/>Định danh · Phân quyền · Bản ghi và tệp<br/>Quy trình · Nhật ký"]
    Console["Console<br/>Kiểm tra Core"]
    Health -->|"Pack định nghĩa nghiệp vụ"| Workspace
    Workspace -->|API| Core
    Apps -->|API| Core
    Console -.->|API quản trị| Core
    classDef foundation stroke-width:2px
    class Workspace,Core foundation
```

### Một ca chuyển tuyến trong Workspace

Trạm y tế mở hồ sơ → bệnh viện nhận việc, tiếp nhận và khám → trạm y tế gửi phản hồi. Theo mã hồ sơ để xem lịch sử và đối soát các bước trên DX-OS.

**Đã kiểm trên môi trường riêng ngày 30/11/2026, pack Health `0.1.0`.** Ca mẫu hoàn tất đủ ba bước và kiểm tra chuỗi nhật ký đạt. [Biên bản nghiệm thu](https://github.com/vku2-open-source-2026/junctura-workspace/blob/95d198e4d99d5657753d38a3bcc5d5c7feb2a517/evidence/20261130T181036Z/run-health.md)

[Clinic → Hospital](https://github.com/vku2-open-source-2026/junctura-health/blob/5f76dede99067c27c73e3d69fee834c73f6912d2/docs/SUITE.md#luồng-chuyển-tuyến-để-demo) là kịch bản riêng. Hospital tra phiếu do Clinic lập bằng mã người bệnh và mã phiếu. Hồ sơ Workspace được mở trực tiếp trong Workspace.

## Kho mã nguồn

### Tầng 1 · Core

| Repo | Làm gì | Bắt đầu |
| --- | --- | --- |
| [DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos) | Cung cấp API cho quyền, dữ liệu, quy trình và nhật ký. | [Bắt đầu nhanh](https://github.com/vku2-open-source-2026/junctura-dxos#bắt-đầu-nhanh) |

### Tầng 2 · Workspace

| Repo | Làm gì | Bắt đầu |
| --- | --- | --- |
| [Workspace](https://github.com/vku2-open-source-2026/junctura-workspace) | Giao việc và theo dõi hồ sơ liên đơn vị theo gói ngành. | [Runbook Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/main/docs/RUNBOOK.md) |

### Tầng 3 · Health và các ứng dụng

| Repo | Làm gì | Bắt đầu |
| --- | --- | --- |
| [Health](https://github.com/vku2-open-source-2026/junctura-health) | Tích hợp Suite, cung cấp pack, hợp đồng và dữ liệu giả lập. | [Hướng dẫn Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.2.0/docs/SUITE.md) |
| [Clinic](https://github.com/vku2-open-source-2026/junctura-clinic) | Tiếp đón, khám và lập phiếu chuyển tuyến tại trạm. | [Bắt đầu nhanh](https://github.com/vku2-open-source-2026/junctura-clinic#bắt-đầu-nhanh) |
| [Hospital](https://github.com/vku2-open-source-2026/junctura-hospital) | Tra phiếu, tiếp nhận, khám và kê đơn. | [Dựng từ mã nguồn](https://github.com/vku2-open-source-2026/junctura-hospital#build-từ-mã-nguồn) |
| [MyHealth](https://github.com/vku2-open-source-2026/junctura-myhealth) | Người bệnh quản lý đồng thuận và xem lịch sử truy cập. | [Bắt đầu nhanh](https://github.com/vku2-open-source-2026/junctura-myhealth#bắt-đầu-nhanh) |
| [Pharmacy](https://github.com/vku2-open-source-2026/junctura-pharmacy) | Xác minh đơn, kiểm tra cảnh báo dị ứng và ghi nhận phát thuốc. | [Bắt đầu nhanh](https://github.com/vku2-open-source-2026/junctura-pharmacy#bắt-đầu-nhanh) |
| [Insurance](https://github.com/vku2-open-source-2026/junctura-insurance) | Đối chiếu chi phí và ghi nhận quyết định giám định. | [Bắt đầu nhanh](https://github.com/vku2-open-source-2026/junctura-insurance#bắt-đầu-nhanh) |

## Đóng góp

Mã nguồn Junctura dùng [Apache License 2.0](../LICENSE). Xem [hướng dẫn đóng góp](https://github.com/vku2-open-source-2026/junctura-dxos/blob/main/CONTRIBUTING.md) và mở issue ở repo tương ứng trong bảng. Mỗi repo có `THIRD-PARTY.md` ghi giấy phép phụ thuộc.
