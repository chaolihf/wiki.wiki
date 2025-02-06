1. golang环境配置
vi ~/.bashrc 
alias ll='ls -l --color=auto'
export PATH=$PATH:/home/lichao/Downloads/go1.23.6.linux-amd64/go/bin
2. 配置trojan
3. 配置cow代理
vi ~/.cow/rc
listen=http://127.0.0.1:8080
proxy=socks5://127.0.0.1:1080
4. 设置系统代理
控制中心->网络系统代理->socks5
5. 安装git
apt-get install git -y
6. 设置git代理
git config --global http.proxy "http://127.0.0.1:8080"
git config --global https.proxy "https://127.0.0.1:8080"
git config --global user.name "chaolihf"
git config --global user.email "lichao01"
7. 安装包
debian
sudo apt-get update
sudo apt-get install libx11-dev
sudo apt-get install libgtk-3-dev
sudo apt-get install libglib2.0-dev
sudo apt-get install libpango1.0-dev

redhat
sudo dnf install libX11-devel
sudo dnf install gtk3-devel

