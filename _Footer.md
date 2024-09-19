# Ghi chú phát triển Module Missworld

Huỳnh Hoàng Vi edited this page 1 day ago · 3 revisions

## Phát triển 1.0.00

Ghi chú: Đây là code được phát triển cho module Missworld, cập nhật code ở module này sẽ phải sửa lại cơ sở dữ liệu. Cập nhật theo hướng dẫn dưới đây với trình tự từ dưới lên trên!

### 20/09/2024 Thêm trường comment_hits và cấu hình bình luận

Thêm trường `comment_hits` vào bảng `nv4_vi_missworld_rows`:

```sql
ALTER TABLE `nv4_vi_missworld_rows` ADD `comment_hits` int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số bình luận';