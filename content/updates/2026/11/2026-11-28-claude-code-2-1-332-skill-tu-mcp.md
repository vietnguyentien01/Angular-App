---
title: "Claude Code 2.1.331–2.1.332: skill từ MCP server (beta), hook PreSkillShellCommand, marketplace quản lý tự cập nhật từ 30/11"
date: 2026-11-28
summary: "Hai bản 23 và 25/11/2026: MCP server cung cấp được skill (beta, tên dạng server:skill), hook mới PreSkillShellCommand chặn lệnh shell của skill khi nạp, plugin có optionalDependencies, claude doctor kiểm tra kết nối API. Từ 30/11, marketplace trong extraKnownMarketplaces của managed settings sẽ tự cập nhật mặc định."
importance: medium
category: ai
tags: [claude-code, skills, mcp, hooks, plugins]
relatedTopics: [claude-code/extending, claude-code/guardrails]
sources:
  - title: Claude Code — Changelog (2.1.331, 2.1.332)
    url: https://code.claude.com/docs/en/changelog
---

## Có gì mới

Theo changelog chính thức:

**2.1.331 (23/11/2026)**
- Plugin manifest có `optionalDependencies`: plugin phụ được cài cùng plugin khai báo nó, nhưng tắt hoặc gỡ được riêng.
- `claude doctor` có thêm mục kiểm tra kết nối API, báo mã HTTP hoặc lỗi, hoặc lý do không kiểm tra.
- Code Mode chạy được trong phiên terminal trên Amazon Bedrock, Google Cloud Agent Platform, Microsoft Foundry và Claude Platform on AWS.
- Biến môi trường `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION` xin response không nén, dùng khi proxy công ty cắt cụt response nén. Changelog ghi chưa khuyến nghị cho self-hosted runner và Remote Control.
- **Thay đổi sắp tới, từ 30/11/2026 trở đi:** marketplace khai báo trong `extraKnownMarketplaces` của managed settings sẽ **tự cập nhật theo mặc định**. Muốn giữ nguyên một marketplace thì đặt `"autoUpdate": false` trên mục đó.

**2.1.332 (25/11/2026)**
- **Skill từ MCP server (beta):** skill do MCP server cung cấp hiện trong menu `/` với tên `server:skill`. Skill khác giữ tên cũ.
- **Hook event `PreSkillShellCommand`:** từ chối được lệnh shell inline của một skill hoặc command lúc nó được nạp. Trên bản 2.1.331 trở về trước, settings có khai báo event này sẽ mở một hộp thoại khi khởi động.
- `computer-use` thành tên skill dành riêng trên Mac đã bật computer use; skill hoặc command tự viết trùng tên sẽ không nạp.
- `--model default` chuyển sang model cũ hơn khi model mặc định không khả dụng, thay vì dừng với lỗi.
- OpenTelemetry: `service.name` mặc định của phiên Code tab trên desktop đổi thành `claude-code-desktop`.
- `/schedule` và các hộp thoại quyền dùng tên "cloud scheduled task" thay cho "routine". `/routines` vẫn dùng được.

## Vì sao quan trọng

- **Skill từ MCP server** cho phép team đóng gói quy trình (vd "review theo chuẩn Angular công ty") ngay trong MCP server nội bộ mà mọi người đã kết nối, thay vì phải copy skill vào từng repo. Đổi lại, skill từ server bên ngoài cũng là nội dung bên thứ ba vào context, nên chỉ kết nối server tin cậy.
- **`PreSkillShellCommand`** lấp một khoảng trống bảo mật: skill có thể chạy lệnh shell inline lúc nạp. Team đặt quy định trong managed settings giờ có điểm chặn riêng cho loại lệnh này, ngoài `PreToolUse`.
- **Marketplace tự cập nhật** thuận tiện, nhưng ở môi trường cần kiểm soát thay đổi (ngân hàng, cơ quan nhà nước), plugin có thể đổi hành vi mà không qua duyệt. Cần quyết định trước 30/11.
- Ai lọc log OpenTelemetry theo `service.name = claude-code` sẽ mất dữ liệu phiên desktop nếu không cập nhật bộ lọc.

## Ví dụ

```jsonc title="managed-settings.json — thêm autoUpdate: false vào mục marketplace đã có"
{
  "extraKnownMarketplaces": {
    "cong-ty": {
      // ...giữ nguyên phần khai báo nguồn hiện có...
      "autoUpdate": false
    }
  }
}
```

```bash
# Kiểm tra nhanh khi Claude Code không gọi được API sau proxy công ty
claude doctor
```

## Việc nên làm

- **Áp dụng ngay:** người quản lý managed settings rà các mục `extraKnownMarketplaces` trước 30/11 và đặt `"autoUpdate": false` cho marketplace cần duyệt thay đổi.
- **Theo dõi:** skill từ MCP server vẫn đang beta. Trước khi dựa vào nó cho quy trình chung, xem tài liệu skill và hook trên code.claude.com.
- **Quy trình:** cập nhật bộ lọc OpenTelemetry (hoặc đặt `OTEL_SERVICE_NAME`) nếu team theo dõi chi phí hay hoạt động của Claude Code qua OTel.

:::quiz Công ty khai báo marketplace plugin nội bộ trong `extraKnownMarketplaces` của managed settings và muốn mọi thay đổi plugin phải qua duyệt. Theo changelog 2.1.331, cần làm gì trước ngày 2026-11-30?
- [ ] Không cần làm gì — marketplace quản lý không bao giờ tự cập nhật
- [x] Đặt `"autoUpdate": false` trên mục marketplace đó
- [ ] Gỡ toàn bộ plugin
- [ ] Đổi tên marketplace thành `computer-use`

Changelog ghi: từ 30/11/2026 trở đi, marketplace trong `extraKnownMarketplaces` của managed settings sẽ tự cập nhật theo mặc định; `"autoUpdate": false` trên từng mục để giữ nguyên.
:::
