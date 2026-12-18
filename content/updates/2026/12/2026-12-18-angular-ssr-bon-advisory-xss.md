---
title: "Bốn advisory SSR mới (18/12/2026), một mức High: XSS khi serialize HTML ở @angular/platform-server — nâng lên 22.3.4 / 21.2.28"
date: 2026-12-18
summary: "Ngày 18/12/2026, Angular công bố 4 advisory: hai lỗi XSS ở @angular/platform-server (một mức High, vá ở 22.3.4 và 21.2.28) và hai lỗi ở @angular/ssr (crash hoặc lộ lỗi upstream khi render bị reject, và lệch đường dẫn qua backslash/dot segment; vá ở 22.3.2 và 21.2.34). Nhánh v20 không được vá."
importance: high
category: frontend
tags: [angular, ssr, security, advisory, xss]
relatedTopics: [angular/ssr, angular/security]
sources:
  - title: Angular Security Advisory GHSA-c5gg-3qwv-2g5v
    url: https://github.com/angular/angular/security/advisories/GHSA-c5gg-3qwv-2g5v
  - title: Angular Security Advisory GHSA-8w5q-8rmj-hq8m
    url: https://github.com/angular/angular/security/advisories/GHSA-8w5q-8rmj-hq8m
  - title: Angular CLI Security Advisory GHSA-wvhj-7v3h-7wf6
    url: https://github.com/angular/angular-cli/security/advisories/GHSA-wvhj-7v3h-7wf6
  - title: Angular CLI Security Advisory GHSA-c9cv-2jpm-q459
    url: https://github.com/angular/angular-cli/security/advisories/GHSA-c9cv-2jpm-q459
  - title: angular/angular — CHANGELOG (22.3.4, 21.2.28)
    url: https://github.com/angular/angular/blob/main/CHANGELOG.md
---

## Có gì mới

Ngày 2026-12-18, Angular công bố bốn advisory, đều chưa có CVE:

| Advisory | Gói | Mức | Bản vá v22 | Bản vá v21 | v20 |
|---|---|---|---|---|---|
| **GHSA-c5gg-3qwv-2g5v**: SSR XSS qua text node bị tách và comment không đóng trong phần tử raw-content | `@angular/platform-server` | **High** | **22.3.4** | **21.2.28** | <= 20.3.36: không vá |
| **GHSA-8w5q-8rmj-hq8m**: SSR XSS do serialize phần tử raw-text không escape bên trong `<svg>` / `<math>` | `@angular/platform-server` | Moderate | 22.3.2 | 21.2.28 | <= 20.3.36: không vá |
| **GHSA-wvhj-7v3h-7wf6**: render bị reject với giá trị không phải `Error` có thể làm crash server Express hoặc lộ chi tiết lỗi upstream | `@angular/ssr` | Moderate | 22.3.1 | 21.2.32 | <= 20.3.43: không vá |
| **GHSA-c9cv-2jpm-q459**: lệch đường dẫn request qua backslash, dot segment và fragment | `@angular/ssr` | Moderate | 22.3.2 | 21.2.34 | <= 20.3.43: không vá |

Các bản vá tương ứng trong changelog:
- `@angular/core` 21.2.28 (2026-12-17): *"update domino to latest version"*.
- `@angular/ssr` 21.2.34 (2026-12-17): *"reject backslashes and dot segments in request paths"*.
- 22.3.4 (2026-12-16) còn có các bản sửa forms, router, compiler-cli. Ví dụ: `toSignal` hủy subscription khi kiểm tra `requireSync` thất bại; error boundary bắt được lỗi của route con khi route cha được tái sử dụng.

## Vì sao quan trọng

- **XSS trong HTML do server render** được trả về cho mọi người dùng xem trang đó. Rủi ro này đặc biệt nghiêm trọng với ứng dụng hiển thị nội dung do người dùng nhập (hồ sơ, bình luận, mô tả) qua SSR. GHSA-c5gg là mức **High**.
- Cộng cả bản tin 2026-12-12 và 2026-12-16, đây là advisory SSR thứ bảy trong hai tuần. Dự án Angular SSR nên coi việc nâng bản vá là việc làm hằng tuần trong giai đoạn này.
- **v20 không được vá** cả bốn lỗi. Dự án v20 có SSR đang ở trạng thái rủi ro thật, không chỉ là rủi ro "trên giấy".

## Ví dụ

```bash
npm ls @angular/core @angular/platform-server @angular/ssr

# Angular 22
ng update @angular/core@22.3.4 @angular/cli@22.3.2

# Angular 21 (LTS)
ng update @angular/core@21.2.28 @angular/cli@21.2.34
```

## Việc nên làm

- **Áp dụng ngay:**
  - ứng dụng Angular 22 có SSR: `@angular/core` và `@angular/platform-server` lên 22.3.4, `@angular/ssr` lên 22.3.2;
  - ứng dụng Angular 21: `@angular/core` lên 21.2.28, `@angular/ssr` lên 21.2.34.
- **Dự án v20 có SSR:** cân nhắc tạm tắt SSR cho các trang hiển thị nội dung người dùng nhập, rồi ưu tiên nâng cấp. Ở tầng proxy, chặn path có backslash hoặc dot segment.
- **Quy trình:**
  - đăng ký nhận thông báo security advisory (Watch → Security alerts) cho cả `angular/angular` và `angular/angular-cli`;
  - bật Dependabot hoặc Renovate cho các gói `@angular/*`.

:::quiz Ứng dụng Angular 21 SSR đang dùng `@angular/core@21.2.27` và `@angular/ssr@21.2.33`. Theo các advisory ngày 2026-12-18, cần làm gì?
- [ ] Không cần — 21.2.33 đã vá mọi lỗi SSR
- [x] Nâng `@angular/core`/`platform-server` lên 21.2.28 và `@angular/ssr` lên 21.2.34
- [ ] Chỉ nâng `@angular/ssr`
- [ ] Hạ xuống v20 vì v20 ổn định hơn

GHSA-c5gg-3qwv-2g5v và GHSA-8w5q-8rmj-hq8m vá ở `@angular/platform-server` 21.2.28; GHSA-c9cv-2jpm-q459 vá ở `@angular/ssr` 21.2.34. Nhánh v20 không được vá.
:::
