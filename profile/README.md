<!-- SPDX-FileCopyrightText: 2026 Junctura Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Junctura

Junctura là hệ điều hành doanh nghiệp số nguồn mở. **DX-OS** xác thực và kiểm quyền, quản lý bản ghi và tệp, điều phối quy trình và ghi nhật ký. **Workspace** dùng các API của DX-OS để biến quy trình thành việc có người và đơn vị phụ trách. **Junctura Health** cung cấp gói Y tế, hợp đồng dùng chung và dữ liệu giả lập cho năm ứng dụng chuyên môn.

## Bắt đầu

1. Dựng [DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos#bắt-đầu-nhanh) và chạy `npm run healthcheck`. Console giúp kiểm tra ứng dụng, quyền, lượt chạy và nhật ký.
2. Dựng [Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/main/docs/RUNBOOK.md). Với pack Health, trạm y tế mở hồ sơ, bệnh viện tiếp nhận và khám, rồi trạm phản hồi. Dùng cùng mã hồ sơ để đối soát sự kiện trong Core.
3. Dùng [hướng dẫn dựng Suite Y tế](https://github.com/vku2-open-source-2026/junctura-health/blob/main/docs/SUITE.md) để chạy thêm các ứng dụng chuyên môn. Chọn các phiên bản từ [manifest Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/main/suite.json) của bản định dựng. Kiểm tra checksum của từng archive trước khi giải nén.

## Kho mã nguồn

| Repo | Vai trò |
| --- | --- |
| [DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos) | Tầng 1. SSO, Gateway, quyền, dữ liệu cấu trúc và tệp, workflow, audit. Console là giao diện quản trị dùng API của lõi. |
| [Workspace](https://github.com/vku2-open-source-2026/junctura-workspace) | Tầng 2. Hộp việc, hồ sơ liên đơn vị và đối soát vận hành. Gói ngành cung cấp biểu mẫu, vai và quy trình. |
| [Health](https://github.com/vku2-open-source-2026/junctura-health) | Gói Y tế cho Workspace, bộ hợp đồng và dữ liệu giả lập dùng chung, hướng dẫn dựng Suite. |
| [Clinic](https://github.com/vku2-open-source-2026/junctura-clinic) | Tiếp đón, khám, tiêm chủng và lập phiếu chuyển tuyến tại trạm y tế. |
| [Hospital](https://github.com/vku2-open-source-2026/junctura-hospital) | Tra phiếu, tiếp nhận, khám, kê đơn và cung cấp dữ liệu chi phí để đối chiếu. |
| [MyHealth](https://github.com/vku2-open-source-2026/junctura-myhealth) | Người bệnh xem và quản lý đồng thuận. Nhật ký truy cập dùng định danh đã xác minh trong Core. |
| [Pharmacy](https://github.com/vku2-open-source-2026/junctura-pharmacy) | Xác minh đơn, kiểm tra cảnh báo dị ứng và ghi nhận phát thuốc. |
| [Insurance](https://github.com/vku2-open-source-2026/junctura-insurance) | Đối chiếu chi phí và ghi nhận quyết định giám định trong ứng dụng bảo hiểm. |

Luồng **Clinic → Hospital** bắt đầu từ phiếu chuyển tuyến của Clinic. Hospital dùng mã người bệnh và mã phiếu để tra cứu qua Core. Luồng **Workspace bốn vai** bắt đầu bằng hồ sơ mở trong Workspace. Cả hai luồng dùng dữ liệu giả lập trong bộ mã nguồn.

## Đóng góp

Mỗi repo có hướng dẫn cài, kiểm thử, lịch sử thay đổi và mục Issues. Chọn repo theo chức năng trong bảng để báo lỗi hoặc gửi PR. Mã nguồn Junctura dùng [Apache License 2.0](https://github.com/vku2-open-source-2026/junctura-dxos/blob/main/LICENSE). Các thành phần bên thứ ba giữ giấy phép riêng, được liệt kê trong `THIRD-PARTY.md` của từng repo.
