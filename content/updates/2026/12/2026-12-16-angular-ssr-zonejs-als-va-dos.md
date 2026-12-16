---
title: "Hai advisory SSR mới (16/12/2026): zone.js lộ AsyncLocalStorage giữa các request, @angular/ssr bị DoS khi request bị huỷ"
date: 2026-12-16
summary: "GHSA-2frp-8q8f-mmw7: ở SSR dùng Zone trên Node.js, zone.js dưới 0.16.4 có thể để lộ context AsyncLocalStorage của request này sang request khác. GHSA-38mp-g2hm-37rg: @angular/ssr 22.2.6 tới dưới 22.3.1 có thể bị DoS khi request bị huỷ giữa chừng; cần cả @angular/core, common, platform-server từ 22.3.2. CLI 22.3.2 cũng chặn backslash và dot segment trong path."
importance: high
category: frontend
tags: [angular, ssr, security, advisory, zone-js]
relatedTopics: [angular/ssr, angular/security, angular/change-detection]
sources:
  - title: Angular Security Advisory GHSA-2frp-8q8f-mmw7 (zone.js)
    url: https://github.com/angular/angular/security/advisories/GHSA-2frp-8q8f-mmw7
  - title: Angular CLI Security Advisory GHSA-38mp-g2hm-37rg (@angular/ssr)
    url: https://github.com/angular/angular-cli/security/advisories/GHSA-38mp-g2hm-37rg
  - title: angular/angular-cli — CHANGELOG (22.3.2)
    url: https://github.com/angular/angular-cli/blob/main/CHANGELOG.md
---

## Có gì mới

Ngày 2026-12-16, Angular công bố hai advisory, cả hai mức **Moderate** và chưa có CVE.

**1. GHSA-2frp-8q8f-mmw7: zone.js** (*"Shared Microtask Queue Causes Cross-Request AsyncLocalStorage Context Leakage in Node.js SSR"*)

| Gói | Bị ảnh hưởng | Bản vá |
|---|---|---|
| `zone.js` | < 0.16.4 | **0.16.4** (lên npm ngày 2026-12-09) |

- Lỗi: ứng dụng SSR chạy với Zone trên Node.js có hàng đợi microtask dùng chung, nên context `AsyncLocalStorage` của request này có thể lọt sang request khác (CWE-362, CWE-488).
- Advisory ghi ứng dụng **zoneless không bị ảnh hưởng**.

**2. GHSA-38mp-g2hm-37rg: `@angular/ssr`** (*"Denial of Service via Unhandled Aborted Request Teardown in `@angular/ssr` (`AngularAppEngine`)"*)

| Gói | Bị ảnh hưởng | Bản vá |
|---|---|---|
| `@angular/ssr` | >= 22.2.6, < 22.3.1 | 22.3.1 |
| `@angular/core`, `@angular/common`, `@angular/platform-server` | — | phải **>= 22.3.2** |

- Advisory ghi rõ chỉ nâng `@angular/ssr` là *"not sufficient"*.
- Nhánh 21.2.x không bị ảnh hưởng.

**Angular CLI 22.3.2** (2026-12-16), phần `@angular/ssr`:
- *"reject backslashes and dot segments in request paths"*;
- *"support ports in `allowedHosts`"*;
- so khớp đủ language subtag khi chọn locale.

Changelog không gắn GHSA cho các mục này.

## Vì sao quan trọng

- **Lộ context giữa các request** là rủi ro nghiêm trọng với ứng dụng có đăng nhập: thông tin người dùng, token hay tenant id lưu trong `AsyncLocalStorage` (thường do logging, tracing hoặc middleware gắn vào) có thể bị dùng nhầm khi render request của người khác. Hệ thống ngân hàng hay bảo hiểm nhiều năm tuổi phần lớn vẫn chạy SSR với Zone.
- **DoS khi request bị huỷ** xảy ra khi client ngắt kết nối giữa chừng. Server SSR công khai thì không kiểm soát được việc này.
- Đây là advisory SSR thứ hai chỉ trong một tuần (xem bản tin 2026-12-12). `@angular/ssr` đang được rà soát kỹ, nên cần giữ quy trình nâng bản vá đều đặn.

## Ví dụ

```bash
# Kiểm tra phiên bản
npm ls zone.js @angular/ssr @angular/core @angular/platform-server

# Angular 22: nâng cả framework và CLI/SSR
ng update @angular/core@22.3.3 @angular/cli@22.3.2

# Ứng dụng còn dùng Zone: nâng zone.js
npm install zone.js@0.16.4
```

```ts title="app.config.ts — chuyển sang zoneless loại bỏ hẳn nhóm lỗi zone.js"
export const appConfig: ApplicationConfig = {
  providers: [provideZonelessChangeDetection()],
};
```

## Việc nên làm

- **Áp dụng ngay:**
  - ứng dụng SSR còn dùng Zone: nâng `zone.js` lên 0.16.4;
  - ứng dụng Angular 22 có SSR: lên `@angular/ssr` 22.3.1+ (nên dùng 22.3.2 vì có thêm bản chặn path) **và** `@angular/core`/`common`/`platform-server` từ 22.3.2.
- **Kiểm tra:** sau khi nâng, chạy `npm ls` để chắc mọi gói `@angular/*` cùng phiên bản. Advisory DoS cần nâng đồng bộ nhiều gói.
- **Lên kế hoạch:** đưa việc chuyển sang zoneless vào lộ trình. Ngoài lợi ích hiệu năng, nó loại bỏ cả nhóm lỗi liên quan tới zone.js.

:::quiz Ứng dụng Angular 22 SSR dùng Zone, có `zone.js@0.16.3`, `@angular/ssr@22.3.0` và `@angular/core@22.3.1`. Theo hai advisory ngày 2026-12-16, cần nâng những gì?
- [ ] Chỉ `@angular/ssr` lên 22.3.1
- [x] `zone.js` lên 0.16.4, `@angular/ssr` lên 22.3.1+ và `@angular/core`/`common`/`platform-server` lên 22.3.2+
- [ ] Chỉ `zone.js`
- [ ] Không cần — ứng dụng dùng Zone nên không bị ảnh hưởng

GHSA-2frp-8q8f-mmw7 vá ở zone.js 0.16.4, chỉ ứng dụng zoneless mới không bị ảnh hưởng. GHSA-38mp-g2hm-37rg ghi chỉ nâng `@angular/ssr` là "not sufficient": các gói framework phải từ 22.3.2.
:::
