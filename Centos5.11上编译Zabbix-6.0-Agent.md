1. 初始化环境
vagrant init hfm4/centos5 --box-version 1.1.0
vagrant up
vagrant ssh或者使用ssh客户端连接端口，用户名密码均为vagrant
2、修改环境
vi /etc/resolve.conf #修改默认域名服务器为 8.8.8.8
mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup  
修改yum源，可以使用本仓库中的centos511-base.repo
#wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-5.repo  
下载zabbix源代码，下面命令会执行报错，可手工下载并上传
#wget -o zabbix-6.0.36.tar.gz https://cdn.zabbix.com/zabbix/sources/stable/6.0/zabbix-6.0.36.tar.gz
3、编译
yum install gcc  pcre    pcre-devel  make  -y
tar -xzvf zabbix-6.0.36.tar.gz 
cd zabbix-6.0.36
groupadd zabbix
useradd -g zabbix -d /usr/lib/zabbix -s /sbin/nologin -c "Zabbix Agent" zabbix
./configure --enable-agent --enable-static
make 
make install
4、运行
── /usr
    └── local
        ├── bin
        │   ├── zabbix_get              # 放到 /usr/local/bin/
        │   └── zabbix_sender           # 放到 /usr/local/bin/
        ├── etc
        │   ├── zabbix_agentd.conf      # 放到 /usr/local/etc/
        │   └── zabbix_agentd.conf.d    # 放到 /usr/local/etc/
        └── sbin
            └── zabbix_agentd            # 放到 /usr/local/sbin/

zabbix_agentd
使用zabbix_get -s 127.0.0.1-k 'agent.hostname' 测试
参考https://juejin.cn/post/7376582861662240809

5、说明
5.1 为什么不使用官方预编译的包：因为官方包在linux 2.6以后环境编译，在centos5.11上运行会自动退出
