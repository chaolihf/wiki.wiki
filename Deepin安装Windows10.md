https://blog.csdn.net/DCTANT/article/details/123781110
https://blog.csdn.net/cao_shg/article/details/161870193

# 安装所有必需的软件包
sudo apt update
sudo apt install -y qemu-system-x86 libvirt-clients virtinst virt-viewer qemu-utils bridge-utils spice-vdagent libosinfo-bin ovmf swtpm virt-manager


# 将当前用户加入kvm和libvirt用户组，否则后续无法正常使用
sudo usermod -aG kvm,libvirt $USER

# 重启libvirtd服务
sudo systemctl restart libvirtd
sudo systemctl enable libvirtd

完成上面的操作后，会在安装的程序中看到 虚拟系统管理器。

其中需要注意不要自动选择下面的，否则找不到cdrom，不需要按照原文章执行。


注意！！这里的Automatically detect operating system based on install media，这个勾必须去掉！！我之前Win10无法安装的原因就是因为这个，我试了好久才发现是这里导致的！这里千万不能选择默认，否则将会无法进入安装界面！！如果是win7，则会直接被检测出来，不会出现这个问题。

