# Server Config (EXAMPLE)

> Copy file này thành `server-config.md` (đã gitignore) rồi điền giá trị thật của bạn.
> TUYỆT ĐỐI KHÔNG commit `server-config.md`. File này chỉ liệt kê TÊN biến, không có giá trị.
>
> Bảng dưới sinh từ `template.config.json` (services + datastores + messaging) qua
> `pwsh scripts/apply-template.ps1` — đừng sửa tay phần giữa marker `gen:env`.

## Biến môi trường theo tier

<!-- BEGIN gen:env -->
**datastore**

| Store | Env vars |
|-------|----------|

**messaging**

| Type | Env var |
|------|---------|
<!-- END gen:env -->

## Notes

- `{{host}}` / `{{port}}` là placeholder điền khi copy sang `server-config.md` thật.
- Mọi giá trị nhạy cảm sống trong `server-config.md` (gitignored) hoặc secret manager.
- Không hardcode credentials vào code/docs.
- **DB cho AI agent:** `*_USER`/`*_PASSWORD` của datastore phải là tài khoản **chỉ có quyền đọc** (`SELECT`). Tài khoản có quyền ghi không đưa vào file này — đây là lớp chặn DB read-only đúng với mọi AI tool ([ADR 0005](docs/decisions/0005-hard-guardrails-over-text-rules.md)).
