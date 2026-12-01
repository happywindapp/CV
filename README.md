# CV

CV cá nhân dạng trang HTML tĩnh tự chứa, song ngữ EN/VI, public qua GitHub Pages. Quy trình: `docs/business/cv-build-workflow.md`.

Repo chứa scaffold AI (template AI-native v1.3.2). AI agent đọc `AGENTS.md` và `ai-context/project-context.md` trước, tài liệu ở `docs/INDEX.md`.

## Sau khi clone

Không cần bước phụ: skills dùng chung `.agents/skills/` và bản sinh `.claude/skills/` đã được commit. Sửa skill xong chạy:

```powershell
pwsh -File scripts/sync-claude-skills.ps1
```
