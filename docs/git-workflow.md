# Quy trình git cho nhóm JobStudent

## 0. Cài đặt một lần

```bash
cd C:\...\JobStudent
git config user.name "trantam"
git config user.email "trantamttkmini@gmail.com"
git config --get user.email        # kiểm tra
```

## 1. Kéo mới nhất trước khi làm

```bash
git switch trantam
git fetch upstream --prune
git merge upstream/main
```

- Nhánh mình chưa có commit riêng → tự động fast-forward.
- Có conflict: `git status` xem file đánh dấu `UU`, sửa tay, `git add <file>`, `git commit`, rồi build lại. Huỷ giữa chừng: `git merge --abort`.

## 2. Sửa code + kiểm tra

```bash
npx ng build --configuration development
npx ng test --watch=false
npm start                         # http://localhost:4200 để xem thử
```

## 3. Ghi CHANGELOG

Mở `CHANGELOG.md`, thêm đúng một dòng dưới `## [Unreleased]` trong nhóm phù hợp (`Added` / `Changed` / `Fixed` / `Removed` / `Docs`):

```md
### Added
- Mô tả tính năng mới (#PR) — @tenthanhvien
```

Không sửa các mục đã phát hành.

## 4. Commit

```bash
git status                        # xem file nào sẽ commit
git add -A
git commit -m "feat(auth): them nut chuyen VI/EN cho trang dang nhap"
git log -1 --format="%h %an <%ae> %s"
```

Tiền tố commit: `feat` (tính năng), `fix` (sửa lỗi), `refactor` (dọn code), `docs` (tài liệu), `chore` (cấu hình).

## 5. Push lên fork

```bash
git push origin trantam
```

## 6. Tạo pull request sang repo gốc

Cách web: mở https://github.com/Datkocao/JobStudent/compare/main...miniblockexe:trantam?expand=1 (hoặc vào fork → nhánh `trantam` → **Compare & pull request**), kiểm tra base `main` ← compare `miniblockexe:trantam` → **Create pull request**.

Cách CLI (sau khi `gh auth login` bằng tài khoản muốn đứng tên):

```bash
gh pr create --repo Datkocao/JobStudent --base main --head miniblockexe:trantam \
  --title "docs: them CHANGELOG cho ca nhom" --body "Mo ta ngan gon"
gh pr list --repo Datkocao/JobStudent --head miniblockexe:trantam
gh pr view 5 --web
```

## 7. Sau khi PR được merge

```bash
git fetch upstream --prune
git switch main && git merge --ff-only upstream/main
git switch trantam && git merge upstream/main
git push origin trantam
```

Xoá nhánh phụ (local + remote):

```bash
git branch -d <ten-nhanh>
git push origin --delete <ten-nhanh>
```

## 8. Xem nhanh mình đang ở đâu

```bash
git status --short --branch
git fetch upstream --prune; git log --oneline HEAD..upstream/main   # commit mới mà mình chưa có
git log --oneline -5
```

## 9. Lỗi thường gặp

| Lỗi | Cách xử lý |
|---|---|
| `fatal: not a git repository` | Chạy lệnh trong `C:\Studeing\JobStudent` |
| Push bị `rejected (non-fast-forward)` | `git pull --rebase origin trantam` rồi `git push origin trantam` |
| Sửa commit vừa tạo (chưa push) | `git commit --amend --no-edit` |
| Sửa commit đã push | `git push --force-with-lease origin trantam` (chỉ nhánh của mình) |
| Muốn bỏ thay đổi của 1 file | `git checkout -- <file>` |
| Có file sửa dở, cần pull | `git stash` → pull/merge → `git stash pop` |
| Commit sai tên/email | `git commit --amend --no-edit --reset-author` (sau khi đã `git config` đúng) |