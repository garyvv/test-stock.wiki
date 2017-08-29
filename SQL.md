### sql 更改记录

- 添加用户表
```
CREATE TABLE `st_users` (
  `uid` int(11) NOT NULL AUTO_INCREMENT,
  `openid` varchar(55) NOT NULL,
  `nickname` varchar(55) NOT NULL,
  `headimgurl` varchar(200) NOT NULL,
  `sex` tinyint(1) NOT NULL,
  `language` varchar(20) NOT NULL,
  `country` varchar(100) NOT NULL,
  `province` varchar(100) NOT NULL,
  `city` varchar(100) NOT NULL,
  `created_at` datetime NOT NULL,
  `updated_at` timestamp NULL DEFAULT NULL ON UPDATE current_timestamp(),
  PRIMARY KEY (`uid`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;
```