```markdown
## 18/09/2024 Thêm trường comment_hits và cấu hình bình luận

```sql
ALTER TABLE `nv4_vi_missworld_rows` ADD `comment_hits` int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số bình luận';
