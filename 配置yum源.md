### 本地yum源
cd /etc/yum.repos.d/;mkdir old;mv * old\
vi centos.repo\
`[centos]`\
`name=centos`\
`baseurl=file:///mnt/cdrom`\
`enabled=1`\
`gpgcheck=0`\
yum clean all;yum makecache

### 远端yum源
远端机器\
cd /var/www/html/（此地址在http配置，默认/var/www/html/）;ln -s /mnt/cdrom（系统镜像包.iso挂载位置） centos\
在当前机器配置\
cd /etc/yum.repos.d/;mkdir old;mv * old\
vi centos.repo\
`[centos]`\
`name=centos`\
`baseurl= http://192.168.52.10（远端机器ip）/centos`\
`enabled=1`\
`gpgcheck=0`\
yum clean all;yum makecache