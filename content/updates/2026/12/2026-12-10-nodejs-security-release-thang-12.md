---
title: "Node.js vá 17 lỗ hổng (09/12/2026), 4 mức high ở HTTP/2 và TLS: nâng server SSR và CI lên 22.24.0 / 24.24.0 / 26.15.0"
date: 2026-12-10
summary: "Đợt vá bảo mật Node.js ngày 09/12/2026 cho ba nhánh 22.x, 24.x, 26.x sửa 17 CVE (4 high, 12 medium, 1 low). Lỗi nằm chủ yếu ở HTTP/2 và TLS: crash từ xa, renegotiation giữ trạng thái authorized sai, bỏ qua kiểm tra hostname khi resume session. Bản vá là 22.24.0, 24.24.0 và 26.15.0."
importance: high
category: frontend
tags: [nodejs, security, ssr, tls]
relatedTopics: [angular/ssr, angular/security, nodejs/auth-security]
sources:
  - title: Node.js — Wednesday, December 9, 2026 Security Releases
    url: https://nodejs.org/en/blog/vulnerability/december-2026-security-releases
  - title: Node.js — Release index (dist/index.json)
    url: https://nodejs.org/dist/index.json
---

## Có gì mới

Trang thông báo bảo mật của Node.js (ngày 2026-12-09) liệt kê **17 CVE**: 4 high, 12 medium, 1 low. Các nhánh bị ảnh hưởng là 22.x, 24.x và 26.x, trừ một số lỗi chỉ ở 24.x/26.x hoặc chỉ ở 26.x.

Theo `nodejs.org/dist/index.json`, các bản vá đều được đánh dấu `security: true`:

| Nhánh | Bản vá |
|---|---|
| 26.x (Active LTS) | **26.15.0** |
| 24.x (LTS) | **24.24.0** |
| 22.x (LTS) | **22.24.0** |

Bốn lỗi mức **high**:
- **CVE-2026-143941**: use-after-free trong HTTP/2 khi stream dùng `respondWithFD()` bị reset. Hậu quả là crash từ xa.
- **CVE-2026-143942**: sau TLS renegotiation, kết nối vẫn giữ `authorized: true` dù client đã đổi sang certificate không hợp lệ.
- **CVE-2026-143943**: với địa chỉ IPv6 trong ngoặc vuông, bước so khớp IP SAN bị bỏ qua, nên certificate cấp cho tên DNS lại xác thực được một endpoint IPv6. Đây là bản vá chưa đủ của CVE-2026-106072.
- **CVE-2026-143948**: public key PEM có header `Proc-Type`/`DEK-Info` khiến OpenSSL chờ nhập pass phrase từ stdin hoặc TTY, làm treo event loop.

Các lỗi medium chủ yếu thuộc nhóm TLS và mTLS:
- session resumption bỏ qua kiểm tra hostname hoặc danh tính;
- SNI context thừa hưởng CA mặc định hoặc không áp CRL;
- `checkServerIdentity` bị bỏ qua khi dùng `http.request()` với `https.Agent`;
- credential của proxy lộ trong message `ERR_PROXY_INVALID_CONFIG`.

Đợt vá cũng nâng các dependency llhttp, OpenSSL, undici và zstd.

## Vì sao quan trọng

- **Server Angular SSR** chạy trên Node.js và thường dùng HTTP/2 hoặc TLS trực tiếp, hoặc gọi API nội bộ qua HTTPS có mTLS. Mô hình này phổ biến ở ngân hàng và bảo hiểm. Nhóm lỗi TLS/mTLS ở đợt này ảnh hưởng đúng kiểu kết nối đó.
- CI và build agent tải dependency qua proxy có credential. Lỗi lộ credential của proxy trong message lỗi có thể khiến credential đó nằm lại trong log build.
- Đây là đợt vá thứ hai trong một tháng (xem bản tin 2026-11-12), và lại có CVE là "bản vá chưa đủ" của lỗi trước. Nên dùng image Node có tag theo patch version và tự động hoá việc nâng.

## Ví dụ

```dockerfile
# Trước
FROM node:24.22.3-alpine
# Sau
FROM node:24.24.0-alpine
```

```yaml
# GitHub Actions
- uses: actions/setup-node@v4
  with:
    node-version: '24.24.0'
```

```bash
node -v   # kiểm tra trên server SSR và CI runner
```

## Việc nên làm

- **Áp dụng ngay:** nâng Node trên server SSR, CI runner và image Docker lên 22.24.0, 24.24.0 hoặc 26.15.0 tuỳ nhánh đang dùng.
- **Áp dụng ngay:** dịch vụ có mTLS hoặc TLS renegotiation nên rà log sau khi nâng. Kiểm tra lại cấu hình `ca`, CRL và SNI theo danh sách CVE.
- **Quy trình:** đăng ký nhận thông báo bảo mật của Node.js. Đưa phiên bản Node vào danh mục cần kiểm tra mỗi tháng, cùng với Angular và các dependency.

:::quiz Server Angular SSR trong container dùng `node:22.23.5`. Theo thông báo bảo mật Node.js ngày 2026-12-09, cần làm gì?
- [ ] Không cần — 22.23.5 là bản vá tháng 11
- [x] Nâng lên 22.24.0, bản vá bảo mật của nhánh 22.x trong đợt tháng 12
- [ ] Bắt buộc lên 26.x vì 22.x không được vá
- [ ] Chỉ cần nâng Angular

Đợt 09/12 vá cả ba nhánh 22.x, 24.x, 26.x. Theo nodejs.org/dist, bản vá của nhánh 22.x là 22.24.0.
:::
