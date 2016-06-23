How to Add Cinnamon 2 Desktop to CentOS 7 Minimal Install?

1 Installing EPEL and the X window system
yum -y install epel-release
yum -y groupinstall "X Window system"
2 Install a display manager
yum -y install gdm
3 Install Cinnamon
yum -y install cinnamon
To switch to graphical target, do the following:
systemctl isolate graphical.target
4 Install Desktop tools
yum -y install gnome-terminal nemo-fileroller file-roller
5 Install ibus input method
yum -y install  ibus  ibus-pinyin
6 Start the GUI on boot
systemctl set-default graphical.target
7.Others
yum -y install wqy-*
yum -y install terminus-fonts
yum -y install terminus-fonts*
yum -y install firefox