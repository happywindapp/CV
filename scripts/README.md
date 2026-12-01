# Scripts

Scripts dùng chung toàn project: build CV, kiểm tra cấu trúc scaffold AI và đồng bộ skills.

## Build CV

- `build-cv-html.py` — `python -I scripts/build-cv-html.py <person>`: ghép `<person>/cv-template.html` + ảnh + logo + font + icon sprite thành `cv_<person>.html` tự chứa ở root. Quy trình: `docs/business/cv-build-workflow.md`.

## Scaffold AI (template)

- `apply-template.ps1` áp manifest `template.config.json` vào các file scaffold khai báo (thêm `-SyncRulesOnly` để chỉ đồng bộ block `gen:service-rules` từ `AGENTS.md` sang `.github/copilot-instructions.md` mà không chạm các file khác).
- `validate-template.ps1` kiểm scaffold, giới hạn kích thước `AGENTS.md`, đồng bộ Copilot/VS Code, frontmatter memory và skills.
- `sync-claude-skills.ps1` dựng bản phân phối `.claude/skills/` từ `.agents/skills/` (`-Check` để kiểm drift).
- `sync-claude-skills.py` bản Python 3 thuần stdlib tương đương `sync-claude-skills.ps1` cho môi trường không có `pwsh`.
- `sync-service-context.ps1` đưa rule, skills và memory theo service vào Git root service, đồng thời gộp các quyền deny vào `.claude/settings.json`. Xem [cách chọn context](../docs/agents/service-context.md).
- `check-service-context.ps1` kiểm drift trên các checkout service đã đăng ký, không sửa hay tải repo.
- `update-ai-clis.ps1` cập nhật phiên bản mới nhất cho các AI CLI trên máy cá nhân.
- `link-shared-skills.ps1` chỉ còn để tương thích: gọi `sync-claude-skills.ps1 -MigrateJunction`.

## Quy ước

- Tên file kebab-case mô tả rõ mục đích: `setup-env.ps1`, `seed-data.ps1`, `gen-api-contracts.py`.
- Mỗi script tự ghi 1 dòng mô tả ở đầu file.
- File `.ps1` không có UTF-8 BOM chỉ dùng ký tự ASCII trong mã nguồn để tương thích cả Windows PowerShell 5.1.
- Script phá hủy dữ liệu phải hỏi xác nhận trước khi chạy.
