1、master版本好像除去了immutables，5.5.2版本在eclipse中需要安装https://projectlombok.org/p2
在maven的annotation processing选择自动  
2、5.5.2中org.apache.shardingsphere.mode.metadata.refresher.ShardingSphereStatisticsRefreshEngine存在一处82行无法编译，改为
            if (null==contextManager.getMetaDataContexts().getMetaData().getTemporaryProps().getValue(TemporaryConfigurationPropertyKey.PROXY_META_DATA_COLLECTOR_ENABLED)) {\\
3、mysql驱动使用绑定变量
jdbc:mysql://localhost:33307/sharding_db?useSSL=false&useServerPrepStmts=true
原来没注意过，如果不加useServerPrepStmts这个参数mysql jdbc驱动会在客户端就把数据值给替换掉了
