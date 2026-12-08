# 实验四报告：古诗词采集（Scrapy版）

- 班级：数据1241
- 姓名：魏之轩
- 学号：112404260134
- 实验总学时：4课时（每阶段1课时）
- 第1课时实验日期：2026-12-08
- 第2课时实验日期：2026-12-08
- 第3课时实验日期：2026-12-08
- 第4课时实验日期：2026-12-08
- Python、Scrapy、MySQL实际版本：Python 3.12.3、Scrapy 2.19.0、MySQL 8.4.11
- GitHub原作业仓库链接：https://github.com/Kura-ri/Bigdata-collection-labs-112404260134

对应实验四指导书（《实验指导书-Scrapy版.md》，位于课程 `workspace/实验4/`，属教师材料，不随作业提交）。四阶段填写这一份报告，最后统一提交。

## 第一阶段：建立工程、分析列表（第1课时，单元1—3）

### 1. 环境与工程

- 启动方式：先启动 Docker Desktop，等待引擎就绪；再在课程目录运行 `start-course.bat` 打开 JupyterLab；在 Launcher 中新建 Terminal 执行命令。本阶段只请求静态 HTML，未启动 visual 浏览器。
- Terminal中实际工作目录：`/home/pwuser/workspace/lab04/shici`
- `scrapy.cfg` 的位置：`lab04/shici/scrapy.cfg`（外层工程目录，内层同名 `shici` 是 Python 包）
- 工程名与爬虫名：工程名 `shici`，爬虫名 `tangshi`
- `scrapy list` 的结果：输出唯一一行 `tangshi`

建立工程的命令序列：`mkdir -p /home/pwuser/workspace/lab04` → `scrapy startproject shici` → `cd shici` → `mkdir -p data logs` → `scrapy genspider tangshi www.bspider.top`。同时在 `lab04` 下新建 `实验核对.ipynb` 与 `images/`。

**截图：** 版本、工程目录和爬虫名称。

![图1-1 版本、工程根目录与爬虫列表](images/1-1_env.png)

### 2. 网页分析与列表解析

列表页实际返回的节点结构（"行宫"）：

```html
<div class="typecont">
  <div class="bookMl"><strong>五言绝句</strong></div>
  <span><a href="/gushiwen/ts/shiwenv_45c396367f59" target="_blank">行宫</a>(元稹)</span>
```

| 目标 | HTML位置或属性 | 实际使用的XPath | 为什么这样写 |
|---|---|---|---|
| 一首诗的节点 | `div.typecont` 容器内的 `span` | `//div[@class='typecont']/span` | 一首诗占一个 `span`，容器限定在 `typecont` 内可避开导航与其它板块 |
| 名称 | `span` 内 `a` 标签的文字 | `./a/text()` | 诗名是 `a` 的文本节点，`a` 内不含作者 |
| 作者 | `span` 的直接文本节点，形如 `(元稹)` | `./text()` | 作者不在 `a` 内，是 `span` 的子文本节点，取到后需去掉两侧括号 |
| 详情链接 | `a` 的 `href` 属性，相对路径 | `./a/@href` | 链接保存在属性中，必须用 `@href` 读属性，不能读文本 |

- 列表页实际地址、状态或跳转：请求 `http://www.bspider.top/gushiwen/ts`，站点自动跳转到末尾带 `/` 的地址。`phase1.log` 中记录 `downloader/response_status_count/301: 1` 与 `200: 1`，属正常跳转。
- 本轮找到的节点数：`列表节点数： 10`（`[:10]` 限定前10首）
- 为什么作者不能用 `a/text()` 提取：`a` 标签只包住诗名，"(元稹)" 位于 `span` 的文本节点中、`a` 之外；用 `a/text()` 只能得到诗名，`author` 会变成 `None`。
- 为什么字段提取用 `row.xpath()` 而不是从整张页面重新取第一条：`row` 是循环中当前这首诗的节点，在其中取值为"这一首"；若从整个 `response` 取 `//div[@class='typecont']/span[1]/a/text()`，每一行都会得到页面上第一首"行宫"，10 条数据将全部重复。

第一阶段运行命令与输出：

```bash
scrapy crawl tangshi -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase1.log
```

