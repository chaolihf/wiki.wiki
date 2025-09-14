1、master版本好像除去了immutables，5.5.2版本在eclipse中需要安装https://projectlombok.org/p2
在maven的annotation processing选择自动  
2、5.5.2中org.apache.shardingsphere.mode.metadata.refresher.ShardingSphereStatisticsRefreshEngine存在一处82行无法编译，改为
            if (null==contextManager.getMetaDataContexts().getMetaData().getTemporaryProps().getValue(TemporaryConfigurationPropertyKey.PROXY_META_DATA_COLLECTOR_ENABLED)) {\\
3、mysql驱动使用绑定变量
jdbc:mysql://localhost:33307/sharding_db?useSSL=false&useServerPrepStmts=true
原来没注意过，如果不加useServerPrepStmts这个参数mysql jdbc驱动会在客户端就把数据值给替换掉了
4、统计了一下各目录文件数
Get-ChildItem -Directory | ForEach-Object { 
    $count = (Get-ChildItem $_.FullName -Recurse -File).Count
    [PSCustomObject]@{ Directory = $_.FullName; FileCount = $count }
}

Directory         FileCount
---------         ---------
D:\s\.github             28
D:\s\.idea                2
D:\s\.mvn                 2
D:\s\.settings            2
D:\s\agent              252
D:\s\db-protocol        422
D:\s\distribution        49
D:\s\docs              1977
D:\s\examples            97
D:\s\features          1568
D:\s\infra             2615
D:\s\jdbc               130
D:\s\kernel            1914
D:\s\mode               415
D:\s\parser            2066
D:\s\proxy              662
D:\s\src                  8
D:\s\test              4560
