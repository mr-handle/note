# PostgreSQL

## 安装PostgreSQL

### Ubuntu安装PostgreSQL

每个Ubuntu发行版都默认安装了PostgreSQL

- 更新PostgreSQL

```sh
# 更新源
sudo apt-get update

# 更新postgresql小版本
# 对于Ubuntu LTS版，更新源也不会拉取到大版本更新的postgresql，需要其它操作才可以，目前不做考虑
sudo apt-get install postgresql

# 进入psql
sudo -u postgres psql
```

- 修改postgres密码

```sql
alter user postgres with password 'my_password';
```

- 编辑连接配置

```sh
# 找到listen_addresses行，并改成listen_addresses = '*'
sudo vim /etc/postgresql/16/main/postgresql.conf 

# 10.0.2.0/24 允许整个子网访问postgresql，在末尾添加如下内容
# host    all             all             10.0.2.0/24             scram-sha-256
sudo vim /etc/postgresql/16/main/pg_hba.conf 

# 重新加载postgresql使配置生效
sudo systemctl reload postgresql

# 防火墙还要放开5432端口访问
```

### 安装docker版本PostgreSQL

```sh
docker pull postgres：16.4
```

#### 启动PostgreSQL

- docker版本的pgsql启动成功后无需配置监听地址、端口（postgresql.conf）和ip（pg_hba.conf）

- 默认已经是监听所有地址，端口5432，ip：host all all all scram-sha-256

- 默认已经创建数据库postgres，用户postgres，密码登录时已经指定

```sh
# 启动数据库
docker run -p 5432:5432 --name postgres01 -e POSTGRES_PASSWORD=postgres123 \
    -v /data/postgresql:/var/lib/postgresql/data -d postgres:16.4
```

- compose.yaml

```yaml
postgresql:
    container_name: postgres01
    image: postgres:16.4
    ports:
        - "5432:5432"
    environment:
        - POSTGRES_PASSWORD=postgres123
    volumes:
        # PostgreSQL数据库版本17及以下的版本
        - /handle/data/postgresql:/var/lib/postgresql/data
        # PostgreSQL数据库版本18及以上的版本
        - /handle/data/postgresql:/var/lib/postgresql
    networks: 
        - my-docker-net
    restart: always
```

- 1.控制台登录Postgresql

```sh
# 进入数据库终端
docker exec -it postgres01 /bin/bash

# 切换用户为postgres
su - postgres

# 进入数据库
psql [postgres]
```

- 2.vscode安装数据库插件后连接数据库

nat网络，需要配置virtualbox端口映射，如5432:5432，则直接用127.0.0.1:5432连接

- 3.pgadmin4连接数据库

假设pgadmin4也是docker版本的并且和数据库在同一个虚拟系统上，则连接时直接用虚拟系统的ip+数据库端口连接

## 安装pgadmin4

- 获取镜像

```sh
docker pull dpage/pgadmin4:<tag name>
```

- 启动容器

```sh
docker run -p 5050:80 \
-e 'PGADMIN_DEFAULT_EMAIL=user@domain.com' \
-e 'PGADMIN_DEFAULT_PASSWORD=pgadmin123' \
--name pgadmin4 \
-d dpage/pgadmin4:<tag name>
```

## pg的层级结构

pg的逻辑结构从大到小依次为：实例>数据库>模式（Schema）>表>行和列

默认所有表都放在public模式下

可以创建myuser模式放用户表，myorder模式放订单表，从而实现逻辑上的分组和权限控制

## pg控制台命令

|快捷键|功能|
|:-|:-|
|\password|设置密码|
|\h [sql命令]|查看sql命令的解释|
|\?|查看pgsql命令列表|
|\l|列出所有数据库|
|\c [database_name]|连接其它数据库|
|\d|列出当前数据库的所有表格|
|\d [tablename]|列出指定表的结构|
|\du|列出所有用户|
|q|退出|

## 用户操作

```sql
-- 创建用户并设置密码
create user 'username' with password 'password';

-- 修改用户密码
alter user 'username' with password 'password';

-- 指定数据库的所有权限赋予指定用户
grant all privileges on database 'dbname' to 'username';

-- 赋予数据库的所有权限后，还要指定表的所有权限赋予指定用户，才可以读写表
grant all privileges on all tables in schema my_schema to username;

-- 移除指定用户对于指定数据库的所有权限
revoke all privileges on database 'dbname' from 'username';

-- 赋予用户连接指定数据库权限
grant connect on database my_dbname to username;

-- 赋予用户进入public模式的权限
grant usage on schema public to username;

-- 赋予用户对public模式的所有表的读权限
grant select on all tables in schema public to username;

-- 赋予用户对public模式的所有序列的读权限
grant select on all sequences in schema public to username;

-- 赋予用户在 public 模式下‌创建新对象‌的权限，包括创建新表、视图、序列等
grant create on schema public to username;

-- 赋予用户对public模式的所有表的读写权限
grant select, insert, update, delete on all tables in schema public to username;

-- 对当前使用的数据库，未来新增的表也生效
alter default privileges in schema public grant all on tables to username;
alter default privileges in schema public grant all on sequences to username;

-- 删除用户
drop user 'username;
```