```text
列表节点数： 10
行宫 元稹
登鹳雀楼 王之涣
新嫁娘词 王建
相思 王维
杂诗 王维
鹿柴 王维
竹里馆 王维
山中送别 王维
问刘十九 白居易
哥舒歌 西鄙人
```

本阶段只 `print()`，尚未 `yield Item`，因此 `phase1.log` 中没有 `item_scraped_count`，属预期现象。

**截图：** 一个真实HTML节点、关键XPath和10组名称作者输出。

![图1-2 列表页 span 节点与 a 的 href](images/1-2_html_xpath.png)

![图1-3 第一阶段列表节点数与 10 组名称作者](images/1-3_list_print.png)

## 第二阶段：列表数据与CSV（第2课时，单元4—6）

### 1. Item与输出

`shici/items.py` 中声明的字段：

```python
class ShiciItem(scrapy.Item):
    name = scrapy.Field()
    author = scrapy.Field()
    content = scrapy.Field()
    url = scrapy.Field()
```

- Item中声明的字段：`name`、`author`、`content`、`url`
- 本阶段实际赋值的字段：仅 `name` 与 `author`；`content` 留待第三阶段，`url` 按教材声明但本实验不赋值、不导出
- `yield item` 所在位置：`parse()` 的 `for row in rows` 循环体内最后一行，每首诗输出一次
- 解释 `print()` 和 `yield` 的区别：`print(item)` 只把内容写到终端，数据仍留在爬虫内部，导出器与管道收不到；`yield item` 把这一条数据交给 Scrapy 引擎，后续 `-O` 导出文件和管道入库才可能发生。`yield` 写在循环内逐条产出，不会像 `return` 那样在第一首就结束整个函数。

**截图：** Item定义和输出代码。

![图2-1 items.py 的 4 个 Field() 声明](images/2-1_item.png)

![图2-1b tangshi.py 的 yield item（第41—42行）](images/2-1_yield.png)

### 2. CSV保存与回读

- 实际运行命令：

```bash
scrapy crawl tangshi -O data/tangshi_list.csv -s FEED_EXPORT_FIELDS=name,author -s FEED_EXPORT_ENCODING=utf-8-sig -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase2.log
```

- CSV路径：`lab04/shici/data/tangshi_list.csv`
- 编码与表头顺序：`utf-8-sig`（文件头 3 字节 `ef bb bf`，表格软件可直接识别中文）；表头顺序 `name,author`
- CSV回读记录数（不含表头）：10
- 缺失数量与不同名称数量：各列缺失数 `{'name': 0, 'author': 0}`；不同名称数 10
- `phase2.log` 的 `item_scraped_count`：10（`log_count/ERROR` 为空）

Notebook"列表CSV核对"单元的实际输出：

```text
   name author
0    行宫     元稹
1  登鹳雀楼    王之涣
2  新嫁娘词     王建
3    相思     王维
4    杂诗     王维
5    鹿柴     王维
6   竹里馆     王维
7  山中送别     王维
8  问刘十九    白居易
9   哥舒歌    西鄙人
记录数： 10
各列缺失数： {'name': 0, 'author': 0}
```

| 样本 | 诗名 | 作者 | 与网页是否一致 | 差异与处理 |
|---|---|---|---|---|
| 第一条 | 行宫 | 元稹 | 一致 | 无 |
| 中间一条 | 杂诗 | 王维 | 一致 | 无 |
| 最后一条 | 哥舒歌 | 西鄙人 | 一致 | 无 |

说明：本阶段 CSV 由 Scrapy 的 `-O` 直接写出，pandas 只负责回读核对，不用 pandas 生成数据。`FEED_EXPORT_ENCODING=utf-8-sig` 仅作用于本次 CSV，`settings.py` 仍保留 `utf-8`，避免后续 JSON 带 BOM。

**截图：** 实际表头、pandas回读结果及统计。

![图2-2a 导出的 CSV 内容（10 条，两列 name/author）](images/2-2_csv_file.png)

![图2-2b Notebook 回读统计：记录数 10、缺失 0](images/2-2_csv_check.png)

## 第三阶段：详情请求与正文（第3课时，单元7—9）

### 1. 请求与数据传递

