---
title: "Claude Code 2.1.347–2.1.348: CLAUDE_CONFIG_DIR không nạp ~/.claude, allow rule không phủ xargs, /code-review ẩn lỗi nhỏ"
date: 2026-12-16
summary: "Hai bản 14–15/12/2026 có nhiều thay đổi phá vỡ: đặt CLAUDE_CONFIG_DIR thì hướng dẫn trong ~/.claude không còn được nạp; allow rule như Bash(rm *) không còn phủ lệnh chạy qua xargs; $N trong skill chỉ nhận một chữ số; TLS từ chối certificate gốc/trung gian không đánh dấu CA. /code-review ở dưới mức effort max ẩn lỗi nhỏ theo mặc định."
importance: medium
category: ai
tags: [claude-code, permissions, skills, breaking-change]
relatedTopics: [claude-code/guardrails, claude-code/extending, claude-code/commands]
sources:
  - title: Claude Code — Changelog (2.1.347, 2.1.348)
    url: https://code.claude.com/docs/en/changelog
---

## Có gì mới

**2.1.347 (14/12/2026)**: các mục changelog đánh dấu là breaking hoặc đổi mặc định:
- Đặt `CLAUDE_CONFIG_DIR` thì hướng dẫn trong `~/.claude` **không còn được nạp**. Muốn giữ, thêm `@~/.claude/CLAUDE.md`.
- TLS từ chối certificate gốc hoặc trung gian **không được đánh dấu là CA**.
- Allow rule Bash như `Bash(rm *)`, `Bash(sed *)` **không còn phủ lệnh chạy qua `xargs`**. Các lệnh đó giờ sẽ hỏi, hoặc bị từ chối trong `claude -p`.
- Agent SDK và Claude Code GitHub Actions: lệnh Bash chỉ đọc nhưng có cú pháp shell như `$` hay ngoặc giờ cần quyền hoặc allow rule `Bash`.
- Trong skill và command, `$N` chỉ nhận một chữ số. `$N` đứng sau một hoặc hai chữ in hoa (vd `ID$1`) được giữ nguyên chữ. Dùng `$ARGUMENTS[1]` khi cần.

Thay đổi và bổ sung khác trong 2.1.347:
- `/remote-control <message>` vừa bật Remote Control vừa gửi message; `/remote-control off` để tắt.
- `/logout` yêu cầu các MCP server thu hồi đăng nhập.
- Hỏi trước khi tiếp tục hội thoại trên tài khoản hoặc tổ chức khác.
- Chặn `rm` thư mục home, cả ổ đĩa hoặc thư mục hệ thống cấp cao nhất.
- Thêm `/eval-builder` (beta).
- Thời gian chờ phản hồi đầu tiên qua gateway, Bedrock, Vertex, Foundry là 5 phút; chỉnh bằng `CLAUDE_STREAM_IDLE_TIMEOUT_MS`.

**2.1.348 (15/12/2026)**:
- `/code-review` trên Opus 5.5 và Fable, ở mọi mức effort dưới max, **ẩn lỗi nhỏ theo mặc định**. Dùng `--include-nits` hoặc `--include-pre-existing` để hiện lại.
- Auto memory: `MEMORY.md` không còn được coi là hướng dẫn phải làm theo đúng từng chữ.
- `claude -p` dừng trước khi hội thoại của một plan tiếp tục trên Console API key. Dùng `--fork-session` hoặc `--allow-account-switch`.
- Hook `UserPromptSubmit` nhận thêm input `attachments`.

## Vì sao quan trọng

- **Dev container và máy có nhiều tài khoản** thường đặt `CLAUDE_CONFIG_DIR`. Sau khi nâng, quy ước cá nhân trong `~/.claude/CLAUDE.md` có thể biến mất mà không báo gì.
- **Proxy công ty dùng TLS inspection** với certificate tự ký không đúng chuẩn có thể làm Claude Code mất kết nối sau khi nâng. Cần báo bộ phận hạ tầng kiểm tra trường CA của certificate.
- **Allowlist trong CI** dựa vào `Bash(sed *)` hay `Bash(rm *)` cho pipeline có `xargs` sẽ bắt đầu bị từ chối trong `claude -p`.
- Skill có đối số dạng `$10` hoặc `ID$1` sẽ cho ra kết quả khác trước.

## Ví dụ

```md title="CLAUDE.md trong thư mục CLAUDE_CONFIG_DIR — giữ hướng dẫn cá nhân cũ"
@~/.claude/CLAUDE.md
```

```md title="SKILL.md — đối số rõ ràng"
<!-- Trước: dễ bị hiểu sai từ 2.1.347 -->
Tạo ticket ID$1 cho module $0
<!-- Sau -->
Tạo ticket ID$ARGUMENTS[1] cho module $ARGUMENTS[0]
```

## Việc nên làm

- **Áp dụng ngay:**
  - ai dùng `CLAUDE_CONFIG_DIR`: thêm dòng import ở trên rồi kiểm tra bằng `/memory`;
  - rà allowlist CI có `xargs`;
  - rà skill có `$N` hai chữ số hoặc `$N` đứng sau chữ in hoa.
- **Kiểm tra hạ tầng:** sau khi nâng, chạy `claude doctor` sau proxy TLS inspection. Nếu lỗi certificate, kiểm tra certificate gốc hoặc trung gian có được đánh dấu CA không.
- **Theo dõi:** `/code-review` giờ ẩn nit theo mặc định. Muốn review kỹ thì thêm `--include-nits`.

Các bài *Viết skill* và *Biến môi trường quan trọng* trong môn Claude Code đã được cập nhật theo các thay đổi này.

:::quiz Từ Claude Code 2.1.347, dev container đặt `CLAUDE_CONFIG_DIR=/workspace/.claude-config`. Quy ước cá nhân trong `~/.claude/CLAUDE.md` không còn được áp dụng. Cách khắc phục theo changelog?
- [ ] Bỏ `CLAUDE_CONFIG_DIR`
- [x] Thêm dòng `@~/.claude/CLAUDE.md` để import lại hướng dẫn đó
- [ ] Chạy `/release-notes`
- [ ] Copy CLAUDE.md vào `.claude/settings.json`

Changelog 2.1.347 ghi: khi đặt `CLAUDE_CONFIG_DIR`, hướng dẫn trong `~/.claude` không còn được nạp; thêm `@~/.claude/CLAUDE.md` để giữ.
:::
