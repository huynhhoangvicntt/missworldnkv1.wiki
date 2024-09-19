Ghi chú phát triển Module Missworld
Huỳnh Hoàng Vi edited this page 1 day ago · 3 revisions
Phát triển 1.0.00
Ghi chú: Đây là code được phát triển cho module Missworld, cập nhật code ở module này sẽ phải sửa lại cơ sở dữ liệu. Cập nhật theo hướng dẫn dưới đây với trình tự từ dưới lên trên!
20/09/2024 Thêm trường comment_hits và cấu hình bình luận
Thêm trường comment_hits vào bảng nv4_vi_missworld_rows:
ALTER TABLE `nv4_vi_missworld_rows` ADD `comment_hits` int(11) unsigned NOT NULL DEFAULT '0' COMMENT 'Số bình luận';
Thêm cấu hình bình luận cho module Missworld:
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('sys', 'missworld', 'activecomm', '1');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('sys', 'missworld', 'allowed_comm', '4');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('sys', 'missworld', 'view_comm', '6');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('sys', 'missworld', 'setcomm', '4');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('sys', 'missworld', 'sortcomm', '0');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('sys', 'missworld', 'captcha', '1');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('sys', 'missworld', 'perpagecomm', '5');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('sys', 'missworld', 'timeoutcomm', '360');