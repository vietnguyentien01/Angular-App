---
title: "TypeScript 7.1 RC: import attributes trong ambient module, source phase imports, es2026 ổn định và API mới"
date: 2026-12-10
summary: "TypeScript 7.1 RC ra ngày 04/12/2026: khai báo module theo import attributes (type: css/text/bytes), source phase imports, --target/--lib es2026 ổn định, API mới theo entry point typescript/sync, typescript/async… Đây là bản RC. Dự án Angular cần chờ Angular công bố hỗ trợ trước khi nâng."
importance: medium
category: frontend
tags: [typescript, release, rc]
relatedTopics: [typescript/config, typescript/classes-modules]
sources:
  - title: TypeScript Blog — Announcing TypeScript 7.1 RC
    url: https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/
---

## Có gì mới

Bài blog *Announcing TypeScript 7.1 RC* đăng ngày 2026-12-04. Cài thử bằng `npm install -D typescript@rc`. Trên npm, bản RC có tên `7.1.1-rc`.

- **Import attributes trong ambient module.** Khai báo kiểu cho import dựa trên attribute, ví dụ `declare module "*" with { type: "css" }`. Các kiểu `"text"` và `"bytes"` cũng dùng được.
- **Source phase imports**: `import source x from "..."` và `import.source(...)`. Ví dụ điển hình là module WebAssembly. Vite 8.4 cũng hỗ trợ cú pháp này cho Wasm (xem bản tin 2026-11-28).
- **`--target es2026` / `--lib es2026` ổn định.** Có `Math.sumPrecise`, `Iterator.concat`, `Array.fromAsync`, cùng các API khác.
- **`--lib esnext`** thêm các method đang ở dạng đề xuất:
  - `Promise.allKeyed` / `allSettledKeyed`;
  - `Iterator.zip` / `zipKeyed`;
  - `Iterator.prototype.chunks` / `join` / `includes`.
- **API mới của TypeScript 7.1**, chia theo entry point `typescript/sync`, `typescript/async`, `typescript/fs`, `typescript/ast`. Có snapshot và lớp virtual file system.
- **Content mappers** khai báo trong tsconfig (`"contentMappers"`), cần flag `--runExternalCode`.
- Option mới `--disableDynamicImportExtensionRewriting`.
- Bản build WebAssembly wasip1, hiện **đang thử nghiệm**.

Bài blog có mục thay đổi hành vi, chẳng hạn kiểu DOM sinh lại trong `lib.d.ts` có thể làm kết quả type-check thay đổi. Đọc bài gốc trước khi thử trên dự án lớn.

## Vì sao quan trọng

- Angular compiler ràng buộc chặt với phiên bản TypeScript. Dự án Angular **không** nên tự nâng lên RC trên nhánh chính. Hãy chờ Angular công bố hỗ trợ TypeScript 7.1 trong một bản phát hành.
- `Iterator.concat`, `Array.fromAsync` và `Math.sumPrecise` dùng được qua `lib: es2026` khi trình duyệt mục tiêu hỗ trợ. Lưu ý: TypeScript chỉ cung cấp kiểu, không polyfill.
- Kiểu cho import theo attribute (`type: "css"`, `"text"`) giúp bỏ bớt file `*.d.ts` tự viết cho asset trong monorepo, khi toolchain hỗ trợ.

## Ví dụ

```ts
// Trước: khai báo chung cho mọi file .css
declare module '*.css' {
  const sheet: CSSStyleSheet;
  export default sheet;
}

// TypeScript 7.1: khai báo theo import attribute
declare module '*' with { type: 'css' } {
  const sheet: CSSStyleSheet;
  export default sheet;
}
```

```bash
# Thử trên nhánh riêng, không áp vào dự án Angular chính
npm install -D typescript@rc
npx tsc --noEmit
```

## Việc nên làm

- **Theo dõi:** bản stable của TypeScript 7.1 và thông báo của Angular về việc hỗ trợ nó.
- **Thử nghiệm:** thư viện TypeScript thuần hoặc công cụ nội bộ có thể chạy `tsc --noEmit` với RC để phát hiện sớm lỗi do thay đổi hành vi.
- **Chưa cần quan tâm:** bản build wasip1 và content mappers, vì đều mới và cần cấu hình riêng.

:::quiz Ngày 2026-12-10, team Angular 22 muốn dùng `declare module '*' with { type: 'css' }` của TypeScript 7.1. Cách làm hợp lý?
- [ ] Nâng `typescript@rc` ngay trên nhánh chính
- [x] Thử trên nhánh riêng; chỉ nâng khi TypeScript 7.1 stable và Angular công bố hỗ trợ
- [ ] Tính năng này đã có từ TypeScript 5
- [ ] Angular tự cài TypeScript 7.1

TypeScript 7.1 mới ở giai đoạn RC (04/12/2026). Angular compiler gắn với các phiên bản TypeScript được hỗ trợ cụ thể.
:::
