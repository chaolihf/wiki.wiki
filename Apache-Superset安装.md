# 1、docker宿主机无法访问容器
这个主要是老得redhat版本存在问题

# 2、安装问题
可以先在外网pull镜像，save和load到本地，解决网络问题

# 3、安装过程
```
docker push apache/superset
docker run -d -p 8088:8088 apache/superset
导出启动文件
docker cp xxx:/usr/bin/run-server.sh run-server.sh
修改run-server.sh增加export SUPERSET_SECRET_KEY='YG4KuBAiyeqVUo6gCZOF5bqqiInSePWE2A3YU2HzgiDyIxKpZqoW3EEi'
docker cp run-server.sh xxx:/usr/bin/run-server.sh
docker exec -it xxx /bin/bash
export SUPERSET_SECRET_KEY='YG4KuBAiyeqVUo6gCZOF5bqqiInSePWE2A3YU2HzgiDyIxKpZqoW3EEi'
superset db upgrade
superset init
superset fsb add-admin
docker restart xxx
```
# 4、访问
http://localhost:8088

# 5、安装pg
```
apt install postgresql
/etc/postgresql/16/main/postgresql.conf修改listen_addresses
/etc/postgresql/16/main/pg_hba.conf增加host all all 0.0.0.0/0 md5
systemctl restart postgresql
su - postgres
psql
create user superset with password 'superset';
create database superset with owner superset;
superset
```
# 5、容器内部安装
```
如果需要在容器内运行需要在容器启动得时候加上--privileged
docker exec -it -u root [ContainerID] /bin/bash
替换apt源
修改/etc/apt/sources.list参考https://mirrors.tuna.tsinghua.edu.cn/help/debian/
如下面
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm main contrib non-free non-free-firmware
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-updates main contrib non-free non-free-firmware
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-backports main contrib non-free non-free-firmware
deb https://mirrors.tuna.tsinghua.edu.cn/debian-security bookworm-security main contrib non-free non-free-firmware


apt update
apt install vim net-tools procps inetutils-ping
如果需要在superset中使用pgsql需要安装下面的驱动
pip install psycopg2-binary -i https://pypi.tuna.tsinghua.edu.cn/simple
psql -h 172.17.0.1 -U superset -d superset
```

# 6、嵌入
```
参考https://www.tetranyde.com/blog/embedding-superset
修改supeset/config.py文件
EMBEDDED_SUPERSET改为True，这个需要重启服务
ENABLE_TEMPLATE_PROCESSING改为True，这个需要重启服务和superset init
BABEL_DEFAULT_LOCALE的值为zh,并且要删除后面的LANGAUAGE
修改PUBLIC_ROLE_LIKE: Optional[str] = "Gamma"
需要superset init 重新初始化，主要执行的时候需要在根目录
设置SQLALCHEMY_DATABASE_URI为postgresql://superset:superset@172.17.0.1:5432/superset?sslmode=require
```
# 7、动态语句
```
如这样的语句select * from tables where table_name like '%{{ url_param('myname') }}%'
使用如下方式访问
http://localhost:8088/superset/dashboard/1/?myname=z

{{ current_username() }}     当前登录用户名
{{ current_username(add_to_cache_keys=False) }}   不从缓存中获取登录用户名，默认从缓存获取
{{ current_user_id()}}    当前登录用户ID
{{ current_user_id(add_to_cache_keys=False) }}  不从缓存中获取登录用户ID，默认从缓存获取
{{ url_param('custom_variable') }} url 参数，比如127.0.0.1：8001\dashboard?abc=123，参数就是{{ url_param('abc') }}  结果就是123
{{ cache_key_wrapper() }}   还没有弄明白啥用
{{ filter_values("字段名") }}  获取dashboard filter_box组件对某个字段的筛选结果
{{ from_dttm }}  获取dashboard filter_box组件日期筛选的开始时间
{{ to_dttm }}   获取dashboard filter_box组件日期筛选的结束时间
{{ get_filters() }}  暂时没有弄明白

```

https://docs.preset.io/docs/getting-started

# 8、内网导入
```
修改
docker commit 8 mysuperset
docker save mysuperset > mysuperset.tar
高版本导入到低版本不能直接使用docker load，否则会报open /home/docker/tmp/docker-import-038887885/xxx/json: no such file or directory类似的错误
可以使用下面的命令 
cat superset.tar | docker import - mysuperset:v1
离线安装 参考https://blog.csdn.net/m290665198/article/details/139211842

在/usr/bin/run-server.sh中加入
export SUPERSET_SECRET_KEY='YG4KuBAiyeqVUo6gCZOF5bqqiInSePWE2A3YU2HzgiDyIxKpZqoW3EEi'
export SUPERSET_ENV=production
export FLASK_APP="superset.app:create_app()"
可以使用docker run -it mysupsert:v1 /bin/bash先启动镜像，然后docker cp相关文件进入相关容器，然后修改参数是使用docker commit mysuperset:v6生成新的镜像
docker run -p 8088:8088 -d --privileged -u superset  mysuperset:v6  /usr/bin/run-server.sh

```