systemctl status firewalld.service  防火墙\
echo 3 > /proc/sys/vm/drop_caches 清理缓存\
sed -i  's/zhouchao/zhou1chao1/g'  `grep -rl 'zhouchao' ./`   替换\
chattr -RV +i  /data01;lsattr  /data01 超级权限\
locale  LANG=en_US.UTF-8  修改编码方式\