<!-- SPDX-FileCopyrightText: 2026 Junctura Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

<div align="center">

<img src="https://raw.githubusercontent.com/vku2-open-source-2026/junctura-clinic/main/docs/assets/logo.svg" alt="Logo Junctura" width="88" height="88">

# Junctura

**Nền tảng mã nguồn mở để các đơn vị cùng xử lý hồ sơ theo vai trò và chia sẻ dữ liệu trong phạm vi được cấp quyền.**

[Demo](#bản-demo-trực-tuyến) · [Dựng bản phát hành](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md) · [Đối chiếu OLP](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/OLP_REQUIREMENTS.md#đối-chiếu-nhanh-tiếng-việt) · [Kiến trúc](#kiến-trúc-tổng-thể)

</div>

---

## Junctura dùng để làm gì

Một hồ sơ thường đi qua nhiều đơn vị. Mỗi đơn vị cần biết việc nào đến lượt mình, được xem phần dữ liệu nào và ai đã mở hồ sơ. Junctura cho các đơn vị dùng chung định danh, phân quyền, quy trình và nhật ký, nên họ làm việc trên một luồng xử lý thay vì mỗi nơi một hệ thống.

Bộ ứng dụng Y tế là ví dụ đầy đủ. Trạm y tế lập phiếu chuyển tuyến, bệnh viện tiếp nhận, nhà thuốc xác minh đơn và bảo hiểm đối chiếu chi phí. Người bệnh cấp hoặc thu hồi đồng thuận trong MyHealth. Bản demo chạy trên dữ liệu giả lập. [Phạm vi các ứng dụng Health](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/APPS.md)

| Ai dùng | Làm được gì |
| --- | --- |
| Nhân viên và đơn vị | Theo dõi hồ sơ và xử lý việc theo vai trò trong Workspace. Trạm y tế lập phiếu chuyển tuyến, bệnh viện tra phiếu trước khi tiếp nhận. |
| Người bệnh | Cấp hoặc thu hồi đồng thuận và xem lịch sử truy cập trong MyHealth. |
| Nhà thuốc | Xác minh đơn, kiểm tra dị ứng và ghi nhận phát thuốc. |
| Bảo hiểm | Đối chiếu chi phí với bệnh viện và ghi quyết định giám định. |
| Người phát triển | Dùng API và SDK của DX-OS, mô tả quy trình ngành bằng pack và nối ứng dụng bằng hợp đồng năng lực. |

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

<p align="center">
  <a href="https://github.com/vku2-open-source-2026/.github/blob/main/docs/images/architecture-3tier.png">
    <img src="https://raw.githubusercontent.com/vku2-open-source-2026/.github/main/docs/images/architecture-3tier.png" alt="Kiến trúc ba tầng Junctura. Các ứng dụng Tầng 3 gọi API Workspace ở Tầng 2. Workspace đọc pack của gói ngành Health và dùng SDK để vào Gateway của Tầng 1 DX-OS, nơi Core điều phối các dịch vụ nền." width="100%">
  </a>
</p>

Junctura có ba tầng: nền tảng DX-OS ở dưới, Workspace ở giữa và các ứng dụng ngành ở trên. Gói ngành Health không phải một tầng. Đó là bộ cấu hình và thư viện dùng chung, đứng cạnh các tầng và phục vụ cả Workspace lẫn các ứng dụng.

| Thành phần | Repo | Trách nhiệm | Giao tiếp qua |
| --- | --- | --- | --- |
| Tầng 1 · Nền tảng | DX-OS | Định danh, phân quyền, lưu trữ, quy trình, đồng thuận và nhật ký. Chạy không giao diện. | Gateway, OpenAPI và SDK |
| Tầng 2 · Workspace | Workspace | Hồ sơ liên đơn vị, việc theo vai trò, tài liệu, bảng tin và danh bạ. Không chứa từ vựng của ngành nào. | API Workspace cho Tầng 3. SDK để vào Gateway của Tầng 1 |
| Tầng 3 · Ứng dụng ngành | Clinic, Hospital, Hospital B, MyHealth, Pharmacy, Insurance | Mỗi ứng dụng giữ quy tắc, giao diện và bản ghi nghiệp vụ của mình. | API Workspace và hợp đồng năng lực |
| Gói ngành | Health | Pack mô tả quy trình ngành, hợp đồng năng lực theo FHIR R4, lược đồ bản ghi, dữ liệu mẫu và thư viện giao diện. | Cấp pack cho Workspace. Cấp hợp đồng và thư viện giao diện cho ứng dụng |

### Luật giữa các tầng

- Ứng dụng Tầng 3 đi vào hệ thống qua API Workspace.
- Chỉ Workspace dùng SDK `@junctura/server-client` để đi xuống Gateway của Tầng 1.
- Hai ứng dụng trao đổi nghiệp vụ bằng năng lực. Core kiểm quyền và đồng thuận rồi gọi ứng dụng cung cấp bằng vé dùng một lần, nên các ứng dụng không gọi thẳng nhau.
- Workspace đọc pack để biết loại hồ sơ, biểu mẫu và các bước. Mã của Tầng 1 và Tầng 2 không ghi cứng tên ngành.
- Core giữ trạng thái bền vững và kiểm quyền trên bản ghi của từng ứng dụng.

[Mô hình ba tầng của DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/docs/TIER_MODEL.md) · [API Workspace](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/API.md) · [Hướng dẫn thiết kế](https://github.com/vku2-open-source-2026/.github/blob/main/docs/DESIGN-GUIDE.md)

## Một ca chuyển tuyến

Người bệnh cấp đồng thuận cho bệnh viện trong MyHealth, nêu rõ nơi nhận, mục đích và thời hạn. Trạm y tế lập phiếu chuyển tuyến trong Clinic. Khi bệnh viện cần xem tóm tắt phiếu, Hospital gửi yêu cầu `referral-summary`. Core kiểm quyền và đồng thuận, rồi gọi Clinic kèm một vé chỉ dùng được một lần. Clinic đổi vé, trả tóm tắt, và Hospital dùng kết quả đó để đối chiếu trước khi tiếp nhận.

Hai năng lực khác chạy theo cách tương tự. Pharmacy dùng `prescription-verify` của Hospital và `allergy-list` của Clinic, mỗi năng lực được xét quyền riêng. Insurance dùng `claim-verify` của Hospital và nhận lại kết quả khớp hoặc không khớp cùng thời điểm kiểm tra. Khi người bệnh thu hồi đồng thuận, lần gọi tiếp theo bị từ chối.

[Luồng đầy đủ trong tài liệu kiến trúc](https://github.com/vku2-open-source-2026/.github/blob/main/docs/ARCHITECTURE.md#áp-dụng-trong-suite-y-tế) · [Kịch bản chuyển tuyến](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md#luồng-chuyển-tuyến-để-demo)

## Bảo mật

- Core xác thực định danh và kiểm quyền theo từng tài nguyên. Workspace kiểm thêm phạm vi đơn vị, vai trò và tư cách tham gia.
- Core kiểm grant và đồng thuận khi nhận yêu cầu, rồi kiểm lại khi ứng dụng cung cấp đổi vé.
- Nhật ký ghi theo tenant. MyHealth cho người bệnh xem lịch sử truy cập của chính mình.
- Tệp được quét trước khi phát hành. Bí mật tích hợp nằm trong OpenBao.

[Mô hình tin cậy và giới hạn bảo mật](https://github.com/vku2-open-source-2026/.github/blob/main/docs/ARCHITECTURE.md#mô-hình-tin-cậy)

## Bản đồ repo

| Thành phần | Repo | Mô tả | Tài liệu v0.6.0 |
| --- | --- | --- | --- |
| Tầng 1 | [DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos) | Core, SDK và Console quản trị | [Dựng DX-OS](https://github.com/vku2-open-source-2026/junctura-dxos/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| Tầng 2 | [Workspace](https://github.com/vku2-open-source-2026/junctura-workspace) | Hồ sơ và hộp việc theo pack | [Runbook](https://github.com/vku2-open-source-2026/junctura-workspace/blob/v0.6.0/docs/RUNBOOK.md) |
| Gói ngành | [Health](https://github.com/vku2-open-source-2026/junctura-health) | Pack, hợp đồng năng lực, lược đồ, dữ liệu mẫu, thư viện giao diện và cấu hình dựng Suite | [Dựng Suite](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/docs/SUITE.md) |
| Tầng 3 | [Clinic](https://github.com/vku2-open-source-2026/junctura-clinic) | Khám tại trạm và lập phiếu chuyển tuyến | [Dựng Clinic](https://github.com/vku2-open-source-2026/junctura-clinic/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| Tầng 3 | [Hospital](https://github.com/vku2-open-source-2026/junctura-hospital) | Tiếp nhận, khám, kê đơn và lập hồ sơ chi phí | [Dựng Hospital](https://github.com/vku2-open-source-2026/junctura-hospital/blob/v0.6.0/README.md#build-từ-mã-nguồn) |
| Tầng 3 | [Hospital B](https://github.com/vku2-open-source-2026/junctura-hospital-b) | Bệnh viện thứ hai của bộ demo, nhận ca chuyển từ Hospital | [Dựng Hospital B](https://github.com/vku2-open-source-2026/junctura-hospital-b#readme) |
| Tầng 3 | [MyHealth](https://github.com/vku2-open-source-2026/junctura-myhealth) | Đồng thuận, hồ sơ cá nhân và lịch sử truy cập | [Dựng MyHealth](https://github.com/vku2-open-source-2026/junctura-myhealth/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| Tầng 3 | [Pharmacy](https://github.com/vku2-open-source-2026/junctura-pharmacy) | Xác minh đơn, kiểm tra dị ứng và ghi nhận phát thuốc | [Dựng Pharmacy](https://github.com/vku2-open-source-2026/junctura-pharmacy/blob/v0.6.0/README.md#bắt-đầu-nhanh) |
| Tầng 3 | [Insurance](https://github.com/vku2-open-source-2026/junctura-insurance) | Đối chiếu chi phí và ghi quyết định giám định | [Dựng Insurance](https://github.com/vku2-open-source-2026/junctura-insurance/blob/v0.6.0/README.md#bắt-đầu-nhanh) |

Suite v0.6.0 ghim tám repo ở tag `v0.6.0`: DX-OS, Workspace, Health và năm ứng dụng. Hospital B chạy bên cạnh bộ này khi demo hai bệnh viện. [Bản phát hành Suite](https://github.com/vku2-open-source-2026/junctura-health/releases/tag/v0.6.0) · [Manifest ghim phiên bản](https://github.com/vku2-open-source-2026/junctura-health/blob/v0.6.0/suite.json)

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
