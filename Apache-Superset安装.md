# 1、docker宿主机无法访问容器
这个主要是老得redhat版本存在问题

# 2、安装问题
可以先在外网pull镜像，save和load到本地，解决网络问题

# 3、安装过程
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

# 4、访问
http://localhost:8088
