1. golang环境配置
```
vi ~/.bashrc 
alias ll='ls -l --color=auto'
export PATH=$PATH:/home/lichao/Downloads/go1.23.6.linux-amd64/go/bin
```
2. 配置trojan
3. 配置cow代理
```
vi ~/.cow/rc
listen=http://127.0.0.1:8080
proxy=socks5://127.0.0.1:1080

nohup ./trojan &
nohup ./cow &
```

4. 设置系统代理
控制中心->网络系统代理->socks5
5. 安装git
apt-get install git -y
6. 设置git代理
```
git config --global http.proxy "http://127.0.0.1:8080"
git config --global https.proxy "https://127.0.0.1:8080"
git config --global user.name "chaolihf"
git config --global user.email "lichao01"
```
7. 安装包
debian
```
sudo apt-get update
sudo apt-get install libx11-dev gdb
sudo apt-get install libgtk-4-1 libgtk-4-dev
sudo apt-get install libglib2.0-dev
sudo apt-get install libpango1.0-dev
```
redhat
```
sudo dnf install libX11-devel
sudo dnf install gtk3-devel
```
8、设置golang代理  
go env -w  GOPROXY=https://goproxy.cn,direct  
9、设置vscode标题栏  
设置window.titlebarstyle为custom,这样就可以隐藏标题栏了  
10、gtk开发调试
```
sudo apt-get install gdb
export LD_LIBRARY_PATH=/home/lichao/golang/OneClient/Release:$LD_LIBRARY_PATH
```
11、安装edge  
sudo apt-get install fonts-liberation
