# Architecture — `c:/CV`

> Kiến trúc sản phẩm: chưa chốt (xem CV-1 trong `ai-context/working/issues-open.md`).

## Cấu trúc repo hiện tại

| Thành phần | Vai trò |
|-----------|---------|
| `AGENTS.md` (rule chung), `CLAUDE.md`, `.github/copilot-instructions.md` | Config auto-load cho từng AI tool |
| `.agents/skills/` (+ bản sinh `.claude/skills/`) | Skills dùng chung, có commit |
| `ai-context/` | Context, memory, prompts |
| `docs/` | Single source of truth |
| `plans/` | Kế hoạch triển khai + reports nội bộ |
| `scripts/`, `template.config.json`, `.template-version` | Apply/validate template, đồng bộ skills |
| `CV/` | Thư mục con rỗng, chưa track trong git; vai trò chưa xác định |
