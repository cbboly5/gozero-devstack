# MySQL 初始化脚本

把 `.sql` 文件放到这个目录，MySQL 容器**首次启动**时会按文件名顺序自动执行。

后续重启容器不会重复执行（因为数据卷已存在）。如需重新初始化，执行：

```bash
docker compose down -v   # 注意：会清空所有数据卷
docker compose up -d mysql
```

示例文件可命名为 `01_schema.sql`，例如：

```sql
CREATE DATABASE IF NOT EXISTS gozero;
USE gozero;

CREATE TABLE IF NOT EXISTS `user` (
  `id` bigint unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL DEFAULT '',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```
