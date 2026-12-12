---
title: "Advisory GHSA-xv7p-c2jx-4fj7: bản vá XSS @angular/upgrade lần trước chưa đủ; Angular 22.3.3 và CLI 22.3.1 siết SSR"
date: 2026-12-10
summary: "Ngày 03/12/2026, Angular công bố GHSA-xv7p-c2jx-4fj7 (Moderate): bản vá cho XSS trong downgradeComponent() của @angular/upgrade hồi tháng 11 chưa đủ. Bản vá đầy đủ nằm ở 22.3.2, 21.2.27, 20.3.36. Ngày 09–10/12, Angular 22.3.3 nâng domino để chặn CSS property injection khi SSR; @angular/ssr 22.3.1 và 21.2.33 siết kiểm tra proxy và host header."
importance: high
category: frontend
tags: [angular, security, ssr, upgrade, advisory]
relatedTopics: [angular/security, angular/ssr]
sources:
  - title: Angular Security Advisory GHSA-xv7p-c2jx-4fj7
    url: https://github.com/angular/angular/security/advisories/GHSA-xv7p-c2jx-4fj7
  - title: angular/angular — CHANGELOG (22.3.3)
    url: https://github.com/angular/angular/blob/main/CHANGELOG.md
  - title: angular/angular-cli — CHANGELOG (22.3.1, 21.2.32, 21.2.33)
    url: https://github.com/angular/angular-cli/blob/main/CHANGELOG.md
---

## Có gì mới

**Advisory GHSA-xv7p-c2jx-4fj7** công bố ngày 2026-12-03, mức **Moderate** (CVSS v4 6.3, CWE-79, chưa có CVE).

- Lỗi: XSS do AngularJS biên dịch hai lần trong `downgradeComponent()` của `@angular/upgrade`.
- Advisory ghi rõ đây là *"Incomplete fix for GHSA-ffj9-42qx-f38h"*, tức bản vá cho advisory ngày 09/11 (xem bản tin 2026-11-22) chưa chặn hết lỗi.

| Nhánh | Bị ảnh hưởng | Bản vá |
|---|---|---|
| 22 | >= 22.0.0, < 22.3.2 | 22.3.2 |
| 21 | >= 21.0.0, < 21.2.27 | 21.2.27 |
| 20 | >= 20.0.0, < 20.3.36 | 20.3.36 |
| ≤ 19 | <= 19.2.25 | *"End of Support / LTS expired; will not be patched"* |

Advisory đưa ra cách tạm thời nếu chưa nâng được:
- chuyển directive AngularJS ghi lên host element xuống một phần tử con bên trong;
- hoặc truyền giá trị qua binding `@Input`.

Đây chính là bản sửa *"capture downgraded component template contents during compile"* đã nhắc trong bản tin 2026-12-02. Lúc viết bản tin đó (02/12), advisory chưa được công bố.

**Angular 22.3.3** (2026-12-09), những mục liên quan SSR:
- `platform-server`: *"update domino to prevent CSS property injection"* và *"support ports in allowedHosts"*;
- `core`: `resource.reload()` không còn chuyển sang idle khi params lỗi; streaming resource không còn kẹt ở trạng thái reloading;
- `forms`: giữ đồng bộ giá trị đã transform sau khi reset reactive form; khôi phục việc khởi tạo sớm `valueAccessor` của `NgControl`.

**Angular CLI / `@angular/ssr`:**
- 22.3.1 (2026-12-09):
  - *"harden proxy and host header parsing and validation"*;
  - *"warn once about untrusted proxy headers"*;
  - xử lý request bị huỷ (abort) trong suốt quá trình render và serialize;
  - `ng update` tôn trọng `minimumReleaseAgeExclude` của pnpm;
  - kiểm tra path option theo MCP roots.
- 21.2.33 (2026-12-10): cũng có bản siết proxy và host header.
- 21.2.32 (2026-12-04): chỉ bọc giá trị không phải `Error` bị throw khi render.

Các bản sửa SSR này không gắn GHSA hay CVE. Trang advisory của angular-cli không có advisory mới từ 01/12.

> **Cập nhật 2026-12-12:** ngày 2026-12-11, Angular công bố advisory **GHSA-6f35-j6gv-mcmq** cho bản siết proxy và host header ở `@angular/ssr` 22.3.1 / 21.2.33 (xem bản tin 2026-12-12).

## Vì sao quan trọng

- Ai đã nâng lên 22.3.1, 21.2.26 hoặc 20.3.35 theo advisory tháng 11 và nghĩ là xong thì **vẫn còn bị ảnh hưởng**. Phải lên đúng bản trong bảng trên.
- Ứng dụng hybrid AngularJS + Angular là kiểu hệ thống hay gặp ở ngân hàng và cơ quan nhà nước. Với v19 trở xuống, advisory ghi không có bản vá, nên chỉ còn cách tạm thời ở trên hoặc nâng cấp.
- Server SSR đứng sau reverse proxy hoặc load balancer dựa vào các header như `Host` và `X-Forwarded-*`. Bản siết ở `@angular/ssr` và bản vá CSS injection của domino giảm rủi ro ở đúng lớp này.

## Ví dụ

```bash
# Có dùng @angular/upgrade không, và bản nào
npm ls @angular/upgrade @angular/core @angular/ssr

# Angular 22
ng update @angular/core@22.3.3 @angular/cli@22.3.1

# Angular 21 (LTS)
ng update @angular/core@21.2.27 @angular/cli@21.2.33
```

## Việc nên làm

- **Áp dụng ngay:**
  - Ứng dụng có `@angular/upgrade`: lên 22.3.2+, 21.2.27+ hoặc 20.3.36+.
  - Không nâng được thì áp dụng cách tạm thời trong advisory.
- **Áp dụng ngay:** ứng dụng SSR lên `@angular/core` 22.3.3 và `@angular/ssr` 22.3.1 (hoặc 21.2.33 với v21). Sau khi deploy, xem log có cảnh báo *untrusted proxy headers* không, rồi cấu hình proxy tin cậy cho đúng.
- **Quy trình:** theo dõi trang advisory của angular/angular, không chỉ changelog. Bản sửa thường lên changelog trước, còn advisory được công bố sau.

:::quiz Ngày 2026-12-10, ứng dụng hybrid dùng `@angular/upgrade@21.2.26`, đã nâng theo advisory GHSA-ffj9-42qx-f38h tháng 11. Theo GHSA-xv7p-c2jx-4fj7, ứng dụng này thế nào?
- [ ] An toàn — 21.2.26 đã là bản vá
- [x] Vẫn bị ảnh hưởng — cần lên 21.2.27 vì bản vá tháng 11 chưa đủ
- [ ] Chỉ v22 bị ảnh hưởng
- [ ] Phải hạ xuống v19

Advisory GHSA-xv7p-c2jx-4fj7 (03/12/2026) ghi nhánh 21 bị ảnh hưởng ở `>= 21.0.0, < 21.2.27`, bản vá là 21.2.27. Đây là "incomplete fix" cho GHSA-ffj9-42qx-f38h.
:::
