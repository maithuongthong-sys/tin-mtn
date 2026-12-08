# Tin MTN

Skill Codex cho quy trình thiết kế và hậu kỳ video YouTube của Tin MTN. Dùng để lên hướng hình cho MV, lofi và nhạc thiền, dựng trong CapCut, thiết kế thumbnail, viết tiêu đề và mô tả.

## Cài vào Codex

Tải hoặc clone repo vào một thư mục tên `tin-mtn`. Đặt thư mục đó vào `~/.codex/skills/` (hoặc `$CODEX_HOME/skills/` nếu đã đổi vị trí lưu skill). Đường dẫn sau khi cài sẽ là `~/.codex/skills/tin-mtn/SKILL.md`.

Nếu đã tải repo về và Terminal đang mở ở thư mục chứa `tin-mtn`, chạy:

```sh
skill_root="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skill_root"
if [ ! -e "$skill_root/tin-mtn" ]; then
  cp -R tin-mtn "$skill_root/tin-mtn"
else
  printf '%s\n' "Skill tin-mtn đã tồn tại. Kiểm tra bản cũ trước khi cập nhật."
fi
```

Nếu skill chưa hiện trong Codex, mở lại ứng dụng. CapCut, Canva và MoneyPrinterTurbo là công cụ tùy theo tác vụ và cần được kết nối hoặc cài riêng khi sử dụng.

## Ví dụ

> $tin-mtn dựng lại MV này trong CapCut, giữ nguyên âm thanh, làm thumbnail và viết tiêu đề, mô tả bằng tiếng Việt.

> $tin-mtn làm hai ảnh bìa để phân biệt bản hoài niệm và bản hùng ca của cùng một bài.

## Nội dung repo

- [SKILL.md](SKILL.md) chứa quy trình dựng, rà bản xuất và bàn giao.
- [references/production.md](references/production.md) chứa mẫu nhịp dựng và thiết kế thumbnail theo thể loại.
