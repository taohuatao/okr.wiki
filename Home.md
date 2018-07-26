Welcome to the okr wiki!
okr 链接: https://pan.baidu.com/s/1oehkWalWcqfAcGkoq4pLEA 密码: y35f

dsm 链接: https://pan.baidu.com/s/12E3_IgVEHJBNnpIuGTvwvA 密码: 5m6k

icp_new 链接: https://pan.baidu.com/s/1xwxbBXPSR_iXLJuus1m4_A 密码: w933

dsm 完整版链接: https://pan.baidu.com/s/1oge7P8n8yPjSORDPoJ4eKA 密码: 8e7w

CREATE TABLE `task_assign` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `code` varchar(255) DEFAULT NULL COMMENT '任务编号',
  `title` varchar(255) DEFAULT NULL COMMENT '任务名称',
  `department_id` int(11) DEFAULT NULL COMMENT '部门或小组ID',
  `start_time` datetime DEFAULT NULL COMMENT '任务开始时间',
  `plan_time` datetime DEFAULT NULL COMMENT '预计完成时间',
  `finish_time` datetime DEFAULT NULL COMMENT '实际完成时间',
  `total` int(11) DEFAULT NULL COMMENT '总任务数量',
  `done` int(11) DEFAULT NULL COMMENT '已完成任务数量',
  `percent` varchar(50) DEFAULT NULL COMMENT '进度百分比',
  `status` int(2) DEFAULT '0' COMMENT '任务状态 0：未完成  1：已完成 2：预警状态 3：报警状态',
  `task_desc` varchar(255) DEFAULT NULL COMMENT '任务说明',
  `remarks` varchar(255) DEFAULT NULL COMMENT '备注',
  `create_by` varchar(64) NOT NULL,
  `create_date` datetime NOT NULL,
  `update_by` varchar(64) NOT NULL,
  `update_date` datetime NOT NULL,
  `del_flag` char(1) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='任务分配表';

CREATE TABLE `task_assgin_light` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `assign_id` int(11) DEFAULT NULL COMMENT '任务分配表ID',
  `department_id` int(11) DEFAULT NULL COMMENT '部门或小组ID',
  `user_ids` varchar(100) DEFAULT NULL COMMENT '用户ID，多个用逗号隔开',
  `content` varchar(500) DEFAULT NULL COMMENT '任务内容',
  `start_time` datetime DEFAULT NULL COMMENT '任务开始时间',
  `plan_time` datetime DEFAULT NULL COMMENT '计划完成时间',
  `finish_time` datetime DEFAULT NULL COMMENT '实际完成时间',
  `percent` varchar(50) DEFAULT NULL COMMENT '进度百分比',
  `status` int(2) DEFAULT '0' COMMENT '状态 0：未完成 1：已完成 2：预警状态 3：报警状态',
  `task_desc` varchar(255) DEFAULT NULL COMMENT '任务说明',
  `remarks` varchar(255) DEFAULT NULL COMMENT '备注',
  `create_by` varchar(64) NOT NULL,
  `create_date` datetime NOT NULL,
  `update_by` varchar(64) NOT NULL,
  `update_date` datetime NOT NULL,
  `del_flag` char(1) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='任务清单表';

