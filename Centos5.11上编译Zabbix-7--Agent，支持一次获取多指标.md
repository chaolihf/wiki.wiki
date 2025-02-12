# 1. 初始化环境 
vagrant init hfm4/centos5 --box-version 1.1.0 
vagrant up 
vagrant ssh 或者使用ssh客户端连接端口，用户名密码均为vagrant 
# 2、修改环境 
vi /etc/resolve.conf #修改默认域名服务器为 8.8.8.8  
mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup     
修改yum源，可以使用本仓库中的centos511-base.repo  
#wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-5.repo  
下载zabbix源代码，下面命令会执行报错，可手工下载并上传  
#wget -o zabbix-7.0.6.tar.gz https://cdn.zabbix.com/zabbix/sources/stable/6.0/zabbix-7.0.6.tar.gz  
# 3、编译 
yum install gcc  pcre    pcre-devel  make  -y  
tar -xzvf zabbix-7.0.6.tar.gz    
cd zabbix-7.0.6  
groupadd zabbix  
useradd -g zabbix -d /usr/lib/zabbix -s /sbin/nologin -c "Zabbix Agent" zabbix  
./configure --enable-agent --enable-static  
make install  
# 4、运行 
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

# 5、说明 
5.1 为什么不使用官方预编译的包：因为官方包在linux 2.6以后环境编译，在centos5.11上运行会自动退出 
# 6、采集指标流程和说明
## 6.1 agent 7.0以后版本实现和agent2同样的格式，都采用json来传输，参考https://www.zabbix.com/documentation/7.0/en/manual/appendix/items/activepassive 
虽然格式感觉可以一次采集多个指标，但实际通过测试代码还只是能采集到一个指标，代码如下
`from zabbix_utils import Getter  

agent = Getter(host='127.0.0.1', port=22222)  
resp = agent.get('''  
{  
  "request": "passive checks",  
  "data": [  
    {  
      "key": "system.uname",  
      "timeout": 3  
    },  
    {  
      "key": "agent.version",  
      "timeout": 3  
    }    
  ]  
}  
                 ''')  
  
print(resp.value)`  

## 6.2 修改agent代码支持一次获取多个指标
其实就是支持对request里面的json数组进行遍历，返回时同样对多个结果进行合并。修改逻辑如下  
修改文件 src/zabbix_agent/listener/listener.c   
具体参见zabbix/listen.c  
主要增加97，98，126行并调整了次序  
修改后支持一次获取多个指标，指标以；进行分隔，代码参加zabbix/test.py  
{
  "request": "passive checks",
  "data": [
    {
      "key": "system.uname;agent.version",
      "timeout": 3
    }
  ]
}
## 6.3 两次获取获取所有指标
zabbix存在discover的问题，也就是指标不能一次给出来，如我要获取每个cpu的利用率，那首先要知道有几个cpu，那么可以第一次先获取多少个cpu指标，然后再拼装出来所有2级指标再调用一次，当然后面也可以缓存减少重复调用。 
具体的指标可以参见zabbix的官方文档
https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/zabbix_agent

