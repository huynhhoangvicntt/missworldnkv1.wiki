### 01/10/2024 Xóa bảng cấu hình cũ và thêm cấu hình số mục hiển thị trên mỗi trang
```
DROP TABLE IF EXISTS `nv4_vi_missworld_config`;
```
```
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'per_page', '20');
```
### 21/09/2024 Tạo bảng cấu hình cho module
Tạo bảng cấu hình
```
CREATE TABLE IF NOT EXISTS `nv4_vi_missworld_config` (
    `config_name` varchar(30) NOT NULL,
    `config_value` varchar(255) NOT NULL,
    UNIQUE KEY `config_name` (`config_name`)
) ENGINE=MyISAM;
```
Thêm giá trị mặc định
```
INSERT INTO `nv4_vi_missworld_config` (`config_name`, `config_value`) VALUES ('per_page', '20');
```
### 19/09/2024 Thêm trường is_thumb vào bảng nv4_vi_missworld_rows
```
ALTER TABLE `nv4_vi_missworld_rows` ADD `is_thumb` tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT '0 là không có ảnh, 1 ảnh asset, 2 ảnh upload 3 ảnh remote';
```
### 18/09/2024 Thêm trường comment_hits và cấu hình bình luận
Thêm trường comment_hits vào bảng nv4_vi_missworld_rows:

```
ALTER TABLE `nv4_vi_missworld_rows` ADD `comment_hits` int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số bình luận';
```
Thêm cấu hình bình luận cho module Missworld:
```
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'auto_postcomm', '1');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'allowed_comm', '-1');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'view_comm', '6');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'setcomm', '4');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'activecomm', '1');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'emailcomm', '0');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'adminscomm', '');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'sortcomm', '0');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'captcha_area_comm', '1');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'perpagecomm', '5');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'timeoutcomm', '360');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'allowattachcomm', '0');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'missworld', 'alloweditorcomm', '0');
```