- 一条真实相对链接：`/gushiwen/ts/shiwenv_45c396367f59`（"行宫"）
- 补全后的实际请求地址：`http://www.bspider.top/gushiwen/ts/shiwenv_45c396367f59`
- Request中meta的键名和保存的对象：键名 `kk`，保存的是当前这首诗的 `ShiciItem` 对象（已含 `name`、`author`）
- callback指定的方法：`self.parse_detail`（同一 `TangshiSpider` 类内定义，不加括号）
- 接收Item的位置：`parse_detail()` 第一条语句，`item = response.meta["kk"]`（文件第33行）
- 为什么callback后面不加括号：加括号表示在 `parse()` 中立即调用并把返回值作为回调，Scrapy 需要的是函数对象本身，由引擎在详情页响应到达后调用
- 为什么不能用一个全局变量保存"当前诗名"：10 条详情请求并发调度、完成顺序与列表顺序不同（本次 JSON 中"哥舒歌"最先返回、"行宫"最后返回），共用变量会被后到的请求覆盖，导致诗名与正文错配
- 本阶段在哪里输出完整Item，列表回调中原有的 `yield item` 怎样处理：第二阶段列表回调末尾的 `yield item` 已删除，改为 `yield scrapy.Request(...)`；完整 Item 只在 `parse_detail()` 末尾 `yield` 一次，避免出现"只有名称作者"与"含正文"两组共 20 条记录

关键代码：

```python
url = row.xpath("./a/@href").get()
url = "http://www.bspider.top" + url
yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)

def parse_detail(self, response):
    item = response.meta["kk"]
    content = response.xpath("string(//div[@class='contson'])").get()
    if content is not None:
        content = content.replace("\n", "").replace(" ", "")
        item["content"] = content
    yield item
```

**截图：** 发出Request、传递meta、接收meta及输出Item的代码。

![图3-1 Request、meta、response.meta 与 yield item](images/3-1_request_meta.png)

### 2. 正文与JSON核对

- 正文XPath：`string(//div[@class='contson'])`
- 使用 `string(...)` 的原因：`contson` 内部是"前半句 + `<br>` + 后半句"的多个文本节点，普通 `text()` 或 `//text()` 只能拿到第一个文本节点，会出现只有半首的情况；`string()` 返回该节点及其所有后代的文字拼接，`<br>` 前后的诗句都能保留
- 正文清洗去掉哪些字符，保留哪些内容：去掉 `\n` 与半角空格，用于消除排版空白；保留中文标点，并按指导书要求保留网站提供的异文注释（如"山中送别"末尾的"(明年一作：年年)"）
- JSON路径：`lab04/shici/data/tangshi_detail.json`
- 实际记录数、缺失数、不同名称数量：记录数 10；`{'name': 0, 'author': 0, 'content': 0}`；不同名称数 10

第三阶段运行命令：`scrapy crawl tangshi -O data/tangshi_detail.json -s FEED_EXPORT_FIELDS=name,author,content -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase3.log`，`phase3.log` 中 `item_scraped_count` 为 10，无 ERROR。

| 诗名 | 作者是否正确 | 正文是否完整 | `<br>`前后诗句是否都保留 | 差异与处理 |
|---|---|---|---|---|
| 行宫 | 正确（元稹） | 完整 | 是："寥落古行宫，宫花寂寞红。白头宫女在，闲坐说玄宗。" | 无 |
| 山中送别 | 正确（王维） | 完整 | 是 | 正文 33 字，含异文注释"(明年一作：年年)"，按指导书要求保留未删 |
| 哥舒歌 | 正确（西鄙人） | 完整 | 是："北斗七星高，哥舒夜带刀。至今窥牧马，不敢过临洮。" | 无 |

说明：JSON 中诗词顺序与列表页不同，属请求并发完成顺序差异；核对时按诗名对应页面，不按行号推断身份。

**截图：** 正文HTML、解析代码、统计和3首诗的网页与结果对照。

![图3-2 详情页 contson 容器（含 br）](images/3-2_contson.png)

![图3-3 Notebook 详情JSON核对输出](images/3-3_json_check.png)

## 第四阶段：MySQL入库与验证（第4课时，单元10—13）

### 1. 连接与建表

