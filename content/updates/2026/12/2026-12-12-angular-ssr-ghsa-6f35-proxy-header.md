---
title: "Advisory GHSA-6f35-j6gv-mcmq: @angular/ssr bị lệch đường dẫn request qua header Forwarded/X-Forwarded-Host — nâng lên 22.3.1 / 21.2.33"
date: 2026-12-12
summary: "Ngày 11/12/2026, Angular công bố GHSA-6f35-j6gv-mcmq (Moderate, CVSS v4 6.3): header Forwarded, X-Forwarded-Host hoặc Host được tạo khéo có thể đổi path, query hoặc scheme của URL mà SSR render. Hậu quả: vượt kiểm soát truy cập theo path ở proxy và đầu độc cache. Bản vá là @angular/ssr 22.3.1 và 21.2.33; nhánh v20 không được vá."
importance: high
category: frontend
tags: [angular, ssr, security, advisory, proxy]
relatedTopics: [angular/ssr, angular/security]
sources:
  - title: Angular CLI Security Advisory GHSA-6f35-j6gv-mcmq
    url: https://github.com/angular/angular-cli/security/advisories/GHSA-6f35-j6gv-mcmq
---

## Có gì mới

Advisory **GHSA-6f35-j6gv-mcmq**, *"Request Path Desync via Forwarded and Proxy Header Validation Bypass in `@angular/ssr`"*:
- công bố ngày 2026-12-11;
- mức **Moderate**, CVSS v4 6.3;
- CWE-436, chưa có CVE.

| Nhánh `@angular/ssr` | Bị ảnh hưởng | Bản vá |
|---|---|---|
| 22 | >= 22.0.0, < 22.3.1 | **22.3.1** |
| 21 | >= 21.0.0, < 21.2.33 | **21.2.33** |
| 20 | <= 20.3.43 | *"End of Support / LTS expired; will not be patched"* |

**Lỗi:** `validateHeaders()` / `validateUrl()` và `createRequestUrl()` hiểu các header `Forwarded`, `X-Forwarded-Host`, `Host` theo cách khác nhau. Một header được tạo khéo vẫn qua được bước kiểm tra, nhưng lại được ghép vào URL của `Request`, làm đổi pathname, query hoặc scheme. `validateUrl()` chỉ so `hostname` với `allowedHosts`, không kiểm tra protocol.

**Điều kiện bị khai thác** (theo advisory):
- Ứng dụng dùng `@angular/ssr/node` (`AngularNodeAppEngine` hoặc `createWebRequestFromNodeRequest`).
- Phải thoả ít nhất một trong các trường hợp:
  - `trustProxyHeaders` gồm `'forwarded'` hoặc là `true` (kể cả khi đặt qua `NG_TRUST_PROXY_HEADERS`), và `Forwarded` do client gửi tới được server. Trường hợp này áp dụng cho bản từ 22.1.0;
  - `trustProxyHeaders` gồm `'x-forwarded-host'` hoặc là `true`, và client gửi được `X-Forwarded-Host` rỗng. Advisory ghi `true` là mặc định ở nhánh 21.x LTS và trong migration `trust-proxy-headers` của v22;
  - `allowedHosts` có wildcard (`*.example.com` hoặc `*`), và proxy để dấu phẩy trong `Host` lọt tới Node.js.

**Hậu quả:**
- **Vượt kiểm soát truy cập theo path:** proxy hoặc WAF kiểm tra `/public`, nhưng SSR lại render `/admin`.
- **Đầu độc web cache:** cache dùng path làm key có thể lưu nội dung do kẻ tấn công chọn dưới một URL hợp lệ.
- Lọt scheme lạ qua `validateUrl()`; giá trị dị dạng gây lỗi HTTP 500.

Đây là advisory đi kèm bản siết *"harden proxy and host header parsing and validation"* ở `@angular/ssr` 22.3.1 và 21.2.33. Bản tin 2026-12-10 đã nhắc bản siết này khi advisory chưa được công bố.

## Vì sao quan trọng

- Ứng dụng SSR ở ngân hàng hay cơ quan nhà nước gần như luôn đứng sau reverse proxy, WAF hoặc CDN, đúng mô hình mà advisory mô tả. Kiểm soát truy cập theo path ở proxy và cache theo path là hai lớp rất hay gặp.
- Ở nhánh 21 LTS, `trustProxyHeaders` mặc định là `true`, nên nhiều dự án bị ảnh hưởng mà không hề tự bật gì.
- Nhánh v20 không có bản vá. Dự án v20 có SSR chỉ còn cách tạm thời ở proxy, hoặc nâng lên v21/v22.

## Ví dụ

```ts title="server.ts — chỉ tin đúng header mà proxy ghi đè (cách tạm thời theo advisory)"
const angularApp = new AngularNodeAppEngine({
  allowedHosts: ['example.com'],
  // Trước: trustProxyHeaders: true
  trustProxyHeaders: ['x-forwarded-host', 'x-forwarded-proto'],
});
```

```bash
npm ls @angular/ssr
ng update @angular/cli@22.3.1      # hoặc @angular/cli@21.2.33 với v21
```

## Việc nên làm

- **Áp dụng ngay:** nâng `@angular/ssr` lên 22.3.1, hoặc 21.2.33 với v21.
- **Áp dụng ngay** (nên làm cả khi đã nâng):
  - ở proxy hoặc load balancer, xoá hoặc ghi đè `Forwarded` và `X-Forwarded-*` do client gửi, thay vì chuyển tiếp hay nối thêm;
  - chặn request có `X-Forwarded-Host` rỗng hoặc có dấu phẩy trong `Host`.
- **Rà cấu hình:**
  - thay `trustProxyHeaders: true` bằng danh sách cụ thể;
  - tránh dùng wildcard trong `allowedHosts`.
- **Dự án v20 có SSR:** áp dụng hai bước ở proxy ngay, rồi lên kế hoạch nâng cấp, vì nhánh này không được vá.

:::quiz Ứng dụng Angular 21 SSR dùng `@angular/ssr@21.2.32` với cấu hình mặc định, đứng sau reverse proxy chuyển tiếp nguyên header `X-Forwarded-Host` từ client. Theo GHSA-6f35-j6gv-mcmq, nên làm gì?
- [ ] Không cần làm gì — chỉ v22 bị ảnh hưởng
- [x] Nâng lên 21.2.33, và cấu hình proxy ghi đè/xoá `X-Forwarded-*` từ client; cân nhắc `trustProxyHeaders` dạng danh sách
- [ ] Chỉ cần thêm `*` vào `allowedHosts`
- [ ] Hạ xuống v20 vì v20 không bị ảnh hưởng

Nhánh 21 bị ảnh hưởng ở `>= 21.0.0, < 21.2.33`, và `trustProxyHeaders: true` là mặc định ở 21.x. Wildcard trong `allowedHosts` là một điều kiện khai thác. v20 bị ảnh hưởng và không được vá.
:::