## 角色管理

pg没有区分用户和角色的概念，唯一区别就是创建用户和创建角色

```sql
-- 默认不具有登录属性
create role 'rolename';

alter role 'rolename' with login;

-- 默认具有登录属性
create user 'username';

-- 用户加入角色（组）
grant rolename to username;

-- 查询角色信息
select * from pg_roles;

-- 查询用户信息
select * from pg_user;
```

## 数据库操作

```sql
-- 当自定义的名字和关键字冲突时需加上英文双引号
create database "order";
comment on database "order" is '订单数据库'; 
```

## 模式操作

```sql
create schema if not exists myorder;

-- 模式为空时才能删除
drop schema if exists myorder;
```

## 表操作

对于表操作，默认操作public模式下的表，可以直接写表名

如果要在其它模式下操作表，要写成"模式名.表名"

### 创建表

```sql
create table account (
    id bigint,
    name varchar(32),
    password varchar(32),
    salt varchar(128),
    gender boolean,
    enabled boolean not null,
    creator bigint,
    modifier bigint,
    -- timestamptz在Java8中用OffsetDateTime对应
    creation_time timestamptz,
    modification_time timestamptz,
    version integer not null default 1,
    deleted boolean not null default false,
    primary key(id)
);

comment on table account is '账号表'; 
comment on column account.id is '主键';
comment on column account.name is '姓名';
comment on column account.gender is '性别';
comment on column account.enabled is '是否启用';
comment on column account.creator is '创建人';
comment on column account.modifier is '修改人';
comment on column account.creation_time is '创建时间';
comment on column account.modification_time is '修改时间';
comment on column account.version is '修改版本';
comment on column account.deleted is '是否已逻辑删除';
```

### 表的继承

这是pg的功能

```sql
-- 父表
create table t_father(
    id bigint,
    creator bigint,
    modifier bigint,
    -- timestamptz在Java8中用OffsetDateTime对应
    creation_time timestamptz,
    modification_time timestamptz,
    version integer not null default 1,
    es_delete boolean not null default false
);
-- 子表，继承父表字段，并增加自己的字段
create table t_son(
    name varchar(32)
) inherits (t_father);
```

### 插入数据并立刻返回指定字段

```sql
insert into account(name,gender,...)
values ('handle', 1,...)
returning id, creation_time;
```

### 查询操作

```sql
-- 模糊查询忽略大小写
select * from my_table where name ilike 'handle%';

-- 查找tags中包含文档的所有记录
select * from my_table where '文档' = any(tags);

-- 查找tags中同时包含素材和封面的记录（@>是包含操作符）
select * from my_table where tags @> Array['素材','封面'];

-- 查找tags中包含PDF或视频的记录（&&是重叠操作符）
select * from my_table where tags && Array['PDF','视频'];

-- 分页
select * from my_table limit 2;
select * from my_table limit 2 offset 0;

-- 分析查询语句
explain analyze select * from my_table where id = 1;
```

### 表的管理

```sql
-- 修改表的所有者
alter table my_table owner to username;
```

## 索引

```sql
-- 添加索引，默认是B树索引，此外还有hash、gin等索引
create index idx_name on my_table(name);
-- 相当于
create index idx_name on my_table using btree (name);

-- 联合索引，遵循最左匹配原则，单单user_no命中，单单name不命中
create index idx_name on my_table(user_no, name);

-- 唯一索引
create unique index idx_name on my_table(name);
```

- 导致索引失效的情况
    - 模糊查询用了 '%keyword'
    - where 子句等号左边的索引字段用了函数包裹
    - where 子句索引字段的数据类型和等号右边的数据类型不一致，导致隐式转换
    - 复合索引(a,b)只查b

## 事务

事务遵守ACID原则

```sql
-- 开启事务
begin;
-- 此处执行业务逻辑1
-- 保存点（可选）
savepoint mySavepoint;
-- 此处执行业务逻辑2
-- 回到保存点（可选）
rollback to mySavepoint;
-- 此处执行业务逻辑3
-- 回滚事务（可选）
rollback;
-- 提交事务
commit;
```

## 锁

### 表锁

```sql
-- 手动锁表（如在大面积维护的时候）
begin;
lock table my_table in access exclusive mode;
-- 这里执行一些操作
-- 最后提交解除表锁
commit;
```

### 行锁

```sql
-- 手动锁行（如解决超卖问题）
begin;
-- 锁定指定行
select * from my_table where id = 1 for update;
update my_table set name = 'handle' where id = 1;
commit;
```