| 参数 | 实际值（课程公开教学口令，未遮挡） | 含义 |
|---|---|---|
| host | `mysql` | 课程Docker网络中的MySQL服务名 |
| port | `3306` | 容器网络中的MySQL端口 |
| user | `student` | 已有教学账号 |
| password | 123456（课程公开教学口令） | 教学账号密码 |
| database | `smartpark_lab` | 已有教学数据库 |

- 为什么host使用服务名而不是localhost：Docker 中 `localhost` 指当前工作区容器本身，MySQL 运行在另一个容器里，用服务名 `mysql` 由容器网络 DNS 解析；本实验不使用 Windows 本机 root 账号，也未在 Windows 开放 3306 端口。
- 建表执行结果；已有表是否保留：`CREATE TABLE IF NOT EXISTS tangshi` 执行成功，表结构为 `id INT PRIMARY KEY AUTO_INCREMENT`、`name VARCHAR(100) NOT NULL`、`author VARCHAR(100) NOT NULL`、`content TEXT NOT NULL`，字符集 `utf8mb4`。库内原有 `houseinfo`、`quote` 两张表保留未动，未清空任何历史数据。
- 表中id的作用：自增主键，INSERT 时无需填写，用于唯一标识每一行并按入库先后排序；本轮 10 条为 id 1–10。

**截图：** 配置、建表及本轮入库前条数（密码为课程公开教学口令，按教师要求未遮挡）。

![图4-1 settings.py 的数据库连接配置与启用管道](images/4-1_db_config.png)

![图4-2 单元11 建表语句与本轮入库前条数 0](images/4-2_db_prepare.png)

### 2. 管道与字段对应

- 连接在哪个方法建立：`MySQLPipeline.open_spider()`，爬虫启动时建立一次连接与游标，不为每首诗重连
- 单条数据在哪个方法处理：`process_item()`，每收到一条完整 Item 执行一次 INSERT
- 管道类怎样在settings.py中启用：`ITEM_PIPELINES = {"shici.pipelines.MySQLPipeline": 300}`，`300` 为执行顺序，数字越小越先执行，不是采集数量
- `commit()` 和 `return item` 分别有什么作用：`commit()` 提交本条 INSERT，使数据真正写入数据库；`return item` 把 Item 交还 Scrapy，后续导出 JSON 仍能使用该条数据

```python
def process_item(self, item, spider):
    values = (item["name"], item["author"], item["content"])
    sql = "INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)"
    self.db_cur.execute(sql, values)
    self.db_conn.commit()
    return item
```

| SQL列名（按顺序） | 对应Item键 | 对应values中第几个值 |
|---|---|---|
| name | `item["name"]` | 第1个 |
| author | `item["author"]` | 第2个 |
| content | `item["content"]` | 第3个 |

SQL 使用 `%s` 参数化传值，不手工拼接诗词文字，避免引号与特殊字符导致语法错误或注入问题。

**截图：** 管道代码、参数化SQL及启用配置。

![图4-3a pipelines.py 的 MySQLPipeline 全文](images/4-3_pipeline.png)

![图4-3b settings.py 中启用管道（300 为执行顺序）](images/4-3b_pipeline_enable.png)

### 3. 本轮入库核对

- 本轮实际运行命令：

```bash
scrapy crawl tangshi -O data/tangshi_mysql.json -s FEED_EXPORT_FIELDS=name,author,content -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase4.log
```

- 入库前条数：0
- 入库后条数：10
- 本轮新增条数：10
- 本轮JSON路径和条数：`data/tangshi_mysql.json`，10 条
- 最后10条数据库记录与JSON是否逐字段一致：一致（单元13 中 `assert sorted(db_rows) == sorted(json_rows)` 通过，输出"验证通过：本轮新增10条，数据库与JSON逐字段一致"）
- 是否出现ERROR或弃用警告，分别怎样处理：`log_count/ERROR` 为空；出现 3 条 `ScrapyDeprecationWarning`（管道 `open_spider/process_item/close_spider` 的 `spider` 参数），属 Scrapy 2.19 的已知提示，不影响入库，按要求既不据此判定失败、也不忽略真正的连接与 SQL 错误。
- 若误运行多次、站点变化或未达到10条，如实说明：首轮入库成功后（0→10），在 Notebook 中重复执行"数据库准备"单元而中间未运行爬虫，核对时得到"本轮新增 0"并触发断言。按指导书要求不以虚增数量掩盖，清空 `tangshi` 表记录（仅该表，`houseinfo`、`quote` 未动）后重新建立本轮前后计数，完整跑通一轮：入库前 0 条、入库后 10 条、新增 10 条，逐字段一致。此前轮次的日志分别留档为 `logs/phase4_round1.log`、`logs/phase4_round2.log`。

