---
title: "Vite 8.4 thêm chế độ allow-list cho dev server, Nx 24.1 siết bảo mật cho monorepo Angular"
date: 2026-11-28
summary: "Vite 8.4.0 (26/11/2026) thêm server.fs.strict: 'extended' để kiểm tra cả module do plugin nạp, kèm phát hiện dev server chạy trùng. Nx 24.1.0 (26/11) giới hạn CORS dev server angular-rspack về localhost và vá nhiều dependency. Dự án Angular CLI vẫn dùng vite 8.3.8 do @angular/build ghim, nên chưa cần làm gì."
importance: medium
category: frontend
tags: [vite, nx, security, monorepo, angular-cli]
relatedTopics: [angular/cli-project, angular/security]
sources:
  - title: Vite Blog — Vite 8.4 is out! (2026-11-26)
    url: https://vite.dev/blog/announcing-vite8-4
  - title: vitejs/vite — packages/vite/CHANGELOG.md (8.4.0)
    url: https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md
  - title: nrwl/nx — Release 24.1.0
    url: https://github.com/nrwl/nx/releases/tag/24.1.0
---

## Có gì mới

**Vite 8.4.0** ra ngày 2026-11-26. Bài blog chính thức và changelog không ghi breaking change nào. Những điểm đáng chú ý:

- **File serve theo allow-list.** Option mới `server.fs.strict: 'extended'` áp kiểm tra `server.fs` lên cả các module do plugin nạp. Kết hợp với `server.fs.allow: []` sẽ bật chế độ allow-list. Nhóm Vite dự định đưa chế độ này thành mặc định ở major tiếp theo.
- **Phát hiện tiến trình trùng.** Nếu dev server của cùng project đang chạy, Vite thoát. Muốn bỏ qua thì dùng `--bypass-lock`.
- Subpath imports (`#...`) dùng được trong CSS `url()`. Bài blog khuyên dùng cách này thay cho `resolve.alias` và tsconfig `paths`.
- `dev.sourcemap.css` thay cho `css.devSourcemap`.
- `--configLoader` đã ổn định, giá trị `--configLoader=runner` bị deprecate.
- Changelog có mục refactor *"remove `optimizeDeps.rollupOptions`"*.
- Đang thử nghiệm: bundled dev mode cho SSR (bài blog ghi là *highly experimental*) và Wasm source phase import (gắn với TypeScript 7.1, hiện đang beta).

**Nx 24.1.0** (release trên GitHub ngày 2026-11-26). Các mục liên quan tới Angular và bảo mật:

- `angular-rspack`:
  - CORS của dev server chỉ chấp nhận origin localhost.
  - Có option phục vụ SSR ngay từ dev server.
  - Lỗi prerender được báo thành lỗi build.
  - Lazy compilation tắt mặc định trên rspack 2.
- `core`:
  - Project graph chỉ phục vụ request cùng origin trên máy local.
  - Kiểm tra quyền sở hữu thư mục socket của daemon.
  - Không đưa credential Nx Cloud và tham số task vào analytics hay URL.
- Nâng dependency để vá advisory: `undici` 7.30.1, `minimatch` 11, các gói HTTP/XML/archive.
- ESLint v10 thành mặc định, có migration cho workspace hiện có.

## Vì sao quan trọng

- **Dự án dùng Angular CLI** (`@angular/build`) **chưa bị ảnh hưởng.** Angular ghim chính xác phiên bản Vite. Kiểm tra bằng `npm view` ngày 2026-11-28: `@angular/build@22.3.0` dùng `vite@8.3.8`, `21.2.31` dùng `vite@7.3.8`. Muốn dùng 8.4 thì phải chờ Angular CLI nâng; không nên tự ép bằng `overrides` (lệch khỏi bản Angular đã kiểm thử).
- Chuỗi lỗ hổng dev server năm nay (xem bản tin 2026-11-16) cho thấy dev server mở ra mạng là rủi ro thật. Chế độ allow-list là hướng Vite sẽ đi; khi Angular CLI nâng lên, cấu hình dev server sẽ chặt hơn.
- **Monorepo Nx** trong ngân hàng, bảo hiểm thường chạy dev server trong dev container hoặc máy dùng chung. Các bản vá CORS, project graph và socket ở 24.1 giảm đúng nhóm rủi ro này.

## Ví dụ

```bash
# Dự án Angular CLI: xem Vite thực sự được cài
npm ls vite
# └─┬ @angular/build@22.3.0
#   └── vite@8.3.8

# Monorepo Nx: nâng có migration tự động
npx nx migrate 24.1.0
npm install
npx nx migrate --run-migrations
```

```ts title="vite.config.ts — dự án dùng Vite trực tiếp (không qua Angular CLI)"
export default defineConfig({
  server: {
    fs: {
      strict: 'extended', // kiểm tra cả module do plugin nạp
      allow: [],          // kết hợp với 'extended' để bật allow-list mode
    },
  },
});
```

## Việc nên làm

- **Áp dụng ngay:** monorepo Nx, nhất là có `angular-rspack` hoặc dev server mở ra mạng: lên Nx 24.1.0 bằng `nx migrate`. Đọc kỹ migration ESLint v10 trước khi merge.
- **Theo dõi:** bản `@angular/build` tiếp theo có nâng lên Vite 8.4 hay không. Khi đó thử `server.fs.strict: 'extended'` trên nhánh riêng.
- **Chưa cần quan tâm:** bundled dev mode SSR và Wasm source phase import, cả hai còn thử nghiệm.

:::quiz Ngày 2026-11-28, dự án Angular 22 dùng `@angular/build@22.3.0` muốn bật `server.fs.strict: 'extended'` của Vite 8.4. Cách đúng là gì?
- [ ] Thêm `"overrides": { "vite": "8.4.0" }` rồi bật option ngay
- [x] Chờ bản `@angular/build` nâng lên Vite 8.4 — bản 22.3.0 ghim `vite@8.3.8`, chưa có option này
- [ ] Option đã có sẵn từ Vite 8.3.8
- [ ] Chuyển project sang Nx 24.1 là có option này

Angular CLI ghim chính xác phiên bản Vite; ép bản khác bằng `overrides` làm lệch khỏi phiên bản đã kiểm thử. `server.fs.strict: 'extended'` mới có từ Vite 8.4.0 (2026-11-26).
:::