### 建议锁

```sql
-- 获取一个编号为666的逻辑锁
select pg_advisory_lock(666);
-- 这里执行一些操作
-- 释放锁
select pg_advisory_unlock(666);
```

### 查询锁状态

```sql
-- 如果发现数据库卡住了，可以这样查询谁锁了谁
select * from pg_locks a join pg_stat_activity b on a.pid = b.id;
```

## CTE

作用：让长查询语句可读性更好

```sql
-- 将后面的select语句赋给变量my_var，这个变量由紧跟着它的查询语句使用，并且只能用一次
with my_var as (select ...)
-- 使用该变量
select ... from my_var;
```

## 备份

可以选择的备份格式：*.bak、*.sql、*.tar

- 单个数据库

```sh
# -U 指定用户名，通常用超级用户postgres
# -t 指定备份的某张表
# -n 指定备份的某个模式
# -F 指定格式，-F c 会生成自定义二进制压缩格式，体积小，且支持并行恢复，推荐！ 
pg_dump -U 用户名 -F c -d dbname > dbname.bak

# 备份数据库到bak文件
pg_dump dbname > dbname.bak

# 从bak文件恢复数据到指定数据库，数据库不存在时需要先创建数据库
psql dbname < dbname.bak

# 如果用了 -F c压缩格式，必须用专属的pg_restore工具恢复
# -c 表示先清理旧表再恢复，防止冲突
pg_restore -U 用户名 -d dbname -c dbname.bak
```

- 全部数据库

```sh
# 备份所有数据库到bak文件
pg_dumpall > pg.bak

# 从bak文件恢复所有数据库数据
# 最后一个参数是连接的初始数据库名
# 需要先连接一个默认存在的库，命令会自动创建并切换到其它的库
psql -U postgres -f pg.bak postgres
```

## 扩展

如果是用docker版的postgresql

由于官方或者第三方的postgresql镜像一般只包含某个特定插件，如pgvector

如果想要安装多个插件，就要自己写个dockerfile

以官方postgresql镜像为基础，再通过包管理器的安装命令逐一指定安装哪些插件，最终生成包含指定插件的自定义postgresql镜像

要不然就自己直接在系统上安装postgresql包，然后再安装指定的扩展包

```sql
-- 查看有哪些可用扩展
select * from pg_available_extensions;

-- 查看启用了哪些扩展
select * from pg_extension;

-- 启用（创建/加载）扩展
create extension if not exists extension_name;

-- 禁用（删除/卸载）扩展
drop extension if exists extension_name;
```

### 向量数据库

- 安装扩展包

```sh
# ubuntu
sudo apt-get install postgresql-16-pgvector
```

- 安装包含向量扩展的docker版postgresql

```sh
docker pull pgvector/pgvector:pg19
```

```sql
-- 启用扩展
-- 要在你希望使用该扩展的数据库中执行
create extension if not exists vector;

-- 创建包含向量类型字段的表
create table my_vector(
    id serial primary key,
    -- 字段类型是3维向量
    embedding vector(3)
);

-- 插入数据
insert into my_vector (embedding) values ('[1,2,3]'),('[4,5,6]');

-- 余弦相似度查询
select id, embedding, 1-(embedding <=> '[2,3,3]') as similarity_score
from my_vector
order by similarity_score desc;
```

- 这里只列出三个常用操作符

|操作符|计算方式|适用场景|
|:-|:-|:-|
|`<=>`|余弦距离|只关注方向，不关注长度，适合文本语义匹配，RAG最常用|
|`<->`|L2距离（欧氏距离）|适合图像检索或需要考虑数值绝对大小的场景|
|`<#>`|内积|适合推荐系统，或者Embedding已经过归一化的场景|

### 全文搜索

#### 英文分词

#### 中文分词

```sql
-- 导入插件
create extension if not exists zhparser;

-- 创建分词搜索
create text search configuration chinese (parser = zhparser);

-- ？
alter text search configuration chinese add mapping for n,v,a,i,e,l with sample;
```

### 地理位置

PostGIS插件：一套完整的微星测绘系统，支持真正的空间几何关系计算

自带的earthdistance：简单计算距离的皮尺

```sql
-- earthdistance 依赖 cube
create extension if not exists cube;

create extension if not exists earthdistance;

-- 计算两个点的距离
select earth_distance(
    -- 当前位置(纬度,经度)
    ll_to_earth(x1, y1),
    -- 目标位置(纬度,经度)
    ll_to_earth(x2, y2)
);
```

## Java

- 依赖

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>${postgresql.version}</version>
    <scope>runtime</scope>
</dependency>
```

- 数据库连接串

```properties
jdbc.driverClassName=org.postgresql.Driver
jdbc.jdbcUrl=jdbc:postgresql://localhost:5432/my_dbname
jdbc.username=myUserName
jdbc.password=myPassword
```