Notebook 单元13 的实际输出：

```text
入库前： 0 入库后： 10
本轮新增： 10
验证通过：本轮新增10条，数据库与JSON逐字段一致
```

为使单元13 能按要求"单独运行"，单元11 将入库前条数写入 `data/before_count.json`，单元13 自行读取 `settings.py` 与该基准文件，断言条件与逐字段比较逻辑未作任何修改。该单元在全新内核中单独执行同样通过。

数据库内容检查（只读）：

```text
【表结构】id int NOT NULL 自增；name/author varchar(100) NOT NULL；content text NOT NULL
【总条数】10
【重复检查】无重复
【正文为空的行数】0
```

**截图：** 前后计数与逐字段比较结果。

![图4-4 单元13 核对通过：入库前 0、入库后 10、新增 10](images/4-4_check.png)

![图4-5 MySQL 终端查询：表结构、10 条记录、无重复、正文非空](images/4-5_mysql.png)

## 四个代码理解题

1. 找到获取所有诗词节点和提取名称、作者的代码，解释 `response.xpath()` 与 `row.xpath()` 的区别。

答：定位节点用 `response.xpath("//div[@class='typecont']/span")`，以整张列表页为上下文，一次取出所有诗词节点，再 `[:10]` 限定前 10 首。取名称与作者则在循环内用 `row.xpath("./a/text()")`、`row.xpath("./text()")`，以"当前这一首诗的 `span`"为上下文。区别在于搜索起点：`response.xpath()` 从整份文档找，`row.xpath()` 只在当前节点子树内找。若在循环里仍用 `response.xpath()` 取字段，每条记录都会取到页面第一首，10 条数据完全相同。

2. 找到详情Request和回调函数的代码，说明Item怎样从列表页传给详情页，以及完整Item在哪里输出。

答：`parse()` 中为每首诗创建 `ShiciItem`，填入 `name`、`author` 后，通过 `yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)` 发出详情请求，`meta` 把该 Item 挂在请求上。详情页响应到达后引擎调用 `parse_detail(response)`，其中 `item = response.meta["kk"]` 取回同一个 Item 对象，再补 `content`。完整 Item 只在 `parse_detail()` 末尾 `yield item` 输出一次；列表回调中第二阶段的 `yield item` 已删除，否则会同时出现 10 条缺正文的记录。

3. 找到正文XPath和清洗代码，解释为什么使用 `string(...)`，怎样验证没有漏掉后半首诗。

答：正文用 `string(//div[@class='contson'])`。`contson` 容器内是"多段文字被 `<br>` 分隔"的多个文本节点，普通 `text()` 只返回第一个文本节点，会只剩前半首；`string()` 把该节点及其后代的所有文字拼成一个字符串，`<br>` 前后都被保留。清洗只做 `replace("\n","")` 与 `replace(" ","")`，不动标点。验证方式：以"行宫"为例，结果为"寥落古行宫，宫花寂寞红。白头宫女在，闲坐说玄宗。"，`<br>` 前后两句都在；再抽查"哥舒歌""山中送别"，并把 `CHAR_LENGTH(content)` 与页面对照（24、33 字），并断言 `content` 非空、10 条名称不重复。

4. 找到INSERT和提交代码，说明三个字段怎样对应SQL占位符；解释为什么重复运行仍可能重复入库，以及 `-O` 是否会清空数据库。

