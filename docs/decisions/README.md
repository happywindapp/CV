# Decisions (ADR) — `c:/CV`

Architecture Decision Records — quyết định kiến trúc đã chốt. AI đọc để hiểu **TẠI SAO** repo được tổ chức như vậy.

## Quy ước

- Mỗi quyết định = 1 file `NNNN-tieu-de-kebab.md` (số tăng dần).
- Cấu trúc: **Context → Decision → Consequences** (+ Status: proposed/accepted/superseded).

## Quyết định dự án

- **Workspace root = git repo `happywindapp/CV`** — `C:\CV` là repo duy nhất, không có service tách riêng ⇒ scaffold AI (`AGENTS.md`, `ai-context/`, `docs/`, `.agents/skills/`, `.claude/skills/`) commit chung repo sản phẩm.

### Cấu trúc AI workspace (từ template AI-Native)

- [0001. Hub là knowledge hub điều phối AI, không phải runtime](0001-hub-is-knowledge-hub-not-runtime.md)
- [0002. `AGENTS.md` là nguồn rule duy nhất](0002-agents-md-single-rule-source.md)
- [0003. Skills dùng chung ở `.agents/skills/`](0003-shared-skills-in-agents-skills.md)
- [0004. Memory dùng chung trong `ai-context/memory/`, trạng thái task ở tracker](0004-shared-memory-in-repo.md)
- [0005. Guardrail quan trọng được chặn bằng cấu hình](0005-hard-guardrails-over-text-rules.md)
