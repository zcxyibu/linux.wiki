systemctl status firewalld.service  防火墙\
echo 3 > /proc/sys/vm/drop_caches 清理缓存\
sed -i  's/zhouchao/zhou1chao1/g'  `grep -rl 'zhouchao' ./`   替换