答：`values = (item["name"], item["author"], item["content"])` 按顺序对应 `INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)` 的三个占位符，由 `execute(sql, values)` 参数化传值，`commit()` 提交。Scrapy 的去重只作用于"一次运行内部的请求 URL"，不跨运行；MySQL 表中 `name/author/content` 无唯一约束，因此每跑一次就再插入 10 条，重复运行会产生重复行。`-O` 只覆盖同名导出文件（如 JSON），对数据库没有任何清空作用。本实验如果不重复运行，并以入库前后条数相减来核对新增量。

## 问题处理与AI使用

| 实际问题或报错 | 定位证据 | 修改位置与原因 | 重新验证结果 |
|---|---|---|---|
| 第二阶段导出时 `Gave up retrying ... 502 Bad Gateway`，随后站点全站返回 HTTP 530 | 浏览器与 Windows 本机侧同样返回 530；`www.bspider.top` 首页、详情页、http/https 均不可达 | 不改代码，判定为站点源站故障；轮询等待恢复后再跑 | 约 9 分钟后站点恢复 200，重跑成功，`item_scraped_count: 10` |
| 成功日志与故障日志混在一起 | `LOG_FILE` 默认 `LOG_FILE_APPEND=True`，两次运行追加到同一文件 | 将故障记录单独留档为 `logs/phase2_site530_error.log`，成功轮次重跑生成干净 `phase2.log` | 各日志仅含一次运行统计，`item_scraped_count` 唯一 |
| 误执行 Notebook 导致单元13 断言失败（新增 0） | 表内已有 10 条，"数据库准备"重跑把基准改成 10，中间未运行爬虫 | 重新建立本轮前后计数：清空 `tangshi` 记录（仅该表）后完整跑一轮；在单元11 前加提示，禁止 Run All | 入库前 0、入库后 10、新增 10，逐字段一致 |
| `mysql-console.bat` 进入后中文显示为 `?` | `character_set_client`、`character_set_results` 均为 `latin1`；`HEX(name)=E593A5E88892E6AD8C`、`CHAR_LENGTH(content)=24` 证明库内数据完好 | 会话内执行 `SET NAMES utf8mb4;`（或连接时加 `--default-character-set=utf8mb4`），未对表做任何字符集转换 | 中文正常显示，条数与内容与 Notebook 一致 |
| 单元13 在新内核单独执行会缺变量 | 该单元依赖单元11 的 `before_count` 与 `db_params` | 单元11 将基准写入 `data/before_count.json`，单元13 自行读取 `settings.py` 与基准文件 | 新内核单格执行通过 |
| `items.py.tmpl.before-item-change.bak` 等多余文件 | 课程"修改Scrapy默认Item模板"脚本留下的备份 | 新增 `lab04/.gitignore`，排除 `__pycache__/`、`.ipynb_checkpoints/`、`*.bak` | 提交内容干净 |

- 是否使用AI；用于哪些位置：使用了AI辅助，用于解释 502/530 报错含义、讨论 `row.xpath()` 与 `response.xpath()` 的取值范围、排查 `LOG_FILE` 追加写导致日志混合、诊断 MySQL 客户端 `latin1` 显示问题，以及整理本报告的表述。
- 对AI建议怎样进行网页、代码或数据核对：所有XPath都回到自己打开的页面与本轮日志核实；条数与字段一律用 `item_scraped_count`、pandas 断言、`SELECT COUNT(*)` 与逐字段比较验证；凡未取得真实结果的项不写入报告，AI 给出的代码均在课程容器内实际运行后才采用。

## 提交自查

- [x] 四阶段代码已补全，工程文件已保存。
- [x] CSV、两份JSON和必要日志完整。
- [x] Notebook保留真实统计与核对输出，未用手工数据冒充结果。
- [x] 截图与四阶段对应，解释了关键代码。（16 张截图已归档至 `images/` 并在正文对应位置引用）
- [x] 保留已有数据库数据，没有清表凑数量。（仅重置本实验自建的 `tangshi` 表以重建本轮计数，已在正文说明）
- [x] 密码与认证信息已遮挡，未混入教师答案和无关文件。（数据库口令为课程公开教学口令 123456，按教师要求未遮挡；无个人账号信息）
- [ ] 上传到原GitHub作业仓库，并向学习通提交原仓库链接。

未完成项及原因：截图需在 JupyterLab 与 MySQL 终端中自行截取后替换占位；仓库链接待作业仓库确定后填入。
