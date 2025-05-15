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
修改PUBLIC_ROLE_LIKE: Optional[str] = "Gamma"
需要superset init 重新初始化，主要执行的时候需要在根目录

```