---
layout: post
title:  慢 SQL 监控
date:   2026-11-26 17:02:48
categories:数据库
tags: 满查询
---

* content
{:toc}



引言：在开发和维护数据库驱动的应用程序时，监控慢 SQL 查询是确保系统性能和稳定性的关键一环。慢 SQL 查询可能会导致系统性能下降、资源浪费和用户体验差等问题。因此，及时监控和优化慢 SQL 查询对于保障系统的正常运行和用户满意度至关重要。

## 题目

如何监控慢 SQL？

## 推荐解析

![](https://mmbiz.qpic.cn/mmbiz_png/0ibmOSM765Aib5592EVQhXVeZuvA2GtHy0zV8UfpOTRmvmqWZN0Wfxvv8nHUffXObaGeeEBFvlqVoWfMTGvY5voA/640?wx_fmt=png&from=appmsg)

### 数据库系统自带的性能监控工具

许多数据库系统都提供了自带的性能监控工具，如 MySQL 的 Performance Schema、PostgreSQL 的 pg_stat_statements 等。这些工具可以跟踪 SQL 查询的执行时间、访问频率、IO 操作等关键指标，并生成性能报告和统计信息，帮助开发人员识别慢 SQL 查询。

#### Performance Schema 的功能特性

1）**性能监控：** Performance Schema 可以监控 MySQL 数据库的各种性能指标，包括 SQL 查询的执行时间、锁等待、IO 操作、线程状态、连接状态等。

2）**统计信息：** Performance Schema 收集并统计数据库的性能数据，生成各种性能报告和统计信息，帮助开发人员了解数据库的性能状况。

3）**性能分析：** Performance Schema 提供了丰富的性能数据和分析工具，可以帮助开发人员识别和分析慢查询、性能瓶颈和资源消耗等问题。

4）**动态配置：** Performance Schema 允许开发人员动态配置监控项和采样频率，以满足不同场景下的性能监控需求。

#### Performance Schema 的使用

要启用 Performance Schema，需要确保 MySQL 的版本在5.5及以上，并且在编译 MySQL 时启用 Performance Schema 功能。启用 Performance Schema 后，可以通过 MySQL 的命令行客户端或者其他 MySQL 管理工具来查看和分析数据库的性能数据。

以下是一些常用的 Performance Schema 命令和操作：

1）查看 Performance Schema 的配置信息：`SHOW VARIABLES LIKE 'performance_schema%'`

2）查看 Performance Schema 的监控项：`SELECT * FROM performance_schema.setup_instruments;`

3）查看 Performance Schema 收集的性能数据：`SELECT * FROM performance_schema.events_statements_summary_by_digest;`

### 慢查询日志

在 my.cnf 或 my.ini 中添加如下配置

```
[mysqld]
slow_query_log = 1
slow_query_log_file = /path/to/slow-query.log
long_query_time = 1
```

分析慢查询日志可以用 MySQL 提供的工具

```
mysqldumpslow /path/to/slow-query.log
```

一旦识别出执行时间较长的 SQL 查询，可以考虑优化这些查询以提高数据库的性能。

方式如下

- 添加合适的索引以加速查询。
- 优化 SQL 查询语句，减少不必要的查询和计算。
- 调整数据库配置参数以优化性能。

### 慢查询日志脚本监控

```
import re
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

# MySQL慢查询日志文件路径
slow_log_path = "/var/log/mysql/mysql-slow.log"

# 邮件配置
smtp_server = 'smtp.example.com'
smtp_port = 587
smtp_user = 'your_username'
smtp_password = 'your_password'
sender_email = 'your_email@example.com'
receiver_email = 'recipient@example.com'

# 设置慢查询阈值（单位：秒）
slow_query_threshold = 5

def send_email(subject, body):
    msg = MIMEMultipart()
    msg['From'] = sender_email
    msg['To'] = receiver_email
    msg['Subject'] = subject
    msg.attach(MIMEText(body, 'plain'))

    with smtplib.SMTP(smtp_server, smtp_port) as server:
        server.starttls()
        server.login(smtp_user, smtp_password)
        server.sendmail(sender_email, receiver_email, msg.as_string())

def monitor_slow_queries():
    with open(slow_log_path, 'r') as log_file:
        for line in log_file:
            if line.startswith('# Time:'):
                query_time = float(line.split(':')[-1].strip())
            elif line.startswith('# Query_time:'):
                query_time = float(re.findall(r'\d+\.\d+', line)[0])
                if query_time > slow_query_threshold:
                    send_email('Slow Query Alert', f'A slow query with execution time {query_time} seconds was detected.')
                    # 可以在这里添加更多处理逻辑，如记录日志、执行优化操作等

if __name__ == "__main__":
    monitor_slow_queries()
```

## 其他补充

鱼聪明 AI 的回答：

> 鱼聪明 AI 地址：https://www.yucongming.com/

![](https://mmbiz.qpic.cn/mmbiz_png/0ibmOSM765Aib5592EVQhXVeZuvA2GtHy0hT7mvib8apE98UA6ibZibrc7X2ictK2keD6ibXTQaHoh1aSiakxrmmX9Z6IQ/640?wx_fmt=png&from=appmsg)

### 1. 查询语句准备

首先，准备要分析的查询语句。这可以是任何 SELECT 查询，通常是在开发或优化阶段遇到的性能瓶颈较大的查询。

### 2. 使用 EXPLAIN

使用 EXPLAIN 关键字来执行查询语句，如下所示：

```
EXPLAIN SELECT * FROM table_name WHERE condition;
```

### 3. 分析执行计划

执行 EXPLAIN 后，MySQL 将返回一组关于查询执行计划的信息。这些信息通常包括以下内容：

- **id：** 查询标识符，用于标识查询的顺序。
- **select_type：** 查询的类型，如 SIMPLE、PRIMARY、SUBQUERY 等。
- **table：** 查询涉及的表。
- type：

  访问类型，表示 MySQL 在表中找到所需行的方式。常见的类型有：

- **ALL：** 全表扫描，需要检查表中的每一行。
- **index：** 使用索引扫描，但是需要读取索引的全部内容。
- **range：** 使用索引来确定范围，只检索给定范围内的行。
- **ref：** 使用非唯一索引来查找匹配某个值的行。
- **const：** 使用常量值来访问表中的一行。

- **possible_keys：** 可能使用的索引。
- **key：** 实际使用的索引。
- **key_len：** 使用的索引的长度。
- **ref：** 表示索引的哪一列与查询的哪一列进行了比较。
- **rows：** 估计需要检查的行数。
- **Extra：** 额外信息，如使用了临时表、使用了文件排序等。

### 4. 根据结果进行优化

根据 EXPLAIN 的结果，你可以分析查询的执行计划，发现可能存在的性能瓶颈，并进行相应的优化。一些常见的优化方法包括：

- 确保查询涉及的列上有合适的索引。
- 尽量避免全表扫描，优先选择索引扫描或范围扫描。
- 使用覆盖索引来减少访问表的次数。
- 减少查询结果集的大小，只返回必要的列。
- 避免在 WHERE 子句中使用函数，以免影响索引的使用。
- 根据查询的实际情况调整表结构和索引设计。

通过不断地使用 EXPLAIN 分析查询语句的执行计划，并根据结果进行优化，可以提高查询性能，减少数据库负载，提升系统的整体性能。

## 欢迎交流

在阅读完本文后，你应该对慢 SQL 监控有一定的理解，一般数据库都会自带性能监控工具，也可以使用一些大厂的服务进行可视化的监控，在文末还有三个问题，欢迎小伙伴在评论区留言！

1）如何定义“慢 SQL”？

2）如何捕获慢 SQL？

3）怎么分析排查并解决慢 SQL？

点燃求职热情！每周持续更新，海量面试题和大厂面经等你挑战！赶紧关注面试鸭公众号，轻松备战春招和暑期实习！

往期推荐

[面试官：Spring Bean 的生命周期都不会，你走吧下一位](https://mp.weixin.qq.com/s?__biz=Mzg4MjcxNzc4Nw==&mid=2247488925&idx=1&sn=48aaa19c46db2a911e638ab69f26f578&chksm=cf5330a9f824b9bf91b8cc642518f99e34d17cca1bf0526f0e265f2832dabad273438ac58168&scene=21#wechat_redirect)

[Cookie、Session、Token 之间有什么区别？](https://mp.weixin.qq.com/s?__biz=Mzg4MjcxNzc4Nw==&mid=2247488861&idx=1&sn=1516bf02a4010cfcf76aba88ae49a085&chksm=cf533069f824b97f25e7e7d598f904c852cbe205ad6f39db1aefdf3822000c31741eb89ac51a&scene=21#wechat_redirect)

[如何用 Redis 统计海量 UV？](https://mp.weixin.qq.com/s?__biz=Mzg4MjcxNzc4Nw==&mid=2247488847&idx=1&sn=46e4e07091d88dae65d1e08a06df7151&chksm=cf53307bf824b96d92dc7699f8a412ffbd5d057a5639cec5d9e0c0164eb842e08fa9ef7f0d8d&scene=21#wechat_redirect)

[面试官说要压测我的网站，我被压力了！](https://mp.weixin.qq.com/s?__biz=Mzg4MjcxNzc4Nw==&mid=2247488823&idx=1&sn=9e1289a5ef7e548e981636da89417a9a&chksm=cf533003f824b9158cb8088df45305104e5ebab7e29fd986dfd001aa3fbb2677430bfd5fc418&scene=21#wechat_redirect)

[面试官：分段和分页机制都不懂，你先回去等通知吧！](https://mp.weixin.qq.com/s?__biz=Mzg4MjcxNzc4Nw==&mid=2247488748&idx=1&sn=a52a6fde02729343bdbffd34056a386d&chksm=cf5331d8f824b8ceec76c374c710d852f7fc7aef0b83adc9c4a7c7e12f833963012853ada5cf&scene=21#wechat_redirect)

[面试官听到我对 explain 使用的回答竖起了大拇指](https://mp.weixin.qq.com/s?__biz=Mzg4MjcxNzc4Nw==&mid=2247488685&idx=1&sn=c132c316ac7bd68f27dfc24f1e25185d&chksm=cf533199f824b88fe9aad296ca4e5baefbbde95561194a0d9a48c4ef713422190bf76ceb4794&scene=21#wechat_redirect)

---

> 原文链接：http://mp.weixin.qq.com/s?__biz=Mzg4MjcxNzc4Nw==&mid=2247488969&idx=1&sn=307cd5569e65d7daa5a92e647c8bc03d&chksm=cf5330fdf824b9eb90060475b402b0f6c5985d93f29bbd4dc51c73ac9cc4e7dfd757524d6938&mpshare=1&scene=24&srcid=06019vo0BYX1gbI1xvbQwK6d&sharer_shareinfo=a278168f13c0d875faa5f958487dab85&sharer_shareinfo_first=a278168f13c0d875faa5f958487dab85#rd
> 收藏时间：2024-06-01 08:06:36 | 来源（wxid）：wxid_y9ar5ahmtw1c22 | 收藏项 ID：508

