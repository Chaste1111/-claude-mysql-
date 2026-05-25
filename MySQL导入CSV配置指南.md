# MySQL LOAD DATA LOCAL INFILE 配置步骤

## 问题

MySQL 8.0 默认禁止 `LOAD DATA LOCAL INFILE`，需要同时在服务端和客户端开启。

报错：`ERROR 3948 (42000): Loading local data is disabled`

## 架构

```
客户端（mysql CLI）         服务端（mysqld）
┌─────────────────┐       ┌─────────────────┐
│ ~/.my.cnf        │       │ mysqld.cnf       │
│ [mysql]          │       │ [mysqld]         │
│ local-infile=1 ──┼──请求──▶ local-infile=1   │
└─────────────────┘       └─────────────────┘
   两端都必须开启，缺一不可
```

## 步骤一：服务端配置

编辑 `/etc/mysql/mysql.conf.d/mysqld.cnf`，在 `[mysqld]` 段下添加：

```ini
[mysqld]
local-infile=1
```

重启服务：

```bash
sudo systemctl restart mysql
```

## 步骤二：客户端配置

创建 `~/.my.cnf`：

```ini
[mysql]
local-infile=1
```

此后连接 MySQL 无需再加 `--local-infile=1` 参数。

### 替代方式（不用配置文件）

每次连接手动加参数：

```bash
mysql --local-infile=1 -u root -p
```

## 步骤三：导入 CSV

```sql
LOAD DATA LOCAL INFILE '/path/to/file.csv'
INTO TABLE 表名
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```

| 参数 | 说明 |
|------|------|
| `LOCAL` | 由客户端读取文件传给服务端 |
| `CHARACTER SET utf8mb4` | 支持中文 |
| `FIELDS TERMINATED BY ','` | 字段分隔符 |
| `LINES TERMINATED BY '\n'` | 行分隔符 |
| `IGNORE 1 ROWS` | 跳过 CSV 表头 |

## 配置文件优先级

```
~/.my.cnf          ← 用户级（最高优先级）
  > /etc/mysql/mysql.conf.d/mysql.cnf
  > /etc/mysql/my.cnf
```

## CSV 注意事项

- 编码用 UTF-8（不带 BOM），否则第一个字段名异常
- 换行符与 `LINES TERMINATED BY` 一致（`\n` 或 `\r\n`）
