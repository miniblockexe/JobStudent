# Git commands — JobStudent


## Cấu hình (chạy 1 lần)

```bash
git config user.name "trantam"
git config user.email "trantamttkmini@gmail.com"
git config --list --show-origin          # xem đang cấu hình gì
```

## Hằng ngày

```bash
# 1. Trước khi làm — kéo mã mới nhất từ repo gốc
git switch trantam
git fetch upstream --prune
git merge upstream/main

# 2. Xem mình có gì
git status --short --branch
git diff                                  # thay đổi chưa stage
git diff --staged                         # thay đổi đã stage

# 3. Lưu lại
git add -A
git commit -m "feat(auth): mo ta ngan"

# 4. Đưa lên fork
git push origin trantam

# 5. Kiểm tra nhanh
git log --oneline -5
git log -1 --format="%h %an <%ae> %s"
```

## Tạo / theo dõi pull request

```bash
# Web: https://github.com/Datkocao/JobStudent/compare/main...miniblockexe:trantam?expand=1
gh auth status                            # đang đăng nhập acc nào
gh auth login                             # đổi acc (chọn GitHub.com → HTTPS → browser)
gh pr create --repo Datkocao/JobStudent --base main --head miniblockexe:trantam \
  --title "docs: them CHANGELOG" --body "Mo ta ngan"
gh pr list --repo Datkocao/JobStudent --head miniblockexe:trantam
gh pr view --web
```

## Sau khi PR được merge

```bash
git fetch upstream --prune
git switch main
git merge --ff-only upstream/main
git switch trantam
git merge upstream/main
git push origin trantam
```

## Nhánh

```bash
git branch -vv                            # nhánh local + upstream
git branch -r                             # nhánh remote
git switch -c <nhanh-moi>                 # tạo nhánh mới
git branch -d <nhanh>                     # xoá nhánh local đã merge
git branch -D <nhanh>                     # xoá nhánh local chưa merge
git push origin --delete <nhanh>          # xoá nhánh remote
```

## Kéo về / cập nhật

```bash
git fetch origin --prune                  # chỉ tải về, chưa gộp
git fetch upstream --prune
git pull --ff-only origin trantam         # kéo nhánh của mình
git merge upstream/main                   # gộp main mới nhất vào nhánh hiện tại
git log --oneline HEAD..upstream/main     # commit mới mà mình chưa có
git log --oneline upstream/main..HEAD     # commit của mình mà main chưa có
```

## Sửa sai / hoàn tác

```bash
git checkout -- <file>                    # bỏ sửa đổi 1 file (chưa stage)
git restore --staged <file>               # bỏ stage, giữ nội dung
git restore <file>                        # bỏ sửa đổi (Angular mới)
git reset --soft HEAD~1                   # bỏ commit gần nhất, giữ code đã stage
git revert <hash>                         # tạo commit đảo ngược commit đã push
git commit --amend --no-edit              # sửa message commit vừa tạo (chưa push)
git commit --amend --no-edit --reset-author   # sửa cả tên/email tác giả
git push --force-with-lease origin trantam    # push lại sau amend (chỉ nhánh của mình)
git stash / git stash pop                 # cất tạm thay đổi → làm việc khác → lấy lại
```

## Conflict khi merge

```bash
git status                                # file UU = đang conflict
# sửa file, giữ phần đúng
git add <file>
git commit                                # hoàn tất merge
git merge --abort                         # huỷ merge, quay lại như trước
```

## Xem lịch sử / tìm lỗi

```bash
git log --oneline --graph -15
git log --oneline -- <file>               # lịch sử 1 file
git show <hash>                           # nội dung 1 commit
git blame <file>                          # ai sửa dòng nào
git branch --contains <hash>              # commit này nằm ở nhánh nào
```

## Lưu ý

- Luôn `git fetch upstream --prune` trước khi sửa để tránh conflict to.
- Chỉ `--force-with-lease` trên nhánh của mình (`trantam`), không dùng trên `main`.
- Không commit `node_modules/`, `dist/`, `.angular/` (đã có trong `.gitignore`).
- Thêm dòng vào `CHANGELOG.md` trước khi tạo PR — quy trình đầy đủ ở [git-workflow.md](./git-workflow.md).