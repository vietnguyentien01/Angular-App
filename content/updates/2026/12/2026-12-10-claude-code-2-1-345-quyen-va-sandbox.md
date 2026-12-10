---
title: "Claude Code 2.1.335–2.1.345: acceptEdits hỏi trước lệnh mv, auto mode chặt hơn, /release-notes đổi thành /changelog"
date: 2026-12-10
summary: "Các bản 03–10/12/2026 siết quyền: acceptEdits hỏi trước mỗi lệnh mv; auto mode bỏ qua approval từ hook của skill, command, agent; sandbox.autoAllowBashIfSandboxed không còn tự duyệt trong auto mode; sandbox không đọc credential đã lưu theo mặc định. /release-notes đổi tên thành /changelog, claude -p thoát lỗi khi auto mode không kiểm tra được hành động."
importance: medium
category: ai
tags: [claude-code, permissions, sandbox, auto-mode, ci]
relatedTopics: [claude-code/guardrails, claude-code/automation, claude-code/commands]
sources:
  - title: Claude Code — Changelog (2.1.335 → 2.1.345)
    url: https://code.claude.com/docs/en/changelog
---

## Có gì mới

Những thay đổi đáng chú ý theo changelog chính thức:

**Quyền và auto mode**
- **2.1.340**: acceptEdits **hỏi trước mỗi lệnh `mv`**. Phiên chạy headless, chạy nền hoặc chạy theo lịch ở mode này cần allow rule, ví dụ `Bash(mv *)`.
- **2.1.341**: `"defaultMode": "default"` ở cấp cao nhất của user settings hoặc managed settings giờ khởi động phiên ở Manual. Trước đó phiên có thể khởi động ở auto mode.
- **2.1.345**:
  - auto mode bỏ qua approval từ hook của skill, command và agent; hook trong settings và plugin vẫn approve được;
  - `sandbox.autoAllowBashIfSandboxed` không còn tự duyệt lệnh Bash trong auto mode;
  - bỏ câu hỏi một lần trước lần đọc đầu tiên ngoài thư mục làm việc. Muốn chặn kiểu đọc này thì dùng `permissions.blockReadsOutsideWorkingDirectories`.

**Sandbox**
- **2.1.341**: lệnh trong sandbox không đọc login đã lưu (SSH, cloud…) theo mặc định. Mở từng cái bằng `sandbox.filesystem.allowRead`, hoặc mở hết bằng `sandbox.credentials.preset: "none"`.
- **2.1.345**: giá trị `sandbox` không hợp lệ trong managed settings không còn bị bỏ qua. Nó có thể hạn chế lệnh hoặc làm Claude Code dừng khi khởi động.

**Headless và CI**
- **2.1.337**: `claude -p` và SDK thoát với mã 1, kèm `is_error: true`, khi auto mode không kiểm tra được một hành động. Đặt `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` để giữ hành vi cũ.
- **2.1.341**: `claude -p` dừng trước khi tiếp tục phiên của tài khoản hoặc API key khác. Cho phép bằng `--allow-account-switch`.
- **2.1.341**: gợi ý phím trong hộp thoại chuyển sang chữ thường, ví dụ "enter to confirm". Script nào so khớp chuỗi cũ cần sửa.

**Lệnh và tính năng**
- **2.1.345**:
  - `/release-notes` đổi tên thành `/changelog`, tên cũ vẫn dùng được;
  - `claude login` / `claude logout` chỉ sang `claude auth login` / `claude auth logout`;
  - hook nhận thêm field `model` và `context_window`.
- **2.1.337**: thêm `/plugin install <git address>`.
- **2.1.336**: `/model` ẩn các model đã retire, trừ model đang dùng.
- **2.1.336**: WebFetch bỏ cuộc sau 30 giây không nhận được dữ liệu.

## Vì sao quan trọng

- **Script CI có thể hỏng mà không đổi dòng code nào.** Trường hợp hay gặp:
  - job dùng `--permission-mode acceptEdits` có bước `mv` giờ bị chặn vì không có ai duyệt;
  - job dùng auto mode giờ thoát với mã 1 thay vì chạy tiếp;
  - script so khớp text trong hộp thoại không còn khớp.
- Các thay đổi đi theo hướng **an toàn hơn theo mặc định**: hook của skill không tự cấp quyền trong auto mode, và sandbox không đọc credential đã lưu. Với môi trường ngân hàng và cơ quan nhà nước, đây là thay đổi có lợi, nhưng cần cập nhật allowlist cho đúng.
- Managed settings sai giờ gây lỗi thay vì bị bỏ qua. Người quản trị nên kiểm tra lại cấu hình `sandbox` trước khi đẩy bản mới cho cả team.

## Ví dụ

```json title=".claude/settings.json — job CI ở acceptEdits cần đổi tên file"
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": ["Bash(mv src/legacy/* src/app/*)"]
  }
}
```

```bash
# Kiểm tra bản đang dùng và xem changelog ngay trong phiên
claude --version
# trong phiên: /changelog
```

## Việc nên làm

- **Áp dụng ngay:**
  - rà các job `claude -p` dùng acceptEdits hoặc auto mode, rồi thêm allow rule cụ thể (hạn chế dùng `Bash(mv *)` quá rộng);
  - xử lý mã thoát 1 thay vì coi đó là lỗi hạ tầng.
- **Áp dụng ngay:** người quản trị kiểm tra khối `sandbox` trong managed settings, và xem có lệnh nào cần credential đã lưu (`allowRead`) không.
- **Theo dõi:** các bài trong môn Claude Code đã được cập nhật theo các thay đổi này (permission mode, sandbox, slash command).

:::quiz Từ Claude Code 2.1.340, job CI chạy `claude -p --permission-mode acceptEdits` cần đổi tên file bằng `mv`. Không có allow rule cho `mv`, điều gì xảy ra?
- [ ] `mv` vẫn được tự duyệt như trước
- [x] `mv` cần được duyệt, mà headless không có ai duyệt — cần thêm allow rule cụ thể cho lệnh `mv`
- [ ] Claude tự chuyển sang bypassPermissions
- [ ] `mv` được chạy trong sandbox nên không cần hỏi

Changelog 2.1.340: acceptEdits hỏi trước mỗi lệnh `mv`. Phiên headless, chạy nền hoặc chạy theo lịch cần allow rule như `Bash(mv *)`, và nên viết hẹp hơn nếu được.
:::
