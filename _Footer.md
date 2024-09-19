## 20/09/2024 Thêm trường comment_hits và cấu hình bình luận
Thêm trường comment_hits vào bảng nv4_vi_missworld_rows:

```markdown
ALTER TABLE `nv4_vi_missworld_rows` ADD `comment_hits` int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số bình luận';
